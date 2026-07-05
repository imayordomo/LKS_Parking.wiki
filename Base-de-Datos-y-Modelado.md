# Base de Datos y Persistencia

LKS Parking utiliza **Cloud Firestore** (NoSQL) como su motor principal de persistencia en la nube.

## Colecciones y Rutas

| Ruta en Firestore | Propósito |
| :--- | :--- |
| `/usuarios` | Documentos con el perfil básico del usuario. |
| `/usuarios/{userId}/notificaciones` | Subcolección con las notificaciones recibidas por cada usuario. |
| `/reservas` | Registro global de las reservas de plazas de parking. |
| `/vehiculos` | Inventario de vehículos vinculados a los usuarios. |
| `/reportes` | Registro de incidencias reportadas en el parking. |

## Diagrama Entidad-Relación (ERD)

```mermaid
erDiagram
    USER ||--o{ VEHICLE : owns
    USER ||--o{ RESERVATION : creates
    USER ||--o{ REPORT : submits
    USER ||--o{ NOTIFICATION : receives

    USER {
        string id
        string email
        string name
        string profileImage
        string fcmToken
    }

    VEHICLE {
        string id
        string userId
        string type
        string licensePlate
    }

    RESERVATION {
        string id
        int spotNumber
        string date
        string startTime
        string endTime
        string userId
        string vehicleId
        string groupId
    }

    REPORT {
        string id
        string userId
        string title
        string description
        string status
    }

    NOTIFICATION {
        string id
        string userId
        string title
        string message
        boolean read
    }