# Historias de Usuario  
Sistema de Gestión de Actas y Compromisos

## HU-01 – Iniciar sesión

**Rol:** Usuario  
**Historia:**  
Como usuario, quiero iniciar sesión en el sistema para acceder a las funcionalidades según mi rol.

**Criterios de aceptación:**
- El usuario debe ingresar correo y contraseña
- El sistema valida credenciales
- Si son correctas, permite el acceso
- Si son incorrectas, muestra mensaje de error

**Prioridad:** Alta


## HU-02 – Crear Acta de Reunión

**Rol:** Secretario  
**Historia:**  
Como secretario, quiero crear un acta de reunión para registrar los acuerdos y compromisos generados.

**Criterios de aceptación:**
- La fecha de la reunión es obligatoria
- Se debe ingresar lugar de la reunión
- Se debe registrar al menos un asistente
- El acta se crea en estado “Borrador”

**Prioridad:** Alta


## HU-03 – Editar Acta de Reunión

**Rol:** Secretario  
**Historia:**  
Como secretario, quiero editar un acta en estado borrador para corregir o completar la información.

**Criterios de aceptación:**
- Solo actas en estado “Borrador” pueden editarse
- Se pueden modificar asistentes y observaciones
- Los cambios se guardan correctamente

**Prioridad:** Media


## HU-04 – Cerrar Acta de Reunión

**Rol:** Secretario  
**Historia:**  
Como secretario, quiero cerrar un acta de reunión para evitar modificaciones posteriores.

**Criterios de aceptación:**
- El acta debe tener al menos un compromiso
- Al cerrarse, no puede ser editada
- El estado cambia a “Cerrada”

**Prioridad:** Alta


## HU-05 – Crear Compromiso

**Rol:** Secretario  
**Historia:**  
Como secretario, quiero crear compromisos dentro de un acta para asignar responsabilidades.

**Criterios de aceptación:**
- El compromiso debe tener una descripción
- Se debe asignar un responsable
- Se debe definir una fecha límite
- El compromiso inicia en estado “Pendiente”

**Prioridad:** Alta


## HU-06 – Cambiar Estado del Compromiso

**Rol:** Responsable  
**Historia:**  
Como responsable, quiero actualizar el estado de un compromiso para informar su avance.

**Criterios de aceptación:**
- Estados permitidos: Pendiente, En progreso, Cumplido
- Solo el responsable puede cambiar el estado
- El sistema guarda la fecha de actualización

**Prioridad:** Media


## HU-07 – Adjuntar Evidencia

**Rol:** Responsable  
**Historia:**  
Como responsable, quiero adjuntar evidencias a un compromiso para demostrar su cumplimiento.

**Criterios de aceptación:**
- Se permiten archivos PDF o imágenes
- El archivo no debe superar el tamaño permitido
- La evidencia queda asociada al compromiso

**Prioridad:** Media


## HU-08 – Consultar Compromisos

**Rol:** Usuario  
**Historia:**  
Como usuario, quiero consultar los compromisos para conocer su estado y responsables.

**Criterios de aceptación:**
- Se pueden filtrar compromisos por estado
- Se pueden buscar por responsable
- Se muestra la fecha límite

**Prioridad:** Baja
