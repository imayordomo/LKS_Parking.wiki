# 🔄 Integración y Despliegue Continuo (CI/CD)

El repositorio de **LKS Parking** cuenta con un pipeline de automatización robusto basado en **GitHub Actions**. Este sistema garantiza de manera estricta que cualquier cambio propuesto cumpla con los estándares de compilación, calidad de código, análisis estático de vulnerabilidades y pruebas automatizadas (tanto unitarias como instrumentadas) antes de integrarse.

---

## 1. Workflow de Calidad: Kotlin CI (`android.yml`)

Este flujo se dispara ante cualquier **Push** en ramas activas (`develop`, `master`, `feature/**`, `release/**`, `refactor/**`, `hotfix/**`, `bugfix/**`) y con cada **Pull Request** hacia `develop` o `master`.

### Optimización por Concurrencia
Para optimizar el uso de recursos, si se realiza un nuevo envío sobre el mismo Pull Request o rama antes de que termine el pipeline anterior, este se cancela automáticamente de forma segura (`cancel-in-progress: true`).

### Estructura de Trabajos (Jobs)

El pipeline ejecuta dos flujos en paralelo sobre contenedores virtuales `ubuntu-latest`:

#### Trabajo A: Pruebas Unitarias, Calidad y Pre-compilación (`build-and-test`)
1. **Validación del Wrapper de Gradle:** Verifica la integridad criptográfica del ejecutable local para evitar inyecciones de dependencias corruptas.
2. **Entorno Java:** Configura la distribución **Temurin JDK 17**.
3. **Ejecución del Bloque Integrado:** Mediante una sola instrucción secuencial de Gradle se ejecutan:
   * `testDebugUnitTest`: Pruebas de la capa lógica.
   * `jacocoTestReport`: Generación de informes de cobertura de código.
   * `detekt`: Análisis estático de código (*code smells* y complejidad).
   * `lint`: Verificación de buenas prácticas nativas de Android (falla el pipeline ante errores críticos de Lint: `abortOnError = true`).
   * `assembleDebug`: Compilación del APK de depuración.
4. **Almacenamiento de Artefactos:** * Sube los reportes generados a GitHub en la carpeta `reports-and-coverage`.
   * Sube el paquete ejecutable resultante (`app-debug.apk`) a los artefactos bajo el nombre `app-debug`.
5. **Inspección de SonarCloud:** Si el evento ocurre en las ramas protegidas (`master`, `develop`) o en un Pull Request, ejecuta `./gradlew sonar` para inyectar métricas de calidad en el dashboard centralizado de SonarCloud.

#### Trabajo B: Pruebas Instrumentadas en Emulador (`instrumented-tests`)
Para mitigar la complejidad de probar la interfaz visual en un entorno sin pantalla (*headless*), el pipeline:
1. Habilita aceleración por hardware **KVM** dentro del contenedor de Ubuntu.
2. Utiliza la acción `reactivecircus/android-emulator-runner` para instanciar un emulador **Pixel 6 Pro con Android API 29 (Google APIs)** en arquitectura `x86_64`.
3. Inyecta configuraciones de sistema a través de ADB, forzando la región en castellano (`es-ES`) y desactivando animaciones del sistema para evitar falsos negativos (*flakiness*).
4. Ejecuta de forma aislada `./gradlew connectedDebugAndroidTest`.

---

## 2. Workflow de Distribución: Release APK (`release.yml`)

Este flujo se activa exclusivamente cuando se crea y sube una **etiqueta de versión (Git Tag)** que cumpla el patrón `v*` (por ejemplo, `v2.0.0`).

### Flujo de Publicación Automatizada
1. Valida el entorno con JDK 17 y Gradle.
2. Genera de forma limpia el artefacto ejecutable.
3. Renombra automáticamente el APK generado para incluir la versión semántica extraída del tag de Git (`LKS_Parking-v2.0.0.apk`).
4. **Crea una GitHub Release Formal:** Publica un lanzamiento en el repositorio con notas de cambios generadas automáticamente (`generate_release_notes: true`) y adjunta el `.apk` final para su descarga directa por parte de los coordinadores y testers de LKS Next.

---

## Reglas de Exclusión de Cobertura y Calidad

Para mantener las métricas realistas y enfocadas en la lógica del negocio (`ViewModels`, `Repositories`, `Utils`), tanto el generador de informes **JaCoCo** como **SonarCloud** tienen configurada la exclusión estricta de componentes visuales o clases auto-generadas.

**Clases Excluidas del Análisis:**
* Clases de recursos, configuración o manifiesto de Android (`**/R.class`, `**/BuildConfig.*`, `**/Manifest*.*`).
* Pantallas completas y componentes reusables de UI (`**/ui/pages/**`, `**/ui/components/**`, `**/ui/theme/**`, `**/MainActivity.*`).
* Pruebas automatizadas y suites de tests (`**/*Test*.*`).
* Módulos de infraestructura y listeners de Firebase en segundo plano (`**/MyFirebaseMessagingService.*`, `**/NotificationReceiver.*`, `**/AuthManager.*`).