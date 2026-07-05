# 📋 Registro de Decisiones Técnicas y de Negocio

Este espacio documenta los fundamentos de diseño del proyecto, divididos en dos categorías esenciales:
1. **ADR (Architecture Decision Records):** Decisiones estructurales de alto nivel que impactan al sistema completo y son costosas de modificar.
2. **BDR (Business & Development Decision Records):** Reglas de negocio, validaciones lógicas, políticas de calidad y excepciones de desarrollo.

---

## 1. ADR: Decisiones de Arquitectura

### ADR-01: Adopción de MVVM + Unidirectional Data Flow (UDF)
* **Contexto:** Se requería una arquitectura limpia, mantenible y escalable nativa para Android.
* **Decisión:** Separar la interfaz visual (Jetpack Compose) de la lógica de presentación usando `ViewModels`. El estado se expone a la vista de forma reactiva y en un único sentido mediante `StateFlow` inmutables.
* **Consecuencia:** Facilidad para realizar pruebas unitarias aisladas en los ViewModels y desacoplamiento de la UI.

### ADR-02: Estado Centralizado Mediante Firebase Snapshot Listeners
* **Contexto:** El estado del parking (ocupación, reservas) cambia constantemente. El *polling* periódico consume datos y batería.
* **Decisión:** Utilizar `AuthManager` como un Singleton central que escucha activamente los cambios en Cloud Firestore a través de *Snapshot Listeners*.
* **Consecuencia:** El sistema es 100% reactivo (Event-Driven). Cualquier actualización en la base de datos se refleja de inmediato en la app.

### ADR-03: Inyección de Dependencias Manual (`ViewModelFactory`)
* **Contexto:** Evaluar el uso de frameworks de DI (como Hilt o Dagger) vs el tiempo de desarrollo y tamaño del proyecto.
* **Decisión:** Implementar inyección de dependencias manual mediante factorías especializadas.
* **Consecuencia:** El proyecto se mantiene ligero y sin código auto-generado complejo (boilerplate), aunque centraliza el acoplamiento en el `AuthManager`.

---

## 💼 2. BDR: Decisiones de Negocio y Desarrollo

### BDR-01: Validación de Unicidad de Matrículas
* **Contexto:** Un vehículo en el mundo real posee una identificación única (matrícula). El sistema debe evitar que múltiples usuarios registren la misma matrícula, previniendo fraudes o duplicidad en las reservas.
* **Decisión:** Validar la unicidad de la matrícula en la capa de lógica de negocio (`VehicleViewModel`/`Firestore Rules`) antes de permitir el almacenamiento en la colección `/vehiculos`. Si el string de la matrícula ya existe vinculado a otro `userId`, el sistema aborta y lanza una excepción visual.
* **Consecuencia:** Consistencia total de datos. Evita colisiones lógicas donde dos coches distintos intenten ocupar una plaza bajo la misma reserva.

### BDR-02: Exclusiones Críticas en el Análisis de SonarCloud y JaCoCo
* **Contexto:** Forzar una cobertura del 100% o pasar métricas de "code smells" sobre interfaces de usuario o archivos de configuración genera código artificial (*falsos positivos*) y reduce la velocidad de desarrollo.
* **Decisión:** Excluir explícitamente del cómputo de cobertura de JaCoCo y del escaneo de SonarCloud todos los componentes visuales, configuraciones de Firebase y clases generadas por el SDK.
* **Justificación de Exclusiones:**
    * `**/ui/pages/**`, `**/ui/components/**`, `**/ui/theme/**`, `MainActivity`: La interfaz de usuario en Compose se valida mediante pruebas instrumentadas/UI, no por pruebas de cobertura de líneas lógicas.
    * `**/AuthManager.*`, `**/MyFirebaseMessagingService.*`, `NotificationReceiver`: Componentes de infraestructura con dependencias directas a SDKs externos de Google difíciles de simular en entornos aislados de CI.
    * `**/R.class`, `**/BuildConfig.*`, `**/Manifest*`: Archivos auto-generados por las herramientas de construcción de Android.
* **Consecuencia:** Las métricas de SonarCloud se concentran en la calidad de la lógica pura (`ViewModels`, `Repositories`, `Utils`), mostrando porcentajes de salud del código reales y accionables.

### BDR-03: Implementación Universal del Reporte de Incidencias
* **Contexto:** El parking físico experimenta imprevistos cotidianos (plazas ocupadas indebidamente, estaciones de carga eléctrica averiadas, suciedad o daños estructurales). 
* **Decisión:** Diseñar e implementar un flujo universal de **Reporte de Incidencias** accesible para **todos los usuarios autenticados**, sin importar el uso de las plazas o tipo de vehículo. Cada reporte genera un documento en la colección raíz `/reportes` con estados mutables (`PENDING`, `IN_PROGRESS`, `RESOLVED`).
* **Consecuencia:** Empoderamiento de la comunidad de empleados para el automantenimiento del parking, integrando de forma nativa la telemetría del estado físico del estacionamiento con el sistema digital de reservas.