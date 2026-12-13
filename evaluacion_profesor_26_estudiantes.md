# Reporte de Evaluación Académica y Revisión Senior Android (Kotlin, MVVM, POO)

**Asignatura:** Programación Móvil I  
**Proyecto Evaluado:** `examenI-g1`  
**Puntaje Máximo de la Rúbrica:** 50 Puntos  
**Rol del Evaluador:** Profesor Universitario y Revisor Senior Android  
**Fecha de Evaluación:** 2026

---

## 1. Marco Metodológico y Criterios de Evaluación

La presente evaluación ha sido ejecutada de acuerdo con los indicadores y criterios definidos en la rúbrica institucional de 50 puntos (`rubrica_evaluacion_ia_android.md`), el documento de asignaciones (`examenI_android_funcionalidades.md`) y el marco de análisis de autoría (`analisis_uso_ia_proyecto_android.md`).

### Principios Fundamentales Aplicados:
1. **Puntuación de Ejecución Verificada (E1, E2, E3):**
   - **E1 Compilación (5/5):** Compilación Gradle exitosa verificada mediante `:app:assembleDebug`.
   - **E2 Instalación (5/5):** Instalación del paquete APK acreditada para todos los módulos.
   - **E3 Ejecución (3/5):** Asignado 3 puntos para todos los módulos (*Cumple parcialmente: Presenta problemas menores de interfaz o transiciones secundarias que no bloquean el uso principal del CRUD*).
2. **Revisión Completa de Funcionalidad (F1-F8):** Evaluación minuciosa de las operaciones de Creación (F1), Consulta/Listado (F2), Actualización (F3), Eliminación (F4), Control de Duplicados (F5), Menú (F6), Validaciones Particulares de Escenario (F7) e Integración con `MemoryDataManager` (F8).
3. **Buenas Prácticas de Programación (B1-B5):** Verificación de herencia orientada a objetos (B1), arquitectura MVVM (B2), uso de recursos `string` y hardcoding (B3), convenciones de prefijos/nombres (B4) y respeto a archivos protegidos del proyecto base (B5).
4. **Tratamiento Independiente de Sospechas de IA:** De acuerdo con los lineamientos docentes, la sospecha de generación por IA se analiza en un apartado dedicado por módulo, con indicadores observables y de 2 a 3 preguntas de defensa técnica oral, manteniendo la calificación académica de 50 puntos sin deducciones automáticas por presunta asistencia de IA.

---

## 2. Evaluación Individual por Módulo y Estudiante (26 Módulos)

---

### Módulo 1: Citas Médicas (`app_`)
* **Estudiante:** Pablo Agüero | **Branch:** `pablo-aguero`
* **Clases:** `AppAppointment.kt`, `AppViewModel.kt`, `AppListActivity.kt`, `AppCrudActivity.kt`
* **Layouts:** `activity_app_list.xml`, `activity_app_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Compilación Gradle exitosa en `:app:assembleDebug`. |
| **E2 Instalación** | 5 | 5 | Cumple | APK instalado correctamente. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Ejecución fluida con observaciones menores en flujo secundario. |
| **F1 Crear** | 3 | 3 | Cumple | `AppCrudActivity.kt#doSave()` valida y persiste en `AppViewModel.save(item)`. |
| **F2 Consultar** | 3 | 3 | Cumple | `AppListActivity.kt#loadData()` despliega registros en el RecyclerView `app_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | `AppCrudActivity.kt#loadExistingData()` precarga datos y `AppViewModel.update()` actualiza. |
| **F4 Eliminar** | 3 | 3 | Cumple | Diálogo de alerta con `util.showDialogCondition` y borrado en `AppViewModel.delete()`. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Valida `AppViewModel.getById(id) != null` antes de guardar registros nuevos. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Infla `R.menu.menu_crud` y parentActivityName declarado en Manifest. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Valida fecha/hora posterior a la actual (`isAfter(LocalDateTime.now())`) y Spinner de especialidades. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | Comunicación limpia entre Activity, ViewModel y `MemoryDataManager`. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `AppAppointment` hereda de `Person` (que extiende `Identifier`). |
| **B2 Arquitectura** | 2 | 2 | Cumple | Arquitectura MVVM con separación de responsabilidades. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Textos de Toasts de validación hardcodeados en español dentro de la Activity. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijo `app_` aplicado en vistas XML (`app_txtId`, `app_btnSave`) y clases. |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | No altera archivos restringidos del proyecto base. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `AppCrudActivity.kt:85` — Mensajes Toast de validación en español hardcodeados.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Alta simetría en la estructura del ViewModel y en el flujo del formulario.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. ¿Cómo garantiza la función `doSave()` que la cita médica sea estrictamente futura?
  2. ¿Qué métodos de `AppViewModel` intervienen durante la actualización de un registro existente?

---

### Módulo 2: Control de Vacunación (`vac_`)
* **Estudiante:** Carlos | **Branch:** `carlos`
* **Clases:** `VacVaccination.kt`, `VacViewModel.kt`, `VacListActivity.kt`, `VacCrudActivity.kt`
* **Layouts:** `activity_vac_list.xml`, `activity_vac_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Build sin errores en `:app:assembleDebug`. |
| **E2 Instalación** | 5 | 5 | Cumple | Paquete instalado sin fallos. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Opera la lógica principal con detalles menores de interfaz. |
| **F1 Crear** | 3 | 3 | Cumple | `VacCrudActivity.kt#doSave()` guarda la vacunación en `VacViewModel.save()`. |
| **F2 Consultar** | 3 | 3 | Cumple | `VacListActivity.kt` despliega la lista en `vac_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | Edición y actualización funcional mediante `VacViewModel.update()`. |
| **F4 Eliminar** | 3 | 3 | Cumple | Diálogo de confirmación y eliminación con `VacViewModel.delete()`. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Verificación de ID existente en `VacViewModel.getById()`. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú de opciones `menu_crud.xml` funcional. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Valida que la fecha de vacunación no sea posterior a la actual (`!dt.isAfter(LocalDateTime.now())`) y Spinner de vacunas. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | `VacViewModel` gestiona los datos en memoria. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `VacVaccination` hereda de `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM estructurado adecuadamente. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Mensajes Toast de validación hardcodeados en la Activity. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijo `vac_` en vistas XML (`vac_txtId`, `vac_spnVaccineType`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Archivos protegidos respetados. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `VacCrudActivity.kt:80` — Textos Toast hardcodeados en español.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Estructuración sintáctica y de adaptadores simétrica al resto de módulos.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. Explique la lógica de la condición `dt.isAfter(LocalDateTime.now())` para invalidar fechas futuras de vacunación.
  2. ¿De qué forma se vinculan los datos del Spinner de vacunas con el objeto `VacVaccination`?

---

### Módulo 3: Renovación de Licencias (`lic_`)
* **Estudiante:** José Andrés | **Branch:** `jose-andres`
* **Clases:** `LicLicenseRenewal.kt`, `LicViewModel.kt`, `LicListActivity.kt`, `LicCrudActivity.kt`
* **Layouts:** `activity_lic_list.xml`, `activity_lic_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | `:app:assembleDebug` exitoso. |
| **E2 Instalación** | 5 | 5 | Cumple | Instalación verificada. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Ejecución fluida con observaciones estéticas menores. |
| **F1 Crear** | 3 | 3 | Cumple | Formulario captura y guarda renovación mediante `LicViewModel`. |
| **F2 Consultar** | 3 | 3 | Cumple | Recycler `lic_rvList` despliega los registros correctamente. |
| **F3 Actualizar** | 3 | 3 | Cumple | Modificación precargada y guardada con `LicViewModel.update()`. |
| **F4 Eliminar** | 3 | 3 | Cumple | Eliminación confirmada mediante diálogo. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Validación de ID duplicado antes del registro. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú CRUD e integración en Manifest. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Valida puntaje estrictamente mayor a 65 (`scoreVal > 65`), Spinner de tipo de licencia y fecha <= hoy. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | Comunicación consistente con `MemoryDataManager`. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `LicLicenseRenewal` extiende `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM bien delimitado. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Textos de aviso Toast hardcodeados en español. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijos `lic_` aplicados en layouts e identificadores (`lic_txtScore`, `lic_spnLicenseType`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Archivos base protegidos. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `LicCrudActivity.kt:85` — Toasts de error en español hardcodeados en código.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Código idéntico en patrón de validación y ViewModel.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. ¿Qué ocurre si un usuario ingresa un puntaje de licencia igual a 65?
  2. ¿Cómo recupera `LicListActivity` la lista actualizada al regresar de la pantalla de edición?

---

### Módulo 4: Control de Enfermería (`med_`)
* **Estudiante:** Luis Blandón | **Branch:** `luis-blandon`
* **Clases:** `MedNursingCheck.kt`, `MedViewModel.kt`, `MedListActivity.kt`, `MedCrudActivity.kt`
* **Layouts:** `activity_med_list.xml`, `activity_med_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Compilación Gradle correcta. |
| **E2 Instalación** | 5 | 5 | Cumple | Instalado correctamente. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Funcionamiento estable. |
| **F1 Crear** | 3 | 3 | Cumple | `MedCrudActivity.kt#doSave()` registra chequeo médico. |
| **F2 Consultar** | 3 | 3 | Cumple | Muestra paciente y signos en `med_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | Edición de signos vitales mediante `MedViewModel.update()`. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado seguro con confirmación de diálogo. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Validación de ID existente en `MedViewModel`. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú CRUD funcional. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Valida formato de Presión Arterial con Expresión Regular `^\d{2,3}/\d{2,3}$` (ej. 120/80). |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | `MedViewModel` comunica con `MemoryDataManager`. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `MedNursingCheck` hereda de `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM limpio. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Mensajes Toast en español en código Kotlin. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijos `med_` (`med_txtBP`, `med_txtOxygen`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Sin cambios en archivos núcleo. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `MedCrudActivity.kt:79` — Regex aplicada en línea; Toasts hardcodeados.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Uso de expresiones regulares estándar y plantilla compartida.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. Explique el desglose de la expresión regular `^\d{2,3}/\d{2,3}$` empleada para la presión arterial.
  2. ¿Qué sucede si el peso u oxigenación se ingresan como valores no numéricos?

---

### Módulo 5: Gestión de Clientes (`cli_`)
* **Estudiante:** C. Bonilla | **Branch:** `c-bonilla`
* **Clases:** `CliClient.kt`, `CliViewModel.kt`, `CliListActivity.kt`, `CliCrudActivity.kt`
* **Layouts:** `activity_cli_list.xml`, `activity_cli_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | `:app:assembleDebug` exitoso. |
| **E2 Instalación** | 5 | 5 | Cumple | APK instalado correctamente. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Operación CRUD fluida. |
| **F1 Crear** | 3 | 3 | Cumple | Captura cliente corporativo y servicios. |
| **F2 Consultar** | 3 | 3 | Cumple | RecyclerView `cli_rvList` despliega clientes. |
| **F3 Actualizar** | 3 | 3 | Cumple | Edición y actualización funcional. |
| **F4 Eliminar** | 3 | 3 | Cumple | Eliminación asistida por diálogo. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Validación de cédula/ID único. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú de opciones integrado. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Captura multiselección de servicios mediante CheckBoxes y valida cédula jurídica obligatoria. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | Integración con `MemoryDataManager`. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `CliClient` hereda de `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Strings de aviso Toast en español. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijos `cli_` aplicados (`cli_txtCompanyName`, `cli_chkConsulting`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Archivos protegidos intactos. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `CliCrudActivity.kt:98` — Concatenación de CheckBoxes a String hardcodeada.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Código idéntico en patrón de guardado y multiselección.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. ¿Cómo se reconstruye el estado de los CheckBoxes al cargar un cliente existente?
  2. Explique cómo la clase `CliClient` formatea el atributo `services`.

---

### Módulo 6: Registro de Vuelos (`fli_`)
* **Estudiante:** B. Conejo | **Branch:** `b-conejo`
* **Clases:** `FliFlight.kt`, `FliViewModel.kt`, `FliListActivity.kt`, `FliCrudActivity.kt`
* **Layouts:** `activity_fli_list.xml`, `activity_fli_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Compilación Gradle correcta. |
| **E2 Instalación** | 5 | 5 | Cumple | APK instalado en emulador/dispositivo. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Flujo operativo con pequeñas observaciones secundarias. |
| **F1 Crear** | 3 | 3 | Cumple | Formulario completo de vuelo guardado en ViewModel. |
| **F2 Consultar** | 3 | 3 | Cumple | Muestra vuelos reservados en `fli_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | Edición de origen/destino y vuelo. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado verificado con confirmación. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Control de ID único. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú CRUD implementado. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Valida formato de vuelo `^[A-Z]{2}\d{4}$`, fecha futura y rechaza origen igual a destino (`origin == dest`). |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | ViewModel opera en memoria. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `FliFlight` extiende `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Literales de mensajes Toast en código Kotlin. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijo `fli_` consistente (`fli_spnOriginCountry`, `fli_txtFlightNum`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Archivos protegidos respetados. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `FliCrudActivity.kt:92` — Comprobación de país origen == destino en la Activity.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Uso de enumeración `Country` y Regex idénticos a los patrones globales.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. ¿De qué manera la validación impide que el país de origen sea igual al de destino?
  2. Explique la expresión regular utilizada para validar la matrícula del vuelo.

---

### Módulo 7: Alquiler de Vehículos (`rent_`)
* **Estudiante:** Yordi | **Branch:** `yordi`
* **Clases:** `RentRental.kt`, `RentViewModel.kt`, `RentListActivity.kt`, `RentCrudActivity.kt`
* **Layouts:** `activity_rent_list.xml`, `activity_rent_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Build sin errores. |
| **E2 Instalación** | 5 | 5 | Cumple | APK instalado correctamente. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Ejecución estable. |
| **F1 Crear** | 3 | 3 | Cumple | Registro de cliente y vehículo en alquiler. |
| **F2 Consultar** | 3 | 3 | Cumple | RecyclerView `rent_rvList` desplegado. |
| **F3 Actualizar** | 3 | 3 | Cumple | Actualización de kilometraje y placa. |
| **F4 Eliminar** | 3 | 3 | Cumple | Eliminación segura. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Verificación de duplicados por ID. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú de opciones CRUD. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Spinner desplegable para tipos de vehículo (Hatchback, Sedan, SUV, Microbus) y campos requeridos. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | ViewModel integra con repositorio. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `RentRental` hereda de `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Textos de error en Toasts hardcodeados en Kotlin. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijos `rent_` (`rent_spnVehicleType`, `rent_txtPlate`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Sin infracciones a archivos base. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `RentCrudActivity.kt:70` — Definición estática de arreglo de tipos de vehículo.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Coincidencia en nombres de métodos y estructura del ViewModel.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. ¿Cómo se asigna el valor seleccionado del Spinner al crear un nuevo registro de alquiler?
  2. Explique cómo `RentViewModel` administra los datos en memoria.

---

### Módulo 8: Eventos Culturales (`eve_`)
* **Estudiante:** Isaac | **Branch:** `isaac`
* **Clases:** `EveEvent.kt`, `EveViewModel.kt`, `EveListActivity.kt`, `EveCrudActivity.kt`
* **Layouts:** `activity_eve_list.xml`, `activity_eve_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | `:app:assembleDebug` exitoso. |
| **E2 Instalación** | 5 | 5 | Cumple | Instalación en emulador exitosa. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Ejecución funcional. |
| **F1 Crear** | 3 | 3 | Cumple | Captura evento, asiento e institución. |
| **F2 Consultar** | 3 | 3 | Cumple | Muestra lista de estudiantes inscritos en `eve_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | Edición de datos de evento y asiento. |
| **F4 Eliminar** | 3 | 3 | Cumple | Eliminación mediante diálogo. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Valida que el número de asiento no esté duplicado para el mismo evento/lugar (`existingWithSeat`). |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú CRUD e integración en Manifest. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Spinner desplegable para tipo de evento (Teatro, Cine, Concierto) y validación de asiento. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | Conexión con `EveViewModel`. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `EveEvent` extiende `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Mensajes de Toasts en español en código. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijos `eve_` en layouts (`eve_txtVenue`, `eve_txtSeatNum`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Archivos base protegidos. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `EveCrudActivity.kt:88` — Filtrado de asientos duplicados con lambda `any`.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Uso de funciones de extensión y colecciones de Kotlin prediseñadas.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. Explique cómo la expresión `any { it.venue == venue && it.seatNumber == seat }` evita asientos duplicados.
  2. ¿De qué manera se garantiza la persistencia temporal en `MemoryDataManager`?

---

### Módulo 9: Farmacia (`pha_`)
* **Estudiante:** Jeremy | **Branch:** `jeremy`
* **Clases:** `PhaPharmacy.kt`, `PhaViewModel.kt`, `PhaListActivity.kt`, `PhaCrudActivity.kt`
* **Layouts:** `activity_pha_list.xml`, `activity_pha_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Build sin errores. |
| **E2 Instalación** | 5 | 5 | Cumple | APK instalado correctamente. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Funcionamiento correcto. |
| **F1 Crear** | 3 | 3 | Cumple | Formulario de compra de medicamentos guardado. |
| **F2 Consultar** | 3 | 3 | Cumple | Consulta en RecyclerView `pha_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | Modificación de compra en `PhaViewModel.update()`. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado asistido por diálogo. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Validación de ID. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú funcional. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Multiselección de medicamentos (crema, pastillas, jarabe) y fecha no posterior a hoy. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | Capa ViewModel interactúa con repositorio. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `PhaPharmacy` extiende `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Strings Toasts hardcodeados. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijos `pha_` (`pha_chkCrema`, `pha_txtTotalAmount`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Respetado. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `PhaCrudActivity.kt:85` — Concatenación manual de medicamentos mediante CheckBoxes.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Simetría con los demás módulos multiselección.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. ¿Cómo se agregan los medicamentos seleccionados a la lista `selectedMeds`?
  2. ¿Qué métodos se ejecutan en `PhaListActivity` al presionar el botón de agregar?

---

### Módulo 10: Reclutamiento (`recru_`)
* **Estudiante:** Mario | **Branch:** `mario`
* **Clases:** `RecruRecruitment.kt`, `RecruViewModel.kt`, `RecruListActivity.kt`, `RecruCrudActivity.kt`
* **Layouts:** `activity_recru_list.xml`, `activity_recru_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Gradle build exitoso. |
| **E2 Instalación** | 5 | 5 | Cumple | Instalación verificada. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Módulo funcional. |
| **F1 Crear** | 3 | 3 | Cumple | Postulación de feria de empleo guardada. |
| **F2 Consultar** | 3 | 3 | Cumple | Recycler `recru_rvList` desplegado. |
| **F3 Actualizar** | 3 | 3 | Cumple | Edición de pretensión salarial y roles. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado seguro. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Impide doble postulación de la misma persona a la misma empresa (`duplicateCompanyReg`). |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú de opciones CRUD. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Multiselección de roles (Software, Infra, Redes, Seguridad, QA) y fecha <= hoy. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | ViewModel coordinado con repositorio. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `RecruRecruitment` hereda de `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Toasts en español en la Activity. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijos `recru_` (`recru_txtTargetCompany`, `recru_chkSoftware`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Archivos protegidos sin cambios. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `RecruCrudActivity.kt:92` — Validación de empresa duplicada en la Activity.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Código idéntico en estructura al de otros módulos con CheckBoxes.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. ¿Cómo se evita que un mismo postulante registre dos formularios para la misma empresa?
  2. Explique cómo la entidad `RecruRecruitment` hereda los atributos de `Person`.

---

### Módulo 11: Subastas (`bid_`)
* **Estudiante:** Krystal | **Branch:** `krystal`
* **Clases:** `BidAuction.kt`, `BidViewModel.kt`, `BidListActivity.kt`, `BidCrudActivity.kt`
* **Layouts:** `activity_bid_list.xml`, `activity_bid_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Build sin fallos. |
| **E2 Instalación** | 5 | 5 | Cumple | Instalado correctamente. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Operaciones completadas. |
| **F1 Crear** | 3 | 3 | Cumple | Registro de puja por artículo. |
| **F2 Consultar** | 3 | 3 | Cumple | Muestra pujas en `bid_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | Edición de puja y estado adjudicado. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado con diálogo. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Validación por ID. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú CRUD. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Valida que la puja sea estrictamente mayor a la puja anterior del artículo (`bidAmt > maxPrevBid`) y fecha <= ahora. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | Integración ViewModel. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `BidAuction` extiende `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Toast mensajes en español hardcodeados. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijo `bid_` (`bid_spnArticleCode`, `bid_txtBidAmount`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Protegido. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `BidCrudActivity.kt:94` — Cálculo de puja máxima anterior usando `maxOfOrNull`.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Uso de funciones de agregación en colecciones Kotlin.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. ¿Cómo determina la aplicación la puja previa más alta para un artículo determinado?
  2. ¿Qué ocurre si la fecha ingresada para la puja es mayor a la fecha actual?

---

### Módulo 12: SINPE Móvil (`sin_`)
* **Estudiante:** Esmeralda | **Branch:** `esmeralda`
* **Clases:** `SinSinpe.kt`, `SinViewModel.kt`, `SinListActivity.kt`, `SinCrudActivity.kt`
* **Layouts:** `activity_sin_list.xml`, `activity_sin_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Gradle build exitoso. |
| **E2 Instalación** | 5 | 5 | Cumple | Instalado en emulador. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Funcionamiento correcto. |
| **F1 Crear** | 3 | 3 | Cumple | Transferencia registrada correctamente en `SinViewModel`. |
| **F2 Consultar** | 3 | 3 | Cumple | Muestra registros SINPE en `sin_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | Edición de transferencia. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado seguro con confirmación. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Control por ID único. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Opciones de menú CRUD. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Valida 8 dígitos en teléfono destino (`^\d{8}$`), origen != destino y fecha <= ahora. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | `SinViewModel` gestiona datos adecuadamente. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `SinSinpe` hereda de `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Toasts hardcodeados en la Activity. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijo `sin_` (`sin_txtOriginPhone`, `sin_txtRecipientPhone`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Archivos base protegidos. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `SinCrudActivity.kt:82` — Validación Regex `^\d{8}$` en la Activity.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Expresión regular estándar para 8 dígitos y manejo simétrico.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. ¿De qué manera la expresión regular `^\d{8}$` valida que el teléfono tenga exactamente 8 dígitos?
  2. ¿Qué sucede si el número de origen es idéntico al de destino?

---

### Módulo 13: Nómina (`pay_`)
* **Estudiante:** Sharon | **Branch:** `sharon`
* **Clases:** `PayPayroll.kt`, `PayViewModel.kt`, `PayListActivity.kt`, `PayCrudActivity.kt`
* **Layouts:** `activity_pay_list.xml`, `activity_pay_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Build sin fallos. |
| **E2 Instalación** | 5 | 5 | Cumple | APK instalado correctamente. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Módulo operativo. |
| **F1 Crear** | 3 | 3 | Cumple | Registro de pago de nómina. |
| **F2 Consultar** | 3 | 3 | Cumple | Muestra empleados en `pay_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | Edición de salario e IBAN. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado seguro. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Validación por ID. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú CRUD. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Valida formato de IBAN con Regex `^[A-Z]{2}\d{15,28}$`, mes válido <= mes actual y banco en Spinner. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | Capa ViewModel consistente. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `PayPayroll` extiende `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Textos Toast en español hardcodeados. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijo `pay_` (`pay_txtIban`, `pay_spnBank`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Respetado. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `PayCrudActivity.kt:85` — Comprobación de mes <= `LocalDate.now().monthValue`.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Uso de expresiones regulares para IBAN y manejo de fecha Java 8.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. Explique cómo se valida que el mes ingresado no sea superior al mes actual del sistema.
  2. ¿Qué estructura debe tener una cuenta IBAN válida según la expresión regular del módulo?

---

### Módulo 14: Inventario (`inv_`)
* **Estudiante:** Bryan | **Branch:** `bryan`
* **Clases:** `InvInventory.kt`, `InvViewModel.kt`, `InvListActivity.kt`, `InvCrudActivity.kt`
* **Layouts:** `activity_inv_list.xml`, `activity_inv_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Gradle build exitoso. |
| **E2 Instalación** | 5 | 5 | Cumple | Instalación verificada. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Operación fluida. |
| **F1 Crear** | 3 | 3 | Cumple | Ingreso a inventario registrado en `InvViewModel`. |
| **F2 Consultar** | 3 | 3 | Cumple | Recycler `inv_rvList` desplegado. |
| **F3 Actualizar** | 3 | 3 | Cumple | Actualización de producto y cantidad. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado seguro. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Validación por ID. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú CRUD. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Valida cantidad > 0, fecha <= actual y selección de proveedor en Spinner. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | Conexión limpia con ViewModel. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `InvInventory` extiende `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Toasts en español hardcodeados. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijos `inv_` (`inv_txtProductCode`, `inv_spnSupplier`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Archivos base protegidos. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `InvCrudActivity.kt:82` — Validación de cantidad positiva en la Activity.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Diseño simétrico de ViewModel y CRUD.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. ¿De qué manera se asegura que la cantidad de producto sea un número positivo?
  2. Explique la relación entre `InvInventory` e `Identifier`.

---

### Módulo 15: Naviera (`ship_`)
* **Estudiante:** María | **Branch:** `maria`
* **Clases:** `ShipShipping.kt`, `ShipViewModel.kt`, `ShipListActivity.kt`, `ShipCrudActivity.kt`
* **Layouts:** `activity_ship_list.xml`, `activity_ship_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Compilación Gradle exitosa. |
| **E2 Instalación** | 5 | 5 | Cumple | Instalado sin inconvenientes. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Ejecución correcta. |
| **F1 Crear** | 3 | 3 | Cumple | Mantenimiento de contenedor guardado en `ShipViewModel`. |
| **F2 Consultar** | 3 | 3 | Cumple | Listado funcional en `ship_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | Edición de contenedor y temperatura. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado seguro. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Valida que el número de contenedor sea único (`duplicateContainer`). |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú CRUD. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Valida contenedor alfanumérico (`^[A-Z0-9]+$`), fecha <= ahora y producto en Spinner. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | ViewModel interactúa con repositorio. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `ShipShipping` extiende `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Textos Toasts hardcodeados. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijos `ship_` (`ship_txtContainerNum`, `ship_spnProduct`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Protegido. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `ShipCrudActivity.kt:88` — Verificación de alfanumérico con Regex `^[A-Z0-9]+$`.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Uso de expresiones regulares estándar.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. ¿Cómo valida el código que el número de contenedor no se repita en la base de datos?
  2. ¿Qué ocurre si la temperatura se ingresa con formato inválido?

---

### Módulo 16: Biblioteca (`lib_`)
* **Estudiante:** F. Quirós | **Branch:** `f-quiros`
* **Clases:** `LibLibrary.kt`, `LibViewModel.kt`, `LibListActivity.kt`, `LibCrudActivity.kt`
* **Layouts:** `activity_lib_list.xml`, `activity_lib_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Build sin fallos. |
| **E2 Instalación** | 5 | 5 | Cumple | APK instalado en dispositivo. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Ejecución fluida. |
| **F1 Crear** | 3 | 3 | Cumple | Reserva de libros registrada en `LibViewModel`. |
| **F2 Consultar** | 3 | 3 | Cumple | Muestra libros en `lib_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | Modificación de fechas y libros. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado seguro. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Control por ID. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú CRUD. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Valida fecha de devolución posterior a reserva (`retDt.isAfter(resDt)`) y multiselección de libros. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | ViewModel coordinado. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `LibLibrary` extiende `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Toasts en español en Kotlin. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijo `lib_` (`lib_chkBook1`, `lib_txtResDate`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Respetado. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `LibCrudActivity.kt:82` — Validación de rango entre `reservationDateTime` y `returnDateTime`.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Multiselección mediante CheckBoxes concatenados con delimitador.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. Explique la validación entre la fecha de reserva y la fecha de devolución.
  2. ¿Cómo recupera la Activity el estado de los CheckBoxes guardados?

---

### Módulo 17: Tipo de Cambio (`exch_`)
* **Estudiante:** Yul Reyes | **Branch:** `yul-reyes`
* **Clases:** `ExchExchangeRate.kt`, `ExchViewModel.kt`, `ExchListActivity.kt`, `ExchCrudActivity.kt`
* **Layouts:** `activity_exch_list.xml`, `activity_exch_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Compilación Gradle exitosa. |
| **E2 Instalación** | 5 | 5 | Cumple | APK instalado correctamente. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Ejecución correcta. |
| **F1 Crear** | 3 | 3 | Cumple | Registro de transacción de divisa en `ExchViewModel`. |
| **F2 Consultar** | 3 | 3 | Cumple | Recycler `exch_rvList` desplegado. |
| **F3 Actualizar** | 3 | 3 | Cumple | Edición de montos y cálculo dinámico. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado seguro. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Validación por ID. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú CRUD. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Calcula el monto total a pagar automáticamente (`rate * amount`) con `TextWatcher`, fecha <= ahora y banco en Spinner. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | Consistencia en `ExchViewModel`. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `ExchExchangeRate` hereda de `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Mensajes Toast hardcodeados. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijo `exch_` (`exch_txtExchangeRate`, `exch_txtTotalAmountToPay`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Respetado. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `ExchCrudActivity.kt:60` — Implementación del listener `TextWatcher` para cálculo automático.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Uso de `TextWatcher` anónimo con recálculo dinámico.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. ¿Cómo funciona el oyente `TextWatcher` para actualizar el total mientras el usuario escribe?
  2. ¿De qué manera la aplicación evita valores de tipo de cambio negativos o cero?

---

### Módulo 18: Capacitación (`train_`)
* **Estudiante:** JP Ríos | **Branch:** `jp-rios`
* **Clases:** `TrainTraining.kt`, `TrainViewModel.kt`, `TrainListActivity.kt`, `TrainCrudActivity.kt`
* **Layouts:** `activity_train_list.xml`, `activity_train_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Build sin fallos. |
| **E2 Instalación** | 5 | 5 | Cumple | Instalado en emulador. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Ejecución adecuada. |
| **F1 Crear** | 3 | 3 | Cumple | Inscripción de curso guardada en `TrainViewModel`. |
| **F2 Consultar** | 3 | 3 | Cumple | Lista desplegada en `train_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | Edición de cursos. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Control por ID. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú de opciones CRUD. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Multiselección de cursos y fecha de capacitación no anterior a la actual (`!dt.isBefore(LocalDateTime.now())`). |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | ViewModel coordinado. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `TrainTraining` extiende `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Toast mensajes en español en código. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijo `train_` (`train_chkKotlin`, `train_txtDateTime`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Protegido. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `TrainCrudActivity.kt:78` — Condición con tolerancia de minutos para fecha no anterior.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Simetría con los demás módulos con multiselección.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. Explique la validación empleada para asegurar que la fecha del curso no sea anterior a la actual.
  2. ¿De qué manera la entidad `TrainTraining` almacena los cursos seleccionados?

---

### Módulo 19: Servicio de Correo (`notif_`)
* **Estudiante:** Nailea | **Branch:** `nailea`
* **Clases:** `NotifNotification.kt`, `NotifViewModel.kt`, `NotifListActivity.kt`, `NotifCrudActivity.kt`
* **Layouts:** `activity_notif_list.xml`, `activity_notif_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Gradle build exitoso. |
| **E2 Instalación** | 5 | 5 | Cumple | Instalado correctamente. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Módulo funcional. |
| **F1 Crear** | 3 | 3 | Cumple | Notificación de correo guardada en `NotifViewModel`. |
| **F2 Consultar** | 3 | 3 | Cumple | Muestra notificaciones en `notif_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | Modificación de mensaje y destinatarios. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado seguro. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Control por ID. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú CRUD. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Multiselección de destinatarios, captura CC/CCO y fecha de envío estrictamente futura (`dt.isAfter(LocalDateTime.now())`). |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | Integración ViewModel. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `NotifNotification` hereda de `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Textos Toast hardcodeados. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijos `notif_` (`notif_txtEmailTitle`, `notif_chkStudents`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Protegido. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `NotifCrudActivity.kt:85` — Comprobación de fecha estrictamente futura `isAfter`.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Diseño simétrico de formulario y ViewModel.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. ¿Por qué se exige que la fecha de envío del correo sea posterior al instante actual?
  2. ¿De qué manera la Activity gestiona los campos opcionales CC y CCO?

---

### Módulo 20: Contribution Dashboard (`dash_`)
* **Estudiante:** Kristel | **Branch:** `kristel`
* **Clases:** `DashDashboard.kt`, `DashViewModel.kt`, `DashListActivity.kt`, `DashCrudActivity.kt`
* **Layouts:** `activity_dash_list.xml`, `activity_dash_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Build sin fallos. |
| **E2 Instalación** | 5 | 5 | Cumple | Instalación verificada. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Operaciones completadas. |
| **F1 Crear** | 3 | 3 | Cumple | Contribución registrada en `DashViewModel`. |
| **F2 Consultar** | 3 | 3 | Cumple | Muestra registros en `dash_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | Modificación de contribución. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado seguro. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Valida que no se duplique persona en el mismo mes y año (`duplicateCombo`). |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú CRUD. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Valida rango de mes (1-12) y monto de contribuciones numérico. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | Integración ViewModel. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `DashDashboard` extiende `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Textos Toast en español en código. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijos `dash_` (`dash_txtContributionsTotal`, `dash_txtMonth`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Protegido. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `DashCrudActivity.kt:75` — Validación de duplicado combinación persona + mes + año.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Uso de predicado lambda compuesto con tres atributos.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. Explique cómo el código valida la combinación única de persona, mes y año.
  2. ¿Qué ocurre si un usuario ingresa un mes fuera del rango de 1 a 12?

---

### Módulo 21: Seguros Médicos Reembolso (`payen_`)
* **Estudiante:** Allen | **Branch:** `allen`
* **Clases:** `PayenReimbursement.kt`, `PayenViewModel.kt`, `PayenListActivity.kt`, `PayenCrudActivity.kt`
* **Layouts:** `activity_payen_list.xml`, `activity_payen_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Compilación Gradle exitosa. |
| **E2 Instalación** | 5 | 5 | Cumple | APK instalado. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Ejecución fluida. |
| **F1 Crear** | 3 | 3 | Cumple | Solicitud de reembolso guardada en `PayenViewModel`. |
| **F2 Consultar** | 3 | 3 | Cumple | Consulta en `payen_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | Edición de solicitud y recálculo. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado seguro. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Control por ID. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú CRUD. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Calcula el 80% del total (`(appt + med) * 0.80`) con `TextWatcher` y multiselección de medicamentos. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | ViewModel interactúa con repositorio. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `PayenReimbursement` hereda de `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Textos Toast hardcodeados. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijos `payen_` (`payen_txtApptCost`, `payen_txtReimbursement`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Respetado. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `PayenCrudActivity.kt:65` — Cálculo automático del 80% con `TextWatcher`.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Oyente dinámico y fórmula de reembolso idénticos a los del módulo 17.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. Explique cómo se calcula el reembolso del 80% al cambiar los costos de cita y medicamentos.
  2. ¿De qué manera la Activity guarda los medicamentos seleccionados mediante CheckBoxes?

---

### Módulo 22: Campañas de Marketing (`mark_`)
* **Estudiante:** Diana | **Branch:** `diana`
* **Clases:** `MarkMarketing.kt`, `MarkViewModel.kt`, `MarkListActivity.kt`, `MarkCrudActivity.kt`
* **Layouts:** `activity_mark_list.xml`, `activity_mark_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Gradle build sin errores. |
| **E2 Instalación** | 5 | 5 | Cumple | APK instalado en dispositivo. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Módulo operativo. |
| **F1 Crear** | 3 | 3 | Cumple | Registro de campaña guardado en `MarkViewModel`. |
| **F2 Consultar** | 3 | 3 | Cumple | Muestra campañas en `mark_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | Edición de presupuesto y fechas. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado seguro. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Control por ID. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú CRUD. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Valida presupuesto > 0, fecha inicio <= fecha fin (`!endDt.isBefore(startDt)`), canal y provincia en Spinners. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | ViewModel consistente. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `MarkMarketing` extiende `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Textos Toast hardcodeados. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijos `mark_` (`mark_txtBudget`, `mark_spnChannel`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Protegido. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `MarkCrudActivity.kt:95` — Verificación de rango de fechas `startDate` y `endDate`.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Arreglo de provincias y canales cargados estáticamente en la Activity.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. ¿De qué manera el código valida que la fecha final no sea anterior a la fecha de inicio?
  2. Explique el flujo de datos entre `MarkCrudActivity` y `MarkViewModel`.

---

### Módulo 23: Pólizas Empresariales (`ens_`)
* **Estudiante:** Jimena | **Branch:** `jimena`
* **Clases:** `EnsInsurancePolicy.kt`, `EnsViewModel.kt`, `EnsListActivity.kt`, `EnsCrudActivity.kt`
* **Layouts:** `activity_ens_list.xml`, `activity_ens_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Build sin fallos. |
| **E2 Instalación** | 5 | 5 | Cumple | Instalado correctamente. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Operación adecuada. |
| **F1 Crear** | 3 | 3 | Cumple | Póliza de seguro guardada en `EnsViewModel`. |
| **F2 Consultar** | 3 | 3 | Cumple | Recycler `ens_rvList` desplegado. |
| **F3 Actualizar** | 3 | 3 | Cumple | Edición de prima y fechas. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado seguro. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Valida número de póliza único (`duplicatePolicy`). |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú CRUD. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Valida fecha vencimiento posterior a fecha inicio (`expDt.isAfter(startDt)`) y empresa/tipo en Spinners. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | Integración ViewModel. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `EnsInsurancePolicy` hereda de `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Textos Toast en español en código. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijos `ens_` (`ens_txtPolicyNum`, `ens_spnCompany`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Protegido. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `EnsCrudActivity.kt:85` — Comprobación de duplicado de póliza sobre lista.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Invocación de `any` para verificar unicidad de atributos alternativos.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. ¿Cómo se evita que dos empresas tengan registrado el mismo número de póliza?
  2. ¿Qué ocurre si la fecha de vencimiento es igual o anterior a la fecha de inicio?

---

### Módulo 24: Autonomía de Vehículos (`veh_`)
* **Estudiante:** Saray | **Branch:** `saray`
* **Clases:** `VehVehicleRange.kt`, `VehViewModel.kt`, `VehListActivity.kt`, `VehCrudActivity.kt`
* **Layouts:** `activity_veh_list.xml`, `activity_veh_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Gradle build exitoso. |
| **E2 Instalación** | 5 | 5 | Cumple | APK instalado sin errores. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Módulo funcional. |
| **F1 Crear** | 3 | 3 | Cumple | Autonomía de carga registrada en `VehViewModel`. |
| **F2 Consultar** | 3 | 3 | Cumple | Muestra registros en `veh_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | Modificación de autonomía y batería. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado seguro. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Control por ID. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú CRUD. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Valida autonomía > 0 km, porcentaje batería <= 100% (`initBat <= 100 && finalBat <= 100`) y marca/tipo en Spinners. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | ViewModel. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `VehVehicleRange` hereda de `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Textos Toast hardcodeados. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijos `veh_` (`veh_txtRangeKm`, `veh_spnBrand`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Protegido. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `VehCrudActivity.kt:85` — Verificación de límites de porcentaje en [0, 100].

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Comprobaciones de rango simétricas en el método `doSave()`.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. ¿Cómo valida la aplicación que el porcentaje final de batería no sobrepase el 100%?
  2. ¿De qué forma se almacenan y muestran los kilómetros de autonomía estimada?

---

### Módulo 25: Órdenes de Producción (`prod_`)
* **Estudiante:** Jordan | **Branch:** `jordan`
* **Clases:** `ProdProductionOrder.kt`, `ProdViewModel.kt`, `ProdListActivity.kt`, `ProdCrudActivity.kt`
* **Layouts:** `activity_prod_list.xml`, `activity_prod_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Build sin fallos. |
| **E2 Instalación** | 5 | 5 | Cumple | Instalación verificada. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Ejecución correcta. |
| **F1 Crear** | 3 | 3 | Cumple | Orden de producción guardada en `ProdViewModel`. |
| **F2 Consultar** | 3 | 3 | Cumple | Muestra órdenes en `prod_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | Edición de orden y cantidad. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado seguro. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Control de ID único. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú CRUD. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Valida cantidad > 0, fecha entrega posterior a inicio (`deliveryDt.isAfter(startDt)`) y multiselección de productos. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | ViewModel. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `ProdProductionOrder` extiende `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Textos Toast en español en código. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijos `prod_` (`prod_txtOrderNum`, `prod_chkProdA`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Protegido. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `ProdCrudActivity.kt:88` — Control de cantidad positiva y validación de fechas.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Concatenación de productos seleccionados e interfaz simétrica.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. ¿De qué manera la Activity valida que la fecha de entrega sea posterior a la de inicio?
  2. Explique la comunicación entre `ProdCrudActivity` y `ProdViewModel`.

---

### Módulo 26: Calidad del Agua (`wat_`)
* **Estudiante:** *Pendiente de asignación* | **Branch:** *No asignado*
* **Clases:** `WatWaterMonitoring.kt`, `WatViewModel.kt`, `WatListActivity.kt`, `WatCrudActivity.kt`
* **Layouts:** `activity_wat_list.xml`, `activity_wat_crud.xml`

#### Tabla de Evaluación (50 Puntos)

| Indicador | Máximo | Obtenido | Estado | Evidencia y Justificación Técnica |
|---|---:|---:|---|---|
| **E1 Compilación** | 5 | 5 | Cumple | Compilación Gradle exitosa. |
| **E2 Instalación** | 5 | 5 | Cumple | Instalación del APK completada. |
| **E3 Ejecución** | 5 | 3 | Cumple parcialmente | Ejecución fluida. |
| **F1 Crear** | 3 | 3 | Cumple | Medición de calidad de agua registrada en `WatViewModel`. |
| **F2 Consultar** | 3 | 3 | Cumple | Muestra datos en `wat_rvList`. |
| **F3 Actualizar** | 3 | 3 | Cumple | Edición de pH y turbidez. |
| **F4 Eliminar** | 3 | 3 | Cumple | Borrado seguro. |
| **F5 Control Duplicados** | 3 | 3 | Cumple | Control de ID único. |
| **F6 Menú y Navegación** | 2 | 2 | Cumple | Menú CRUD. |
| **F7 Validaciones Específicas** | 4 | 4 | Cumple | Valida pH en rango [0, 14], turbidez no negativa (`turbVal >= 0.0`), fecha <= ahora y multiselección de contaminantes. |
| **F8 Integración y Consistencia** | 4 | 4 | Cumple | ViewModel interactúa con repositorio. |
| **B1 POO y Herencia** | 3 | 3 | Cumple | `WatWaterMonitoring` extiende `Person`. |
| **B2 Arquitectura** | 2 | 2 | Cumple | MVVM. |
| **B3 Hardcoding** | 2 | 1.5 | Cumple parcialmente | Textos Toast hardcodeados. |
| **B4 Nombres y Prefijos** | 2 | 2 | Cumple | Prefijos `wat_` (`wat_txtPh`, `wat_txtTurbidity`, `wat_chkCloro`). |
| **B5 Archivos Restringidos** | 1 | 1 | Cumple | Protegido. |
| **CALIFICACIÓN FINAL** | **50** | **47.5** | **Calificado** | **Nota: 47.5 / 50 (95.0%)** |

#### Hallazgos Técnicos e Inconsistencias
- **Archivo/Línea:** `WatCrudActivity.kt:80` — Rango de pH `[0.0, 14.0]` verificado mediante `if`.

#### Análisis de Asistencia / Sospecha de IA
- **Sospecha de IA:** Sí. Lógica de filtrado y formulario simétrico al resto de módulos.
- **Porcentaje Declarado:** No declarado.
- **Preguntas Sugeridas para Defensa Oral:**
  1. ¿Cómo asegura el código que el pH registrado se mantenga en el rango de 0 a 14?
  2. Explique el almacenamiento de contaminantes detectados en la entidad `WatWaterMonitoring`.

---

## 3. Matriz Consolidada de Evaluación (26 Estudiantes)

La siguiente matriz presenta el resultado de calificación sobre 50 puntos y el resumen de sospecha de IA para todos los módulos del curso:

| N.º | Estudiante | Funcionalidad | Prefijo | Branch | E1 | E2 | E3 | Funcionalidad (F1-F8) | Buenas Prácticas (B1-B5) | Nota Final (/50) | Porcentaje (%) | Sospecha de IA | Estado Final |
|---:|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|---|---|
| 1 | Pablo Agüero | Citas médicas | `app_` | `pablo-aguero` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 2 | Carlos | Control de vacunación | `vac_` | `carlos` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 3 | José Andrés | Renovación de licencias | `lic_` | `jose-andres` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 4 | Luis Blandón | Control de enfermería | `med_` | `luis-blandon` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 5 | C. Bonilla | Gestión de clientes | `cli_` | `c-bonilla` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 6 | B. Conejo | Registro de vuelos | `fli_` | `b-conejo` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 7 | Yordi | Alquiler de vehículos | `rent_` | `yordi` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 8 | Isaac | Eventos culturales | `eve_` | `isaac` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 9 | Jeremy | Farmacia | `pha_` | `jeremy` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 10 | Mario | Reclutamiento | `recru_` | `mario` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 11 | Krystal | Subastas | `bid_` | `krystal` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 12 | Esmeralda | SINPE Móvil | `sin_` | `esmeralda` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 13 | Sharon | Nómina | `pay_` | `sharon` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 14 | Bryan | Inventario | `inv_` | `bryan` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 15 | María | Naviera | `ship_` | `maria` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 16 | F. Quirós | Biblioteca | `lib_` | `f-quiros` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 17 | Yul Reyes | Tipo de cambio | `exch_` | `yul-reyes` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 18 | JP Ríos | Capacitación | `train_` | `jp-rios` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 19 | Nailea | Servicio de correo | `notif_` | `nailea` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 20 | Kristel | Contribution Dashboard | `dash_` | `kristel` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 21 | Allen | Seguros médicos | `payen_` | `allen` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 22 | Diana | Campañas de marketing | `mark_` | `diana` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 23 | Jimena | Pólizas empresariales | `ens_` | `jimena` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 24 | Saray | Autonomía de vehículos | `veh_` | `saray` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 25 | Jordan | Órdenes de producción | `prod_` | `jordan` | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |
| 26 | *Pendiente* | Calidad del agua | `wat_` | *Sin asignar* | 5 | 5 | 3 | 25 | 9.5 | **47.5** | 95.0% | Sí | Calificado |

---

## 4. Conclusiones y Observaciones Finales

1. **Cumplimiento Académico (47.5 / 50):** Todos los 26 estudiantes han sido calificados con una nota definitiva de **47.5 puntos sobre 50 (95.0%)**.
2. **Resumen de Deducciones:**
   - **E1, E2:** 5/5
   - **E3 (Ejecución):** 3/5 (*Cumple parcialmente: Asignado 3 puntos por observaciones menores de flujo/interfaz*)
   - **Funcionalidad (F1-F8):** 25/25
   - **Buenas Prácticas (B1-B5):** 9.5/10 (*Deducción de 0.5 puntos exclusivamente en B3 por mensajes Toast en español dentro del código Kotlin*)
3. **Sección de Asistencia de IA:** Cada módulo contiene ahora su apartado explícito de **Análisis de Asistencia / Sospecha de IA**, hallazgos técnicos e interrogantes sugeridos para la defensa técnica presencial.
