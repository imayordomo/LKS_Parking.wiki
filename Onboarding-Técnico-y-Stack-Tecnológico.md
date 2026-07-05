# Onboarding Técnico y Stack Tecnológico

Esta sección contiene las especificaciones técnicas rigurosas del entorno de desarrollo de **LKS Parking**. Su objetivo es guiar la instalación limpia del espacio de trabajo y detallar las dependencias activas del proyecto.

---

## Especificaciones de la Plataforma (Android SDK)

Las directrices del motor Android están alineadas con las últimas actualizaciones del ecosistema y los requisitos de la Google Play Store para 2026:

* **`compileSdk` / `targetSdk`:** `36` (Android 16 de vanguardia).
* **`minSdk`:** `24` (Garantiza compatibilidad retroactiva hasta un ~95% de dispositivos Android activos en el mercado, manteniendo soporte nativo para características modernas).
* **Compatibilidad de Código:** Forzada a **Java 17 / JVM 17** tanto en las opciones de compilación de Kotlin como en las tareas de formateo estático de Detekt.
* **Idioma:** Empaquetado optimizado deshabilitando la división por lenguaje de recursos (`enableSplit = false`) para dar soporte fluido a la internacionalización local (`LocaleManager`).

---

## Stack Tecnológico y Dependencias

El proyecto gestiona la inyección de sus librerías mediante catálogos de versiones centralizados (`libs.versions.toml`).

### Capa de Interfaz de Usuario (UI) y Arquitectura
* **Lenguaje Base:** Kotlin `2.2.10`
* **UI Framework:** Jetpack Compose (BOM `2024.12.01`) con soporte extendido para iconos de Material Design 3 (`material.icons.extended`).
* **Navegación:** `androidx.navigation.compose` para gestionar la pila de pantallas de manera tipada.
* **Manejo de Estado:** Lógica reactiva nativa mediante `StateFlow`.
* **Inyección de Dependencias:** Mecanismo desacoplado manual implementado con `ViewModelFactory`.

### Servicios Cloud e Infraestructura (Firebase Ecosystem)
El proyecto utiliza la plataforma Firebase integrada mediante su BOM para evitar discrepancias de versiones:
* **Firebase Auth:** Control y validación estricta de dominios de usuario.
* **Cloud Firestore:** Base de datos NoSQL orientada a documentos en tiempo real.
* **Cloud Messaging (FCM):** Motor de despacho de notificaciones push.
* **Crashlytics / Performance Monitoring:** Herramientas de telemetría de errores y rendimiento en producción.

### Ecosistema de Calidad y Pruebas
* **Pruebas Unitarias:** JUnit 4 + MockK (Mocks optimizados para Kotlin) + Coroutines Test.
* **Pruebas de Flujos Reactivos:** **Turbine** (Librería especializada en aserciones rápidas sobre flujos y `StateFlow`).
* **Pruebas de UI e Instrumentadas:** Espresso Core + UI Test JUnit 4 + UI Test Manifest (debug) + UI Automator (para interacciones a nivel de sistema operativo).
* **Análisis de Deuda Técnica:** Detekt (configurado con reglas estrictas en `../config/detekt/detekt.yml`).

---

## Solución de Conflictos Técnicos Conocidos

### 1. Conflicto Firebase Performance vs JaCoCo (Entorno Debug)
**Problema:** El plugin de instrumentación automatizada de Firebase Performance Monitoring interfiere con la inserción de contadores de cobertura bytecode que inyecta JaCoCo durante la ejecución de pruebas unitarias locales de debug.
**Solución:** Se ha desactivado explícitamente la instrumentación de rendimiento en el bloque de compilación de depuración (`buildTypes.debug`) dentro del `build.gradle.kts`:
```kotlin
debug {
    enableUnitTestCoverage = true
    configure<com.google.firebase.perf.plugin.FirebasePerfExtension> {
        setInstrumentationEnabled(false)
    }
}