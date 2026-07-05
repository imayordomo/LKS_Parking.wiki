# 📋 Requisitos del Proyecto y Matriz de Cumplimiento

Esta sección detalla el conjunto de requisitos funcionales, restricciones de negocio, requisitos técnicos y criterios de calidad exigidos formalmente por el **Aula de Empresa de Movilidad LKS Next y UPV/EHU**.

---

## 1. Requisitos Funcionales (RF)

### RF-01: Gestión de Usuarios y Autenticación
* **Registro e Inicio de Sesión:** El sistema exige una cuenta autenticada para acceder. La autenticación se realiza mediante **Firebase Auth** utilizando el flujo de Autenticación Básica (Correo electrónico corporativo y contraseña).
* **Recuperación de Credenciales:** La pantalla de acceso implementa un flujo nativo para la gestión de contraseñas olvidadas ("Olvidé mi contraseña").

### RF-02: Gestión Operativa de Reservas
* **Creación de Reservas:** Permite reservar una plaza libre seleccionando un día específico y un tramo horario.
* **Restricción Temporal (Antelación):** Las reservas solo pueden programarse desde el día actual hasta un máximo de **7 días naturales** de antelación.
* **Restricción Temporal (Duración):** Una reserva individual no puede exceder las **9 horas continuas** de duración.
* **Modificación y Cancelación:** El usuario tiene la facultad de editar los parámetros o cancelar por completo sus reservas vigentes.
* **Historial de Uso:** Opción de visualizar las reservas activas/futuras y un histórico completo de las reservas realizadas durante el último mes.

### RF-03: Visualización e Interfaz de Plazas
* **Mapa de Disponibilidad:** La interfaz de reserva muestra de forma interactiva e inequívoca el estado de ocupación (libre/ocupado) de todas las plazas del parking para el día seleccionado.
* **Validación de Solapamiento:** El sistema impide la confirmación de una reserva si el período de tiempo seleccionado coincide total o parcialmente con otra reserva preexistente en la misma plaza.

### RF-04: Notificaciones Automatizadas (Alertas de Tiempo)
El sistema despacha notificaciones automáticas al dispositivo del usuario ante dos eventos críticos:
1.  **Aviso de Inicio:** Alerta cuando faltan **30 minutos** para el comienzo de una reserva confirmada.
2.  **Aviso de Finalización:** Alerta cuando faltan **15 minutos** para que expire el tiempo de la reserva activa.

---

## 2. Reglas de Negocio y Tipologías de Plaza

El parking no es homogéneo; está segmentado para soportar la diversidad de la flota corporativa. El sistema valida las reservas cruzando el tipo de vehículo del usuario con la categoría de la plaza:
* **Plazas con Cargador Eléctrico:** Reservadas para vehículos híbridos o eléctricos puros.
* **Plazas para Movilidad Reducida (PMR / Minusválidos):** Plazas con dimensiones protegidas para usuarios autorizados.
* **Plazas para Motocicletas:** Dimensionadas específicamente para vehículos de dos ruedas.
* **Plazas Estándar (Normales):** Para vehículos de combustión tradicionales.

---

## 3. Requisitos Técnicos y de Infraestructura (RT)

* **Lenguaje y Framework:** Desarrollado nativamente en **Kotlin**, adoptando el patrón arquitectónico **MVVM (Model-View-ViewModel)** y utilizando **Jetpack Compose** para la capa de presentación.
* **Evolución del Almacenamiento:** * *Fase Inicial:* Almacenamiento local en la memoria del dispositivo.
    * *Fase Actual:* Persistencia integrada en la nube mediante **Cloud Firestore**.
* **Nomenclatura Corporativa:** El identificador del paquete base sigue la estructura estricta `com.lksnext.ParkingIMayordomo` (Inicial + Apellido).

---

## 4. Calidad de Código y Pruebas Automatizadas

* **Aseguramiento de Calidad (Quality Gate):** Integración con **SonarCloud** vinculada a reglas en local mediante **SonarLint**. Es obligatorio solventar cualquier *issue* o vulnerabilidad para mantener el indicador del Quality Gate en verde.
* **Pruebas Unitarias:** Cobertura estricta del **100% sobre los métodos más relevantes de los ViewModels** empleando JUnit 4 y MockK. Las métricas se exportan y visualizan directamente en el dashboard de SonarCloud.
* **Pruebas Funcionales (UI):** Automatización de flujos de extremo a extremo (E2E) con **Espresso**, validando el comportamiento de la interfaz ante reservas exitosas, cancelaciones y manejo de excepciones por colisión horaria.

---

## 5. Gestión del Repositorio y Entrega

* **Metodología Git:** Uso estricto de **GitFlow** como modelo de ramificación.
    * La rama `main` custodia la versión estable de revisión (**v1.0.0** y superiores).
    * La rama `develop` actúa como integradora, contando con un pipeline de **GitHub Actions** que compila y testea el proyecto ante cualquier cambio.
* **Políticas de GitHub:** El repositorio se aloja de forma pública en una cuenta estudiantil verificada (*GitHub Student Developer Pack*) y se concede acceso de administración/revisión a la cuenta de la organización: `https://github.com/AulaEmpresaLKS`.