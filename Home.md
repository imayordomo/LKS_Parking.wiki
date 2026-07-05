# Bienvenid@ a la Wiki de LKS Parking 🚗

**LKS Parking** es una aplicación móvil Android desarrollada en el marco del **Aula de Empresa de Movilidad LKS Next y UPV/EHU 2026**. Su objetivo es gestionar de forma eficiente las reservas de plazas de aparcamiento para los empleados y usuarios autorizados de las oficinas de LKS Next.

---

## Índice de la Wiki

Para facilitar la navegación, la documentación se ha dividido en las siguientes secciones:

* **[Requisitos del Proyecto](Requisitos-del-Proyecto):** Requisitos mínimos exigidos por el aula de empresa y estado de cumplimiento.
* **[Arquitectura y Diseño](Arquitectura-y-Diseño):** Patrón MVVM, flujo de datos unificado y diagramas de componentes del sistema.
* **[Base de Datos y Modelado](Base-de-Datos-y-Modelado):** Colecciones de Firestore, diagramas entidad-relación y gestión de persistencia.
* **[Registro de Decisiones (ADR y BDR)](Registro-de-Decisiones):** Justificación técnica de las decisiones estratégicas de arquitectura.
* **[Integración y Despliegue Continuo (CI-CD)](Integración-y-Despliegue-Continuo-(CI‐CD)):** Explicación del comportamiento de los pipelines automatizados y el control con SonarCloud.
* **[Onboarding Técnico y Stack Tecnológico](Onboarding-Técnico-y-Stack-Tecnológico):** Versiones de SDK, librerías del proyecto y mitigación de errores conocidos de compilación.
* **[Cumplimiento Legal y Privacidad](Cumplimiento-Legal-y-Privacidad):** Auditoría técnica frente al RGPD, LOPDGDD y normativas de asignación de aparcamientos.

---

## Características Clave del Sistema

* **Autenticación Corporativa:** Restringido estrictamente a correos `@lksnext.com`.
* **Reserva Inteligente:** Gestión con antelación máxima de 7 días y un límite de 9 horas por sesión.
* **Visualización en Tiempo Real:** Mapa interactivo del estado del parking mediante listas y cuadrículas (Grid View).
* **Gestión de Vehículos:** Soporte para coches estándar, eléctricos, motocicletas y vehículos de PMR (Personas con Movilidad Reducida).
* **Reporte de Incidencias:** Flujo integrado para notificar desperfectos o plazas indebidamente ocupadas.
* **Internacionalización:** Soporte completo para Castellano, Euskera e Inglés.
