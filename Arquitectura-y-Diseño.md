# Arquitectura y Flujo de Datos

El repositorio de LKS Parking está estructurado siguiendo el patrón de arquitectura **MVVM (Model-View-ViewModel)** complementado por una capa de abstracción de repositorios y una fuente de estado global respaldada por Firebase.

## Estructura del Proyecto

El código fuente bajo `com.lksnext.ParkingIMayordomo` se organiza en tres paquetes fundamentales:

* **`data/`:** Contiene los modelos de datos (POJOs), las implementaciones de los repositorios (`ParkingRepositoryImpl`) y la lógica de conexión con Firebase.
* **`ui/`:** Aloja los componentes visuales reutilizables, las pantallas completas (`pages`), los temas, estilos visuales (Material Design 3) y los `ViewModels`.
* **`utils/`:** Clases de utilidad general, constantes del sistema y el gestor de localización (`LocaleManager`).

## Diagrama de Componentes

El flujo de dependencias y comunicación sigue la siguiente estructura jerárquica:

```mermaid
flowchart TD
    UI[Compose Screens] --> VM[Screen ViewModels]
    VM --> REPO[ParkingRepository]
    REPO --> AUTH[AuthManager Singleton]
    AUTH --> AUTHSDK[Firebase Auth]
    AUTH --> FIRESTORE[Firestore]
    AUTH --> FCM[Firebase Messaging]
    AUTH --> REMINDERS[ReservationReminderManager]
    UI --> LOCALE[LocaleManager]
    UI --> NAV[Compose Navigation]