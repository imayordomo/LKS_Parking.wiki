Es crucial que esta sección basada en la auditoría técnica aparezca en la Wiki para guiar los pasos antes de lanzar el proyecto a producción.

```markdown
# Cumplimiento Legal y Privacidad (Auditoría de Cumplimiento)

**Última revisión técnica:** 2026-07-05  
**Ámbito:** RGPD (UE) + LOPDGDD (España) + Leyes de distribución de parkings en España.

---

## Diagnóstico del RGPD / LOPDGDD

### Aspectos Correctos (Buenas Prácticas)
* **Minimización de Datos:** Solo se recopilan los datos estrictamente necesarios para la operativa (nombre, email corporativo, matrícula y tipo de vehículo).
* **Seguridad en Tránsito:** Tráfico cifrado mediante HTTPS garantizado por la directiva `android:usesCleartextTraffic="false"`.
* **Control de Accesos:** Consultas de Firestore acotadas estrictamente por el identificador del usuario (`userId`).
* **Derecho al Olvido (Eliminación de Cuenta):** Actualmente el botón `logout()` solo borra el estado local. Se debe programar una función que elimine de Firestore los datos del usuario si este solicita la baja (Art. 17 RGPD).

### Brechas Críticas a Resolver
El análisis técnico del código detectó los siguientes puntos que requieren corrección legal inmediata:
1.  **Ausencia de Política de Privacidad:** Es obligatorio informar detalladamente a los usuarios sobre quién procesa sus datos (Google/Firebase), la retención de los mismos y sus derechos (Arts. 13-14 RGPD).
2.  **Mecanismo de Consentimiento:** Se debe implementar un checkbox de aceptación expresa de términos en el formulario de registro (Arts. 6-7 RGPD).
3.  **Política de Retención:** Los datos de reservas pasadas y notificaciones se guardan indefinidamente. Se requiere un script automatizado de limpieza periódica.

---

## 🚗 Cumplimiento de Normativa de Aparcamientos

La aplicación **cumple de manera excelente** con las directrices de distribución de espacios (Real Decreto 505/2007, CTE DB-SUA y Ley 15/2022 de igualdad de trato):
* Garantiza plazas reservadas para Personas con Movilidad Reducida (PMR) y vehículos eléctricos.
* Aplica un criterio democrático y no discriminatorio de asignación ("el primero que llega, reserva" / *First-come-first-served*).

### Recomendaciones de Mejora:
* **Validación de Matrículas:** Incorporar expresiones regulares (Regex) para asegurar que las matrículas introducidas cumplen el formato oficial de la DGT (RD 2822/1998).
* **Verificación de PMR:** Añadir una solicitud o aviso de verificación para evitar que usuarios se auto-declaren con movilidad reducida sin poseer la tarjeta oficial de estacionamiento.