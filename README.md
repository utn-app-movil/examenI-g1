# examenI

## Citas

- **Estudiante** Pablo Aguero
- **Rama** `pablo-aguero`
- **Rama base** `development` (`c233a95`)

La pantalla de Citas permite crear, listar, editar y eliminar citas con el repositorio en memoria del proyecto base. El formulario registra los datos personales y de contacto del paciente, el nombre del médico, la especialidad, la fecha y la hora. Valida que el ID sea único y que la fecha y hora de la cita sean posteriores al momento del guardado. Al editar o eliminar una cita existente, pide confirmación.

### Errores y soluciones

| Error encontrado | Causa | Solución aplicada o propuesta |
| --- | --- | --- |
| Al guardar, la aplicación mostraba un mensaje de éxito y la cita seguía sin aparecer en el listado. | Las llamadas al repositorio estaban comentadas en el proyecto base y el listado siempre recibía `emptyList()`. | `AppViewModel` conecta el formulario y el listado al mismo repositorio en memoria. El listado vuelve a consultar las citas guardadas al abrirse o al volver del formulario. |
| El formulario podía aceptar IDs duplicados. | La validación original usaba la condición `null != null`, que siempre da falso. | El modelo de vista busca el ID antes de crear una cita. Al editar, el ID de la cita permanece fijo. |
| En el proyecto base original, el adaptador compartido mostraba el registro anterior en cada fila a partir de la segunda. | El adaptador usaba `position - 1` para las posiciones mayores que cero. | El cambio `c233a95` de `development` corrigió el índice del adaptador compartido. El adaptador de Citas usa la posición de la fila y muestra el nombre del paciente, el ID, el médico, la especialidad, la fecha y la hora. |
| Los textos de ayuda del formulario aparecen en español incluso cuando el emulador está configurado en inglés. | El diseño original define textos como `Nombre` directamente en `android:hint`. Android muestra cada ayuda mientras su campo está vacío. Los recursos en inglés del proyecto base cubren títulos, botones y mensajes. Hacen falta las entradas de cada campo y de las especialidades. | El formulario entregado conserva los textos de ayuda originales. El requisito de inglés queda pendiente para esas etiquetas. Si el profesor proporciona o autoriza los recursos, se pueden sustituir los valores directos de `android:hint` y `android:text` por referencias `@string`, usar las traducciones autorizadas en el selector y el listado, y conservar las entradas compartidas existentes. |

### Capturas y evidencias de depuración

La primera captura muestra el formulario para una cita nueva en el emulador configurado en inglés. Las capturas del dispositivo muestran el formulario lleno, una cita guardada y los dos diálogos de confirmación. Los datos personales están cubiertos.

| Cita nueva | Cita guardada |
| --- | --- |
| [<img src="docs/appointments/evidence/00-appointment-form.png" width="205" alt="Formulario vacío en el emulador configurado en inglés">](docs/appointments/evidence/00-appointment-form.png) | [<img src="docs/appointments/evidence/02-saved-appointment.png" width="205" alt="Cita guardada en el listado">](docs/appointments/evidence/02-saved-appointment.png) |

| Formulario lleno | Confirmación de edición | Confirmación de eliminación |
| --- | --- | --- |
| [<img src="docs/appointments/evidence/01-filled-form.png" width="205" alt="Formulario lleno con los datos personales cubiertos">](docs/appointments/evidence/01-filled-form.png) | [<img src="docs/appointments/evidence/04-update-confirmation.png" width="205" alt="Diálogo de confirmación antes de guardar cambios en una cita">](docs/appointments/evidence/04-update-confirmation.png) | [<img src="docs/appointments/evidence/03-delete-confirmation.png" width="205" alt="Diálogo de confirmación antes de eliminar una cita">](docs/appointments/evidence/03-delete-confirmation.png) |

| Prueba | Resultado registrado |
| --- | --- |
| Guardar una cita en el commit original `3769c54` de `development`. | El registro del emulador mostró cero filas después de guardar. |
| Guardar y volver a abrir una cita con el formulario restaurado, cambiar su dirección, eliminarla y cancelar una edición. | Pasó en el emulador. |
| Consultar los detalles de la cita en el listado y comprobar el cambio de médico después de editarla. | Pasó en el emulador. |
| Rechazar IDs duplicados y fechas pasadas o inválidas. | Pasó con la versión anterior del formulario, que usaba la misma lógica de validación. |

[Registro del emulador y hallazgos del código](docs/appointments/evidence/debugging.txt)
## Vaccination Control - Carlos

**Student:** Carlos

**Branch:** `Caguirret`

**Scenario:** 2 - Vaccination Control

**Course:** Mobile Devices Programming I

### 1. Description

This module implements vaccination record management for patients.

The application allows users to register, view, update, and delete vaccination records using an in-memory repository.

Each record contains patient information, vaccine type, vaccination location, and vaccination date and time.

### 2. Implementation

The following components were implemented or updated:

| File | Responsibility |
|---|---|
| `VacRecord.kt` | Vaccination entity extending `Person`. |
| `VacViewModel.kt` | CRUD operations and duplicate validation. |
| `VacCrudActivity.kt` | Registration, editing, deletion, and input validation. |
| `VacListActivity.kt` | Display of vaccination records. |
| `ListAdapter.kt` | Correction of an indexing error authorized by the professor. |

The implementation follows object-oriented programming principles, including inheritance, encapsulation, and separation of responsibilities.

### 3. Functional Testing

The application was tested using the Android Studio emulator.

| Test | Result |
|---|---|
| Create vaccination record | Passed |
| Display registered patients | Passed |
| Update patient information | Passed |
| Delete vaccination record | Passed |
| Confirm deletion | Passed |
| Reject duplicate identifiers | Passed |
| Reject empty identifiers | Passed |
| Reject future vaccination dates | Passed |
| Build Android application | Passed |

### 4. Evidence

**Registration and listing**

![Registration evidence](evidencias/Creacion%20del%20registro%20de%20un%20cliente%20para%20vacunacion.png)

![Vaccination listing](evidencias/Listado%20de%20registro%20de%20vacunacion.png)

**Update operation**

![Before update](evidencias/vacunacion\_actualizacion\_exitosa\_antes.png)

![After update](evidencias/vacunacion\_actualizacion\_exitosa\_despues.png)

**Delete operation**

![Delete confirmation](evidencias/Confirmacion%2C%20desea%20eliminar.png)

![Deleted record](evidencias/eliminado.png)

**Validation tests**

![Duplicate identifier](evidencias/la%20informacion%20duplicada%20de%20cedula.png)

![Empty identifier](evidencias/cedula%20vacia%20no%20es%20valida.png)

![Future date validation](evidencias/fecha%20futura%20invalida.png)

### 5. Original Code Issues

During development, several issues were identified in the original project.

**Issue 1: Incorrect RecyclerView indexing**

File: `ListAdapter.kt`

The original implementation selected the previous element for positions greater than zero, causing duplicate entries and incorrect visualization.

**Solution:** The adapter was updated to use `items[position]`, with explicit authorization from the professor.

![Original listing issue](evidencias/error\_listado\_multiples\_registros.png)

**Issue 2: Missing duplicate validation in the repository**

File: `MemoryManager.kt`

The original `add()` method inserts elements without checking duplicate identifiers.

**Recommended solution:** Implement identifier validation before inserting records.

The original repository was preserved. Duplicate validation was implemented in `VacViewModel`.

**Issue 3: Record position changes during updates**

File: `MemoryManager.kt`

The original `update()` implementation deletes an existing record and appends it again, potentially changing its position.

**Recommended solution:** Replace the matching element directly.

**Issue 4: Mutable internal collection exposure**

File: `MemoryManager.kt`

The `getAll()` method returns the internal mutable collection directly.

**Recommended solution:** Return a defensive copy or read-only representation of the collection.

The original implementation was not modified.

![MemoryManager issues](evidencias/Errores%20en%20memoryManager.png)

### 6. Known Limitations

\- Records are stored in memory and are not persisted after the application process terminates.

\- The current implementation uses the patient identifier as the vaccination record identifier, allowing only one record per identifier.

\- Existing string resources are reused according to the examination restrictions. Some validation messages are generic.

\- The original shared infrastructure contains limitations documented above.

### 7. Build Verification

The project was compiled using the Gradle Wrapper:

`.\\gradlew.bat :app:assembleDebug`

**Result:** `BUILD SUCCESSFUL`

### 8. Conclusion

The vaccination management module successfully implements the four CRUD operations and validates required information, duplicate identifiers, and vaccination dates.

The development process included implementation, compilation, emulator testing, identification of original code issues, and documentation of technical findings.

The project preserves the restricted shared components, except for the explicitly authorized adapter correction.
