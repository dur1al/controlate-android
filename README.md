# Controlate Android

[![Android CI](https://github.com/dur1al/controlate-android/actions/workflows/android.yml/badge.svg)](https://github.com/dur1al/controlate-android/actions/workflows/android.yml)
![Kotlin](https://img.shields.io/badge/Kotlin-1.9.24-7F52FF?logo=kotlin&logoColor=white)
![Min SDK](https://img.shields.io/badge/minSdk-26%20(Android%208.0)-3DDC84?logo=android&logoColor=white)
![Architecture](https://img.shields.io/badge/Clean%20Architecture-MVVM-6C63FF)
![Tests](https://img.shields.io/badge/tests-JVM%20%2B%20Robolectric-success)

Aplicación Android nativa **offline-first** para el control de accesos vehiculares y bicicleteros en porterías: registro de ingresos y salidas por turno, directorio con autocompletado y reportes PDF.

Diseñada para uso operativo en terreno: flujos cortos, autocompletado desde el directorio, validación inmediata de los datos y funcionamiento completo sin conexión.

---

## Contenido

- [Funcionalidades](#funcionalidades)
- [Arquitectura](#arquitectura)
- [Modelo de datos](#modelo-de-datos)
- [Decisiones técnicas](#decisiones-técnicas)
- [Seguridad y privacidad](#seguridad-y-privacidad)
- [Calidad y pruebas](#calidad-y-pruebas)
- [Instalación y ejecución](#instalación-y-ejecución)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Limitaciones conocidas y roadmap](#limitaciones-conocidas-y-roadmap)

---

## Funcionalidades

| Módulo | Qué permite |
| :--- | :--- |
| **Turnos** | El guardia inicia turno (nombre, día/noche, punto de control). Si la app se cierra, retoma el turno abierto. Al cerrarlo, el reporte PDF queda guardado para administración. |
| **Portería vehicular** | Registro de ingreso con validación de patente y RUT (formato y dígito verificador), autocompletado por patente o RUT desde el directorio, búsqueda en el turno y salida con un toque y opción **Deshacer**. Evita ingresos duplicados de un vehículo que ya está dentro. |
| **Bicicletero** | Ingreso por RUT con autocompletado (último registro o directorio), búsqueda por RUT o nombre, salida con **Deshacer** y exportación PDF del turno. |
| **Panel administrador** | Protegido por PIN. Muestra entradas, salidas y personas dentro del día por punto de control. Incluye resumen PDF, listado de turnos con filtro por fecha y exportación o borrado, y limpieza de datos operativos. |
| **Puntos de control** | El administrador agrega porterías y bicicleteros, los renombra y los activa o desactiva. Los puntos desactivados conservan sus turnos y reportes. |
| **Directorio** | Búsqueda, edición y eliminación de personas, importación masiva CSV (todo o nada, con errores por línea) y exportación PDF. |

Todo funciona sin conexión. Los reportes se comparten con el selector nativo de Android (`FileProvider`).

---

## Arquitectura

Clean Architecture en tres capas dentro de un único módulo, con MVVM en la presentación e inyección de dependencias con Koin. La dirección de dependencias apunta al dominio: la UI conoce el dominio, el dominio define contratos (`domain/repository`) y la capa de datos los implementa con Room.

```mermaid
flowchart LR
    subgraph UI["Presentación (ui/)"]
        A["Activities / BottomSheets<br/>ViewBinding"] --> VM["ViewModels<br/>StateFlow + eventos"]
    end
    subgraph Domain["Dominio (domain/)"]
        UC["Casos de uso"]
        V["Validación<br/>Rut, Patente"]
        R["Contratos<br/>Repositories, ReportExporter"]
    end
    subgraph Data["Datos (data/)"]
        RR["Room*Repository"] --> DAO["DAOs"] --> DB[("SQLite<br/>Room v20")]
        PDF["PdfReportWriter"]
        SEC["AdminPinManager<br/>EncryptedSharedPreferences"]
        SES["SessionManager"]
    end
    VM --> UC
    UC --> V
    UC --> R
    RR -. implementa .-> R
    PDF -. implementa .-> R
```

**Patrones aplicados**

- **Unidirectional Data Flow:** cada ViewModel expone un `StateFlow<UiState>` inmutable y un canal de eventos de una sola vez (navegación, snackbars). La vista solo renderiza el estado y envía intenciones.
- **Repository + puertos:** los casos de uso dependen de interfaces, así se prueban con fakes en memoria sin Android.
- **Use cases:** reglas de negocio (validar, normalizar, registrar, cerrar turno, armar reportes) aisladas de la UI.
- **Inyección de dependencias:** `dataModule`, `domainModule` y `presentationModule` en Koin; un test verifica que todo el grafo resuelve.
- **Reloj inyectable (`Clock`):** toda lógica temporal es determinista en tests.

Flujo de registro de un ingreso vehicular:

```mermaid
sequenceDiagram
    actor G as Guardia
    participant S as VehicleEntrySheet
    participant VM as PorteriaViewModel
    participant UC as RegisterVehicleEntryUseCase
    participant VR as VehicleEntryRepository
    participant PR as PersonaRepository

    G->>S: Escribe patente
    S->>VM: lookupPlate(patente)
    VM-->>S: FormEvent.Autofill(persona)
    G->>S: Registrar ingreso
    S->>VM: register(input)
    VM->>UC: invoke(shiftId, input)
    UC->>UC: validar + normalizar (Patente, Rut)
    alt datos inválidos
        UC-->>VM: Invalid(errores por campo)
        VM-->>S: formErrors
    else válido
        UC->>VR: insert(registro con entradaAt)
        UC->>PR: si no existe por RUT ni patente, insertIfAbsent
        UC-->>VM: Saved(id)
        VM-->>S: FormEvent.Saved
        VR-->>VM: Flow emite la lista actualizada
    end
```

---

## Modelo de datos

Base Room versión 20. Los instantes se guardan como **epoch millis**; fecha y hora visibles se derivan al mostrar. `turnos` es la raíz de agregación: cada registro pertenece a un turno (FK con `ON DELETE CASCADE`).

```mermaid
erDiagram
    TURNOS ||--o{ REGISTROS_INGRESO : "agrupa"
    TURNOS ||--o{ REGISTROS_BICICLETA : "agrupa"
    PUNTOS_CONTROL ||--o{ TURNOS : "id (referencia lógica)"

    PUNTOS_CONTROL {
        string id PK "inmutable, nunca se reutiliza"
        string nombre "editable por el admin"
        string tipo "PORTERIA | BICICLETERO"
        int orden "orden y color"
        boolean activo
    }
    TURNOS {
        long id PK
        string guardia
        string controlPoint "id de PUNTOS_CONTROL"
        string tipo "DAY | NIGHT"
        string fecha "yyyy-MM-dd"
        long iniciadoAt
        long finalizadoAt "null = abierto"
    }
    REGISTROS_INGRESO {
        long id PK
        long shiftId FK
        string patente "idx"
        string nombreApellido
        string rut "canónico, nullable"
        string departamento
        string descripcionAuto
        string empresa
        string tipoPersona "VISITA | ESTUDIANTE | ..."
        string observaciones
        string padron
        boolean esPadron
        long entradaAt "idx"
        long salidaAt
    }
    REGISTROS_BICICLETA {
        long id PK
        long shiftId FK
        string rut "idx"
        string nombre
        string carrera
        string tipoPersona
        string observacion
        long entradaAt "idx"
        long salidaAt
    }
    PERSONAS {
        int id PK
        string patente UK
        string nombreApellido
        string departamento
        string descripcionAuto
        string empresa
        string rut "idx"
        string tipoPersona
        string padron
    }
```

`personas` no tiene relación con los turnos: el directorio se vincula a los registros por valor (patente/RUT) solo para autocompletar. `turnos.controlPoint` referencia a `puntos_control` sin FK, de modo que los turnos de puntos antiguos o desactivados se conservan. El esquema exportado vive en [`app/schemas/`](app/schemas/).

---

## Decisiones técnicas

| Tecnología | Uso | Motivo |
| :--- | :--- | :--- |
| **Room 2.6 + KSP** | Persistencia local, `Flow` reactivo | Consultas verificadas en compilación, migraciones explícitas y esquema exportado y testeado. |
| **Koin 3.5** | DI | DSL en Kotlin puro sin generación de código; el grafo se valida con un test. |
| **Coroutines + StateFlow** | Concurrencia y estado de UI | Cancelación estructurada con `viewModelScope` y recolección consciente del ciclo de vida (`repeatOnLifecycle`). |
| **java.time** | Fechas y horas | Inmutable y thread-safe, a diferencia de `SimpleDateFormat`. Disponible desde la API 26. |
| **android.graphics.pdf** | Reportes PDF | Sin dependencias externas; el contenido (`ReportDocument`) se arma en el dominio y se dibuja en `data/report`. |
| **EncryptedSharedPreferences** | Hash del PIN admin | Cifrado AES-256 con llave en Android Keystore. |
| **Robolectric + room-testing** | Tests de DAOs y migraciones en la JVM | Verifican SQL real sin emulador, también en CI. |

---

## Seguridad y privacidad

- **Sin credenciales por defecto.** El PIN de administrador se define en el primer acceso y se guarda como hash `PBKDF2WithHmacSHA256` (100 000 iteraciones y salt de 16 bytes), cifrado en `EncryptedSharedPreferences`. La comparación es en tiempo constante. Tras 5 intentos fallidos el acceso se bloquea 30 s. La derivación corre fuera del hilo principal.
- **Datos fuera de los respaldos.** `allowBackup="false"` más reglas explícitas que excluyen la base (incluidos `-wal`/`-shm`), las preferencias y la carpeta `reports/` tanto del respaldo en la nube como de la transferencia entre dispositivos (Android 12+).
- **Mínimo privilegio al compartir.** `FileProvider` expone solo `files/reports/`.
- **Entradas validadas y SQL parametrizado.** El RUT se valida por formato y dígito verificador (módulo 11), la patente por formato y los nombres por caracteres permitidos. Las búsquedas usan `instr()`, así que `%` y `_` no actúan como comodines.
- **Sin logs de datos personales.** El código de producción no escribe en Logcat.
- **Datos semilla 100 % sintéticos** (`res/raw/`).
- **Release minificado** con R8 (`isMinifyEnabled` + `isShrinkResources`).
- **Reporte de vulnerabilidades:** solo la última versión en `main` recibe correcciones de seguridad; reportar hallazgos de forma privada mediante [GitHub Security Advisories](https://github.com/dur1al/controlate-android/security/advisories/new).

---

## Calidad y pruebas

```bash
./gradlew testDebugUnitTest   # dominio, ViewModels, Room (Robolectric), migraciones y grafo DI
./gradlew lintDebug           # abortOnError = true
./gradlew assembleDebug
```

| Capa | Qué se prueba |
| :--- | :--- |
| Dominio | Validación de cada campo de los formularios (RUT, patente, nombre, carrera, padrón) con casos válidos e inválidos, formateo del RUT tecla a tecla, parser CSV y casos de uso de turno, ingreso, salida, puntos de control, estadísticas y reportes (con fakes y reloj controlado). |
| Datos | DAOs sobre SQLite real: agregados por punto, cascada de borrado, FK, búsqueda literal, salidas idempotentes y carga semilla. Cada migración (17→18, 18→19, 19→20) se valida contra el esquema exportado, incluidos datos heredados y un turno nocturno que cruza medianoche. |
| Seguridad | Hash de PIN, bloqueo por intentos, cambio de PIN. |
| Presentación | ViewModels: estados, errores de formulario, prevención de doble envío, deshacer salida, cierre de turno con y sin fallo del reporte. Formateo del RUT sobre un campo de texto real. |
| DI | Todo ViewModel se resuelve desde el grafo Koin. |

GitHub Actions ejecuta tests, lint y build en cada push o PR a `main`, valida el Gradle wrapper y publica los reportes como artefacto. Dependabot propone actualizaciones semanales.

---

## Instalación y ejecución

### Instalar APK (Android 8.0+)

1. Descarga `controlate-v1.0.0.apk` (y opcionalmente `controlate-v1.0.0.apk.sha256`) desde [Releases](https://github.com/dur1al/controlate-android/releases/latest).
2. *(Opcional recomendado)* Verifica la integridad del archivo antes de instalar:
   ```bash
   sha256sum -c controlate-v1.0.0.apk.sha256
   ```
3. Abre el APK en el dispositivo Android y autoriza **Instalar aplicaciones desconocidas** para el navegador o gestor de archivos cuando el sistema lo solicite.
4. En el primer arranque se carga un directorio demo sintético. Inicia un turno con cualquier nombre; para acceder al panel de administración pulsa **Vista Admin** y define un PIN de 4 a 8 dígitos.

### Compilar desde el código fuente

**Requisitos:** Android Studio (Koala o superior) y JDK 17. El proyecto usa `compileSdk 36` y `minSdk 26`.

```bash
git clone https://github.com/dur1al/controlate-android.git
cd controlate-android
./gradlew assembleDebug
```

Abre el proyecto en Android Studio y ejecútalo en un emulador o dispositivo (o instala `app/build/outputs/apk/debug/app-debug.apk`).

---

## Estructura del proyecto

```text
app/src/main/java/com/dur1al/controlate/
├── App.kt                         # Koin + carga semilla en segundo plano
└── porteria/
    ├── di/                        # dataModule, domainModule, presentationModule
    ├── domain/
    │   ├── model/                 # ControlPoint, PersonaType, ShiftType, entradas, errores de validación
    │   ├── validation/            # Rut, RutInputFormatter, Patente
    │   ├── usecase/               # Turnos, ingresos, salidas, puntos de control, estadísticas, reportes
    │   ├── repository/            # Contratos de persistencia
    │   ├── report/                # ReportDocument, ReportExporter
    │   ├── importer/              # PersonaCsvParser
    │   └── time/                  # TimeFormat, Clock
    ├── data/
    │   ├── local/                 # Room (entities, dao, database, migraciones, seeder), sesión, seguridad
    │   ├── repository/            # Implementaciones Room
    │   └── report/                # PdfReportWriter, ReportStore
    └── ui/                        # login, porteria, bicicletero, admin, db, settings, common
```

---

## Limitaciones conocidas y roadmap

- **Un dispositivo por punto de control:** no hay sincronización entre equipos ni respaldo remoto (decisión offline-first).
- **Base sin cifrar en reposo:** protegida por el sandbox de Android; evaluar SQLCipher si el contexto lo exige.
- **Versiones de dependencias:** Kotlin 1.9 y AndroidX de 2024. Su actualización (Kotlin 2.x, Room 2.7+) queda delegada a Dependabot con PRs separados. Además, `security-crypto` figura como deprecado en las versiones recientes de AndroidX y conviene planificar su reemplazo (Keystore + Tink).
- **Próximos pasos:** desbloqueo biométrico para el admin, lectura OCR de patentes con ML Kit y migración incremental a Jetpack Compose.

---

Proyecto personal de portafolio. Los datos incluidos son ficticios.
