# Bienvenid@ a la Wiki de LKS Parking 🚗

**LKS Parking** es una aplicación móvil Android desarrollada en el marco del **Aula de Empresa de Movilidad LKS Next y UPV/EHU 2026**. Su objetivo es gestionar de forma eficiente las reservas de plazas de aparcamiento para los empleados y usuarios autorizados de las oficinas de LKS Next.

---

## Índice de la Wiki

Para facilitar la navegación, la documentación se ha dividido en las siguientes secciones:

* **[Requisitos del Proyecto](Requisitos-del-Proyecto):** Requisitos mínimos solicitados y su estado de cumplimiento.
* **[Arquitectura y Diseño](Arquitectura-y-Diseño):** Patrón MVVM, flujo de datos y el diagrama general del sistema.
* **[Registro de Decisiones (ADR)](Registro-de-Decisiones):** Por qué se eligieron ciertas tecnologías y enfoques de diseño.
* **[Guía de Instalación y Configuración](Guía-de-Instalación):** Cómo clonar, configurar Firebase y arrancar el proyecto localmente.
* **[Base de Datos y Modelado](Base-de-Datos):** Estructura de colecciones de Firestore, modelos de datos y relaciones ER.
* **[Manual de Pruebas y Calidad](Manual-de-Pruebas):** Stack de testing (MockK, Turbine), cobertura con JaCoCo y análisis con Detekt.
* **[Integración Continua (CI/CD)](CI-CD):** Explicación del workflow automatizado en GitHub Actions.
* **[Cumplimiento Legal y Privacidad](Cumplimiento-Legal):** Revisión de conformidad con el RGPD, LOPDGDD y normativas de distribución de aparcamientos en España.

---

## Características Clave del Sistema

* **Autenticación Corporativa:** Restringido estrictamente a correos `@lksnext.com`.
* **Reserva Inteligente:** Gestión con antelación máxima de 7 días y un límite de 9 horas por sesión.
* **Visualización en Tiempo Real:** Mapa interactivo del estado del parking mediante listas y cuadrículas (Grid View).
* **Gestión de Vehículos:** Soporte para coches estándar, eléctricos, motocicletas y vehículos de PMR (Personas con Movilidad Reducida).
* **Reporte de Incidencias:** Flujo integrado para notificar desperfectos o plazas indebidamente ocupadas.
* **Internacionalización:** Soporte completo para Castellano, Euskera e Inglés.
