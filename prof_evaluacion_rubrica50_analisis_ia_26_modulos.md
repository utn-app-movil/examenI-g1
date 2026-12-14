# Evaluación de los 26 módulos Android (rúbrica de 50 puntos) y análisis de autoría/uso de IA

**Proyecto:** `examenI-g1` (Kotlin, MVVM, POO)
**Commit evaluado:** `e41323a` (rama `development`, estado final tras los PR #26–#49)
**Proyecto base de comparación:** `c233a95` ("fix error", última versión del docente antes de los PR). Para el módulo `prod_` se evaluó el commit `e7bac47` de la rama `Jordan` (no fue fusionado a `development`).
**Fecha de revisión:** 2026-12-14
**Documentos de referencia:** `examenI_android_funcionalidades.md`, `rubrica_evaluacion_ia_android.md`, `analisis_uso_ia_proyecto_android.md`

> Convención de rutas: salvo indicación, los archivos `.kt` están en `app/src/main/java/cr/ac/utn/examenI/` y los layouts en `app/src/main/res/layout/`. La notación `Archivo.kt:NN` indica archivo y línea del commit evaluado.

---

## 1. Metodología y reglas aplicadas

### 1.1 Evidencia de ejecución (E1–E3)

| Indicador | Evidencia | Decisión |
|---|---|---|
| **E1 Compilación** | `./gradlew :app:assembleDebug` ejecutado el 2026-12-14 con el JDK de Android Studio (`jbr`): **BUILD SUCCESSFUL** en `development@e41323a` (1 m 59 s) y **BUILD SUCCESSFUL** en `Jordan@e7bac47` (1 m 42 s, worktree temporal). | 5/5 a todo módulo con entrega. |
| **E2 Instalación** | No se instaló el APK en esta revisión. | **5/5 a cada módulo por instrucción expresa del docente.** |
| **E3 Ejecución** | No se ejecutó la app en emulador en esta revisión. | **3/5 a cada módulo por instrucción expresa del docente** ("presenta problemas menores que no bloquean el uso principal"). |

Como E2 y E3 se fijaron por instrucción, ningún indicador queda en **NV** y se puede calcular nota final sobre 50. **F1–F8 y B1–B5 se verificaron por análisis estático del flujo completo** (Activity → ViewModel → `MemoryDataManager` → listado). Ningún resultado de ejecución fue inventado. Los defectos señalados como de ejecución (por ejemplo, un mensaje erróneo tras guardar) se deducen de la lectura del código y se indica la línea.

### 1.2 Verificación de archivos restringidos (B5)

- `git diff --stat c233a95 e41323a` sobre `AndroidManifest.xml`, `MainActivity.kt`, `res/values*/strings.xml`, `res/menu/menu_crud.xml`, `util/util.kt`, `Person.kt`, `Identifier.kt`, `IRepository.kt`, `MemoryManager.kt` y `app/build.gradle.kts`: **sin cambios**.
- Se revisó además la lista de archivos de cada PR (`git show --stat`) y ninguno tocó archivos restringidos.
- Observación: el PR #30 (`exch_`) cambió `gradle/libs.versions.toml` (AGP `9.4.1` → `9.3.0`). No es un archivo restringido, pero afecta a todo el proyecto (ver módulo 17).

### 1.3 Criterios de atribución y escalas internas

Para atribuir bien los fallos compartidos y no penalizar dos veces el mismo defecto, se aplicaron estas reglas:

1. **Heredado frente a introducido.** La plantilla base (`c233a95`) ya traía en cada módulo hints de layout en español, IDs XML sin prefijo (`txtId`, `btnSave`, `rvList`), arreglos de catálogo en español (por ejemplo `"Tétanos"`, `"Húmedo"`) y algunos `Toast` literales. Lo **heredado y no modificado** se registra como observación y **no descuenta en B3**. Sí descuenta lo que el estudiante **introdujo**. Para B4, mantener IDs sin prefijo descuenta **0,5**, porque la instrucción 6 pide expresamente aplicar el prefijo a los objetos XML.
2. **Contradicción de la consigna.** No se permiten nuevos `strings`, pero los existentes no cubren etiquetas de campos. Por eso un layout sin etiquetas (`inv_`, `mark_`) **no se penaliza**, y un hint nuevo en inglés descuenta solo 0,5 (es un literal, aunque esté en el idioma correcto).
3. **B3 (2 pts).** B3.1: los mensajes en Kotlin usan `R.string` (1 = todos; 0,5 = literales nuevos en inglés; 0 = literales nuevos en español). B3.2: no hay textos o catálogos nuevos hardcodeados en layout o Kotlin (1 = ninguno nuevo; 0,5 = algunos nuevos).
4. **B4 (2 pts).** B4.1: nombres en inglés. B4.2: prefijo en clases **e** IDs XML (1 = completo; 0,5 = clases con prefijo e IDs sin prefijo).
5. **B2 (2 pts).** B2.1: separación Activity/ViewModel. Los métodos estáticos en `companion object` siguen el patrón que sugiere la propia plantilla (`//RecyViewModel.save(item)`) y **no descuentan**. Un "ViewModel" que no extiende `androidx.lifecycle.ViewModel` (`object`) o que se instancia con su constructor en la Activity descuenta 0,5. B2.2: usa una instancia compartida de `MemoryDataManager`.
6. **Borrado en modo creación (F4).** La plantilla define `doDelete()` con el ID tecleado en `txtId`. Si el estudiante no lo corrigió, en modo *crear* se puede escribir el ID de otro registro existente y eliminarlo sin haberlo seleccionado. Esto incumple "se elimina el registro seleccionado, no otros" y vale **F4 = 2** (defecto heredado no corregido).
7. **No doble penalización.** Un defecto se descuenta en un solo indicador (el más específico). Los demás solo lo mencionan.

### 1.4 Hallazgos transversales (no atribuibles a un estudiante)

| ID | Hallazgo | Evidencia | Impacto |
|---|---|---|---|
| T-1 | `MemoryDataManager` es una `class` y no un singleton. Cada `MemoryDataManager()` tiene su propia lista. | `data/memory/MemoryManager.kt:6-7` | Mala práctica del archivo restringido. 23 de 24 entregas la resolvieron con una instancia en `companion object` u `object`. `mark_docs/readmeDiana.md:63` la documenta correctamente, como pedía la consigna. |
| T-2 | Plantilla base con hints en español, IDs sin prefijo y literales `Toast` en español. | por ejemplo `RecyCrudActivity.kt:32,93,98` y `activity_recy_crud.xml:21-35` | Se tuvo en cuenta para la atribución (1.3). |
| T-3 | `ListAdapter.kt` de la base (`3769c54`) traía un defecto de posición (`items[position-1]`), corregido por el docente en `c233a95`. | `git show c233a95` | La estudiante de `veh_` lo detectó y corrigió en su rama (`d8f1e11`). Es evidencia de *debugging* autónomo. |
| T-4 | Los módulos `lic_` (jose-andres) y `wat_` (sin asignar) siguen siendo la plantilla: el código está comentado y el listado es `emptyList()`. | `LicCrudActivity.kt:74,121-138`, `WatCrudActivity.kt:77,134-151` | Sin entrega. |
| T-5 | Las descripciones de los PR en GitHub no se pudieron consultar (no hay `gh` disponible). | n/d | La evidencia de proceso se limita a commits y documentos del repositorio. |

---

## 2. Evaluación individual por módulo

> Estados: **Cumple** / **Cumple parcialmente** / **No cumple**. "IA trazable" significa evidencia verificable (archivo, metadato o declaración), no inferencia de estilo.

---

### Módulo 1 — Citas médicas (`app_`)

**Estudiante:** Pablo Agüero (git: `Pablo2219`) · **Branch:** `pablo-aguero` · **PR:** #29 (`17791ed`) · **Commits propios:** `9c3c983`, `e4961af`
**Archivos:** `AppAppointment.kt`, `AppSpecialty.kt`, `AppViewModel.kt`, `AppCrudActivity.kt`, `AppListActivity.kt`, `AppListAdapter.kt`, `activity_app_crud.xml`, `activity_app_list.xml`, `README.md`, `docs/appointments/evidence/debugging.txt`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL `e41323a` |
| E2 | 5 | 5 | Cumple | Por instrucción docente |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción docente |
| F1 | 3 | 3 | Cumple | `readForm()` valida y construye la entidad (`AppCrudActivity.kt:177-217`); `addAppointment` en VM |
| F2 | 3 | 3 | Cumple | `AppListAdapter.kt:21-27` muestra ID, médico, especialidad y fecha |
| F3 | 3 | 3 | Cumple | ID bloqueado (`:154`), confirmación (`:171`), `updateAppointment` |
| F4 | 3 | 3 | Cumple | Borra por `currentId` con confirmación; botón deshabilitado en modo creación (`:144-147`) |
| F5 | 3 | 3 | Cumple | `AppViewModel.kt:44-48` rechaza ID existente; la edición no se autodetecta como duplicado |
| F6 | 2 | 2 | Cumple | Menú `mnu_*` operativo y `mnu_delete` oculto al crear (`:263`) |
| F7 | 4 | 4 | Cumple | Fecha y hora futuras con verificación estricta del formato (`:195`) 1; hora considerada 1; especialidad desde enum 1; obligatorios 1 |
| F8 | 4 | 4 | Cumple | `by viewModels()`, repositorio compartido (`AppViewModel.kt:62-64`), `onResume` refresca |
| B1 | 3 | 3 | Cumple | Hereda `Identifier`, enum de especialidades, adaptador propio |
| B2 | 2 | 2 | Cumple | Lógica de persistencia en VM |
| B3 | 2 | 2 | Cumple | Todos los mensajes con `R.string`; textos del layout heredados |
| B4 | 2 | 2 | Cumple | Nombres en inglés; IDs `app_*` |
| B5 | 1 | 1 | Cumple | Sin cambios restringidos |
| **Total** | **50** | **48** | | |

**Hallazgos**
- *A1 (baja, observación):* el enum se muestra con su nombre técnico (`GENERAL_MEDICINE`). Recomendación: agregar un `displayName` en inglés.
- *A2 (baja, observación):* `AppAppointment` repite los campos de persona en lugar de reutilizar `Person`. Es válido, pero duplica la estructura.

**Resumen:** confirmados 48/50 · pendientes 0 · **nota final 48/50**. Fortalezas: validación estricta de fecha, documentación de errores (`README.md:15`, `debugging.txt`). Debilidades: menores.

**Análisis de uso de IA**
- Proceso: 2 commits propios con mensajes descriptivos; README y archivo de *debugging* explican el error raíz (repositorio comentado y `emptyList()`).
- Indicadores observados: código idiomático (`AppSpecialty.entries`, comentario técnico en `:194` sobre el parser que "corrige" fechas inválidas). No son prueba de IA.
- Explicación alternativa: dominio previo de Kotlin moderno; la documentación de *debugging* es consistente con trabajo propio.
- **Porcentaje de uso de IA trazable: no determinable (0 % con trazabilidad verificable).**

**Preguntas de defensa**
1. ¿Por qué `AppViewModel` guarda el repositorio en un `companion object` y qué pasaría si lo moviera a una propiedad de instancia?
2. Explique por qué en `AppCrudActivity.kt:195` compara `util.formatDateTime(date) != dateText`. ¿Qué fecha inválida detecta?
3. ¿Qué devuelve `updateAppointment` si el registro fue borrado mientras el formulario estaba abierto?
4. ¿Cómo se mantiene la especialidad al editar (`specialty.setSelection(ordinal)`) y qué riesgo tiene usar `ordinal`?

**Ejercicio práctico:** impedir dos citas con el mismo médico en la misma fecha y hora (sin rechazar la cita propia al editar), indicando qué clases se modifican.

---

### Módulo 2 — Control de vacunación (`vac_`)

**Estudiante:** Carlos (git: `Caguirret`) · **Branch asignado:** `carlos` · **Branch real:** `Caguirret` · **PR:** #39 (`87fbc41`) · **Commit propio:** `8741e3b`
**Archivos:** `VacRecord.kt`, `VacViewModel.kt`, `VacCrudActivity.kt`, `VacListActivity.kt`, `README.md`, `Evidencias/*.png`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 1 | Cumple parcialmente | `VacViewModel.kt:31` devuelve `false` después de `add()` |
| F2 | 3 | 3 | Cumple | `VacListActivity.kt:404-405` lista desde el VM |
| F3 | 3 | 1 | Cumple parcialmente | `loadExistingData` no carga ni bloquea `txtId` (`VacCrudActivity.kt:80-110`) |
| F4 | 3 | 3 | Cumple | Borra por `currentId` con confirmación y verifica la existencia |
| F5 | 3 | 3 | Cumple | `VacViewModel.kt:27-29` rechaza ID existente |
| F6 | 2 | 2 | Cumple | Menú operativo |
| F7 | 4 | 4 | Cumple | Fecha y hora no futuras 1; hora incluida 1; vacuna desde lista 1; todos los campos obligatorios y teléfono numérico 1 |
| F8 | 4 | 4 | Cumple | `by viewModels()`, repositorio compartido, `onResume` |
| B1 | 3 | 3 | Cumple | `VacRecord` hereda de `Person` |
| B2 | 2 | 2 | Cumple | VM con `MemoryDataManager` |
| B3 | 2 | 2 | Cumple | `R.string`; el arreglo `vaccines` (`:39`, con "Tétanos") y los hints son heredados |
| B4 | 2 | 1,5 | Cumple parcialmente | IDs XML sin `vac_` (`txtId`, `spnVaccineType`) |
| B5 | 1 | 1 | Cumple | Sin cambios restringidos |
| **Total** | **50** | **43,5** | | |

**Hallazgos**
- **V1 (alta, F1, −2):** `VacViewModel.save()` agrega el registro y devuelve `false` (`VacViewModel.kt:30-31`). Por eso la Activity muestra `TextDuplicateData` y no cierra el formulario (`VacCrudActivity.kt:199-213`), aunque el registro sí se guardó. Si el usuario pulsa Guardar de nuevo, recibe un duplicado real. **Esperado:** `return true`. **Corrección:** cambiar la línea 31.
- **V2 (alta, F3, −2):** al editar no se ejecuta `txtId.setText(record.id)` y el campo queda vacío y editable. La validación de obligatorios (`:115-135`) obliga a reescribir el ID, y si no coincide se rechaza (`:179`). **Corrección:** cargar el ID y poner `txtId.isEnabled = false` en `loadExistingData`.
- V3 (baja, observación): import sin uso `android.location.Location` (`VacRecord.kt:3`).

**Resumen:** **nota final 43,5/50**. Fortalezas: buenas validaciones y mensajes coherentes con los recursos. Debilidades: dos defectos funcionales de alta severidad en creación y edición, fáciles de corregir.

**Análisis de uso de IA**
- Proceso: un único commit con código y evidencias (25 archivos, en su mayoría capturas). El README de 148 líneas documenta capturas de debugging.
- Indicadores: comentarios en inglés con errores tipográficos ("vacinations", "asociated", "obviously") y la marca personal "these imports were add by Caguirret" (`VacCrudActivity.kt:19`). Son rasgos poco típicos de texto generado.
- El defecto V1 (devolver `false` tras éxito) es un error de transcripción humano frecuente.
- **Porcentaje trazable: no determinable (0 %).**

**Preguntas de defensa**
1. Explique qué ocurre en pantalla al guardar un registro nuevo. ¿Por qué aparece "La información ya se encuentra almacenada"?
2. ¿Por qué al editar el campo ID aparece vacío? Señale la línea que falta.
3. ¿Por qué `VacRecord` hereda de `Person` y no directamente de `Identifier`?
4. ¿Cómo evita la validación que se registre una vacunación con fecha futura?

**Ejercicio práctico:** corregir V1 y V2 en vivo y demostrar con el depurador (breakpoint en `save`) el valor devuelto.

---

### Módulo 3 — Renovación de licencias (`lic_`)

**Estudiante:** José Andrés · **Branch:** `jose-andres` (**no existe en el remoto**) · **PR:** ninguno · **Commits:** ninguno

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 0 | No cumple | No hay código del estudiante que compilar; el módulo es la plantilla |
| E2 | 5 | 5 | Asignado | **Por instrucción docente** (ver nota) |
| E3 | 5 | 3 | Asignado | **Por instrucción docente** (ver nota) |
| F1–F8 | 25 | 0 | No cumple | `LicCrudActivity.kt:74` (carga comentada), `:121` (`if (null != null)`), `:125-138` (save, update y delete comentados); `LicListActivity.kt:42` `emptyList()` |
| B1–B4 | 9 | 0 | No cumple | No hay entidad, ViewModel ni ajustes de prefijo |
| B5 | 1 | 0 | No aplica | Sin entrega |
| **Total** | **50** | **8** | | |

> **Nota:** los 8 puntos provienen solo de E2 y E3, asignados por instrucción. Como no hay ninguna entrega, **se recomienda que el docente confirme si corresponde 0/50**.

**Análisis de uso de IA:** no aplica (no hay código entregado).
**Acción:** verificar con el estudiante si trabajó en otra rama o repositorio no publicado.

---

### Módulo 4 — Control de enfermería (`med_`)

**Estudiante:** Luis Blandón (git: `glumie`) · **Branch:** `luis-blandon` · **PR:** #45 (`22ecf7a`) · **Commits propios:** `a9887bd`, `48b3bdb`, `978e559`, `b027f5d`, `f999b8e`
**Archivos:** `Med.kt`, `MedViewModel.kt`, `MedCrudActivity.kt`, `MedListActivity.kt`, `Evidencias Capturas/*`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `MedCrudActivity.kt:87-186` valida todo antes de `MedViewModel.save` |
| F2 | 3 | 3 | Cumple | `MedListActivity.kt:42-45` |
| F3 | 3 | 3 | Cumple | Precarga completa, ID bloqueado (`:72-84`) |
| F4 | 3 | 2 | Cumple parcialmente | `doDelete()` usa el `txtId` tecleado (`:188-196`); en modo creación borra otro registro |
| F5 | 3 | 3 | Cumple | `:174-177` |
| F6 | 2 | 2 | Cumple | Menú operativo |
| F7 | 4 | 4 | Cumple | Regex de presión `^\d{2,3}/\d{2,3}$` (`:132`) 1; peso, altura y oxigenación en rango 1; fecha válida 1; obligatorios, teléfono de 8 dígitos y email 1 |
| F8 | 4 | 4 | Cumple | VM con `companion` compartido |
| B1 | 3 | 3 | Cumple | `Med` hereda de `Person` |
| B2 | 2 | 2 | Cumple | Patrón estático de la plantilla |
| B3 | 2 | 2 | Cumple | Kotlin con `R.string`; layout sin cambios (heredado) |
| B4 | 2 | 1,5 | Cumple parcialmente | IDs sin `med_` |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **46,5** | | |

**Hallazgos**
- **M1 (media, F4, −1):** borrado por ID tecleado (heredado, no corregido). Corrección: usar `currentId` y ocultar *Delete* al crear.
- M2 (baja, observación): `oxygenation` es `Int` (`:144`), pero el hint del layout sugiere "98.0", así que un decimal se rechaza sin explicación. Conviene alinear tipo y hint.

**Resumen:** **nota final 46,5/50**. Buen historial incremental (5 commits que muestran la evolución: modelo → listado → edición/borrado → validaciones).

**Análisis de uso de IA**
- Proceso: 5 commits pequeños y progresivos con mensajes coherentes. Capturas del modo debug con breakpoints (`mode debbug(save1..3).png`).
- Indicadores: estilo homogéneo con la plantilla y validaciones directas. No hay indicadores relevantes.
- **Porcentaje trazable: no determinable (0 %).** La evidencia de proceso favorece autoría propia.

**Preguntas de defensa**
1. Explique la regex de `:132`. ¿Acepta "300/20"? ¿Debería?
2. ¿Por qué `MedViewModel` hereda de `ViewModel` si todos sus métodos están en el `companion object`?
3. ¿Qué pasa si en un formulario nuevo escribe el ID de un paciente existente y pulsa *Eliminar*?
4. ¿Qué mostró el depurador en las capturas "save1..3"?

**Ejercicio práctico:** validar que la sistólica sea mayor que la diastólica y corregir M1.

---

### Módulo 5 — Gestión de clientes (`cli_`)

**Estudiante:** C. Bonilla (git: `llolo12` / `Cristhian Bonilla`) · **Branch:** `c-bonilla` · **PR:** #27 (`a123511`) · **Commit propio:** `3cf879b`
**Archivos:** `CliClient.kt`, `CliViewModel.kt`, `CliCrudActivity.kt`, `CliListActivity.kt`, `activity_cli_crud.xml`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `CliCrudActivity.kt:100-141` |
| F2 | 3 | 3 | Cumple | `CliListActivity` con `CliViewModel.getAll()` |
| F3 | 3 | 3 | Cumple | Precarga de checkboxes, ID bloqueado (`:85-98`) |
| F4 | 3 | 2 | Cumple parcialmente | `doDelete()` con ID tecleado (`:143-151`) |
| F5 | 3 | 3 | Cumple | Cédula jurídica única (`CliViewModel.kt:49-51`, `CliCrudActivity.kt:130`) |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 3 | Cumple parcialmente | Formato oficial parcial (acepta cualquier primer dígito) 0,5; ≥1 servicio 1; multiselección de 4 servicios 1; dirección no obligatoria 0,5 |
| F8 | 4 | 4 | Cumple | |
| B1 | 3 | 3 | Cumple | `CliClient : Identifier` |
| B2 | 2 | 2 | Cumple | Validaciones de formato en el VM |
| B3 | 2 | 1,5 | Cumple parcialmente | Textos nuevos en español en el layout ("Cédula Jurídica…", "Servicios Contratados…") y en Kotlin (`:78-81`) |
| B4 | 2 | 1,5 | Cumple parcialmente | Layout reescrito sin prefijo (`txtCorporateId`, `chkInternet`) |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **45** | | |

**Hallazgos**
- **C1 (media, F7, −0,5):** `CliViewModel.kt:41` usa `^\d{1}-\d{3}-\d{6}$`, que acepta cédulas físicas como `1-111-111111`. La cédula jurídica costarricense comienza con `3`. Corrección: `^3-\d{3}-\d{6}$` o `^3\d{9}$`.
- C2 (media, F7, −0,5): provincia, cantón y distrito no son obligatorios (`:109`).
- C3 (media, F4, −1): borrado por ID tecleado.
- C4 (baja, B3/B4): el layout se reescribió por completo (103 líneas), pero con textos en español y sin prefijo `cli_`.

**Resumen:** **nota final 45/50**.

**Análisis de uso de IA**
- Proceso: un solo commit con mensaje en formato *conventional commits* ("feat(clients): … for exam requirements").
- Indicadores: KDoc formales que citan la consigna ("Uses MemoryDataManager as required by exam guidelines", `CliViewModel.kt:9`) y encabezado que enumera las validaciones (`CliCrudActivity.kt:19-25`). Estos rasgos son **compatibles** con asistencia, pero también con un estudiante disciplinado. No prueban nada.
- **Porcentaje trazable: no determinable (0 %).**

**Preguntas de defensa**
1. ¿Por qué su regex acepta `1-111-111111`? ¿Cuál es el formato oficial de la cédula jurídica?
2. ¿Por qué `isDuplicate` no se ejecuta al editar?
3. ¿Por qué guarda los servicios como `List<String>` en español y no como un enum?
4. ¿Qué texto del comentario "as required by exam guidelines" escribió usted y cuál copió?

**Ejercicio práctico:** cambiar la regex para exigir el formato `3-XXX-XXXXXX` y convertir los servicios en un `enum class CliService`.

---

### Módulo 6 — Registro de vuelos (`fli_`)

**Estudiante:** B. Conejo (git: `Brandon-Conejo-Quiros`) · **Branch:** `b-conejo` · **PR:** #26 (`3b2023a`) · **Commits propios:** `ace6650`, `eb90111`
**Archivos:** `Fli.kt`, `FliViewModel.kt`, `FliCrudActivity.kt`, `FliListActivity.kt`, `activity_fli_list.xml`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `FliCrudActivity.kt:93-155` |
| F2 | 3 | 3 | Cumple | `FliListActivity` con `FliViewModel.getAll()` |
| F3 | 3 | 3 | Cumple | `:77-91` |
| F4 | 3 | 0 | No cumple | **`//FliViewModel.delete(id)` está comentado (`:161`)** y aun así se muestra `TextDeleteSuccess` |
| F5 | 3 | 3 | Cumple | `:144-148` |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 3,5 | Cumple parcialmente | Número de vuelo `^[A-Z]{2}\d{4}$` 1; fecha futura 1; origen ≠ destino 1; obligatorios parciales (solo ID, nombre y vuelo, `:104`) 0,5 |
| F8 | 4 | 4 | Cumple | El defecto de borrado se penaliza solo en F4 |
| B1 | 3 | 2,5 | Cumple parcialmente | `Fli.kt:17` pasa `originCountry` como `country` y `flightDateTime.toLocalDate()` como `birthDate`: mal uso semántico de la herencia |
| B2 | 2 | 1,5 | Cumple parcialmente | `object FliViewModel` no es un `ViewModel` (`FliViewModel.kt:6`) |
| B3 | 2 | 2 | Cumple | Kotlin con `R.string`; layout heredado |
| B4 | 2 | 1,5 | Cumple parcialmente | IDs sin prefijo; variables `fli_item` y `fli_obj` mezclan estilos |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **43** | | |

**Hallazgos**
- **F-1 (crítica, F4, −3):** el borrado no se ejecuta, pero el usuario recibe un mensaje de éxito. Es un falso positivo. Corrección: descomentar `FliViewModel.delete(id)` y usar `currentId`.
- F-2 (media, B1): la fecha de nacimiento de la persona se reemplaza con la fecha del vuelo. Corrección: no sobrescribir `birthDate` o pedirla en el formulario.

**Resumen:** **nota final 43/50**.

**Análisis de uso de IA**
- Proceso: 2 commits. El segundo dice "For the purposes of not having to pull, I fixed it manually by copy-pasting the exact same code" (`eb90111`). Es un mensaje informal y típico de un humano.
- Indicadores: no hay rasgos de generación. Dejar `delete` comentado es un descuido de integración.
- **Porcentaje trazable: no determinable (0 %).**

**Preguntas de defensa**
1. ¿Qué ocurre al pulsar *Eliminar* en un vuelo existente? Demuéstrelo con un breakpoint.
2. ¿Por qué `FliViewModel` es un `object` y no hereda de `ViewModel`? ¿Qué cambia?
3. ¿Por qué `Fli` pasa `flightDateTime` como `birthDate` a `Person`?
4. ¿Qué significa "copy-pasting the exact same code" en su segundo commit? ¿De dónde lo copió?

**Ejercicio práctico:** habilitar el borrado y validar que el número de vuelo sea único por fecha.

---

### Módulo 7 — Alquiler de vehículos (`rent_`)

**Estudiante:** Yordi (git: `yorconza`) · **Branch:** `yordi` · **PR:** #40 (`fdba7ff`) · **Commit propio:** `b2ed296`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `validateForm()` por campo (`RentCrudActivity.kt:132-220`) y confirmación |
| F2 | 3 | 3 | Cumple | `fullName` incluye vehículo y placa (`Rent.kt:30-31`) |
| F3 | 3 | 3 | Cumple | `:104-130`, update con unicidad de placa |
| F4 | 3 | 3 | Cumple | Botón y menú *Delete* ocultos al crear (`:75`, `:281-284`) |
| F5 | 3 | 3 | Cumple | ID y placa únicos excluyendo el propio registro (`RentViewModel.kt:23-43`) |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 4 | Cumple | Lista hatchback/sedan/SUV/microbus 1; placa y kilometraje ≥ 0 1; licencia 1; obligatorios y email 1 |
| F8 | 4 | 4 | Cumple | |
| B1 | 3 | 3 | Cumple | `Rent : Person`, constantes nombradas |
| B2 | 2 | 1,5 | Cumple parcialmente | `class RentViewModel` sin heredar de `ViewModel` (`RentViewModel.kt:7`) |
| B3 | 2 | 1,5 | Cumple parcialmente | Mensajes de error literales en inglés (`RentCrudActivity.kt:49-53`) |
| B4 | 2 | 1,5 | Cumple parcialmente | IDs sin prefijo |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **46,5** | | |

**Hallazgos:** R1 (baja, B3): los errores por campo deberían usar `R.string.TextSaveError`. R2 (baja, B2): `RentViewModel` debería extender `ViewModel`.

**Resumen:** **nota final 46,5/50**. Es de las implementaciones funcionales más completas.

**Análisis de uso de IA**
- Proceso: un commit único con mensaje en español.
- Indicadores: constantes centralizadas para mensajes, `onPrepareOptionsMenu` y validación con foco por campo. Son patrones de buena práctica compatibles con asistencia, pero no prueban nada.
- **Porcentaje trazable: no determinable (0 %).**

**Preguntas de defensa**
1. ¿Por qué `existsByPlate` recibe `excludeId`? Muestre un caso en que fallaría sin ese parámetro.
2. ¿Por qué definió los mensajes como constantes en inglés en lugar de usar `R.string`?
3. ¿Qué diferencia hay entre `onCreateOptionsMenu` y `onPrepareOptionsMenu` en su módulo?
4. ¿Por qué `RentViewModel` no hereda de `ViewModel`?

**Ejercicio práctico:** validar la placa con el formato `ABC-123` y reemplazar los literales por `R.string.TextSaveError`.

---

### Módulo 8 — Eventos culturales (`eve_`)

**Estudiante:** Isaac (git: `Isaac-CruzJ`) · **Branch:** `isaac` · **PR:** #34 (`ee3b619`) · **Commits:** `cf6bbf8` (commit **raíz sin padre**), `f8874e7` (merge de historias no relacionadas)
**Archivos:** `EveCrudActivity.kt`, `EveListActivity.kt`, `activity_eve_crud.xml`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 2 | Cumple parcialmente | Crea y valida, pero guarda en una lista estática de la Activity (`EveCrudActivity.kt:245-246`, `:298-302`) |
| F2 | 3 | 3 | Cumple | Adaptador propio con resumen (`EveListActivity.kt:53-76`) |
| F3 | 3 | 3 | Cumple | `:147-167`, reemplazo por índice (`:248-253`) |
| F4 | 3 | 2 | Cumple parcialmente | Borrado por `txtId` tecleado (`:260-273`) |
| F5 | 3 | 3 | Cumple | ID único y asiento único por evento (`:169-183`, `:215-228`) |
| F6 | 2 | 2 | Cumple | Navegación operativa, aunque usa el literal `"EXTRA_ID"` (`:93`, `EveListActivity.kt:48`) en lugar de la constante `EXTRA_ID` |
| F7 | 4 | 4 | Cumple | Asiento único por (tipo, lugar, fecha) 1; lista Teatro/Cine/Concierto 1; selectores de fecha y hora 1; obligatorios 1 |
| F8 | 4 | 2 | Cumple parcialmente | No hay comunicación con un ViewModel (0) ni uso de `MemoryManager` (0); consistencia 1; refresco 1 |
| B1 | 3 | 0,5 | No cumple | `EventRecord` es una `data class` anidada que **no hereda de `Identifier`** (`:25-43`); los datos viven en la Activity |
| B2 | 2 | 0 | No cumple | No existe un ViewModel |
| B3 | 2 | 0 | No cumple | Toasts nuevos en español (`:203`, `:209`, `:224`), "Asiento:" (`:41`) y nuevos textos en el layout ("Calendario", "Hora") |
| B4 | 2 | 1 | Cumple parcialmente | Nombres en inglés 1; sin prefijo en entidad ni IDs 0 |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **36,5** | | |

**Hallazgos**
- **E-1 (crítica, B1/B2/F8):** incumple las tres reglas técnicas centrales (entidad derivada de `Identifier`, ViewModel y `MemoryManager`). Corrección: crear `EveAttendance : Person`, `EveViewModel` con `MemoryDataManager` compartido y mover a él `isSeatTakenByOther`.
- E-2 (media, F4): borrado por ID tecleado.
- E-3 (media, Git): el commit `cf6bbf8` no tiene padre (se reinició el repositorio y se subió el proyecto completo) y luego se fusionaron historias no relacionadas (`f8874e7`). Incumple "branch creado desde `development`".

**Resumen:** **nota final 36,5/50**. La regla del escenario (asiento único) está bien resuelta, pero la arquitectura MVVM no se respetó.

**Análisis de uso de IA**
- Proceso: el commit raíz contiene todo el proyecto, así que no hay evolución observable. Mensaje en español.
- Indicadores: se aparta de la arquitectura base (lista en el `companion` de la Activity) y mezcla español e inglés. Si hubo asistencia, no siguió las restricciones del enunciado.
- **Porcentaje trazable: no determinable (0 %).**

**Preguntas de defensa**
1. ¿Dónde se almacenan los registros y qué pasa con ellos si Android destruye el proceso?
2. ¿Por qué `EventRecord` no hereda de `Identifier`? ¿Qué cambiaría al reutilizar `ListAdapter`?
3. Explique `isSeatTakenByOther`. ¿Por qué excluye el ID de la persona actual?
4. ¿Por qué el commit `cf6bbf8` no tiene historial previo? Describa los comandos Git que usó.

**Ejercicio práctico:** extraer `EveViewModel` con `MemoryDataManager` y mover la validación del asiento al ViewModel.

---

### Módulo 9 — Farmacia (`pha_`)

**Estudiante:** Jeremy (git: `JeremyDlg`) · **Branch asignado:** `jeremy` · **Branch real:** `JeremyDlg` · **PR:** #46 (`28bc089`, **revertido** por el docente en `12e01d2`) y #49 (`67d6e23`) · **Commits propios:** `d14f83d`, `28bc089`, `889269b`
**Archivos:** `PhaPharmacy.kt`, `PhaViewModel.kt`, `PhaCrudActivity.kt`, `PhaListActivity.kt`, layouts `pha_*`, `app/Errores-Jeremy.md`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `PhaCrudActivity.kt:88-159` |
| F2 | 3 | 3 | Cumple | `fullName` con medicamentos y monto (`PhaPharmacy.kt:20-21`) |
| F3 | 3 | 3 | Cumple | `:71-86` |
| F4 | 3 | 2 | Cumple parcialmente | `doDelete()` con el ID tecleado: en modo creación borra cualquier ID existente (`:161-172`) |
| F5 | 3 | 3 | Cumple | `:147-151` |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 3,5 | Cumple parcialmente | Fecha no futura 1; multiselección y ≥1 medicamento 1; monto > 0 1; obligatorios parciales (apellidos y dirección opcionales) 0,5 |
| F8 | 4 | 4 | Cumple | |
| B1 | 3 | 3 | Cumple | `PhaPharmacy : Person` |
| B2 | 2 | 2 | Cumple | |
| B3 | 2 | 1,5 | Cumple parcialmente | Nuevo hint "Nombre Paciente"; medicamentos en español reflejados en Kotlin (`:81-83`, `:125-127`) |
| B4 | 2 | 2 | Cumple | IDs `pha_*` en CRUD y listado |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **46** | | |

**Hallazgos:** P1 (media, F4): usar `currentId`. P2 (baja): los medicamentos se guardan como texto unido por comas, lo que dificulta consultas. Conviene usar `List<String>` o un enum.
**Proceso:** el PR #46 se fusionó y luego se revirtió. El #49 lo reemplazó. `Errores-Jeremy.md` (218 líneas) documenta errores y soluciones.

**Resumen:** **nota final 46/50**.

**Análisis de uso de IA**
- Indicadores: código sencillo y cercano a la plantilla. La documentación extensa de errores es evidencia de proceso.
- **Porcentaje trazable: no determinable (0 %).**

**Preguntas de defensa**
1. ¿Por qué se revirtió el PR #46 y qué cambió en el #49?
2. Explique la validación de `:119`. ¿Qué sucede con una compra registrada exactamente "ahora"?
3. ¿Por qué `medicines` es un `String` y no una lista?
4. ¿Qué error describe en `Errores-Jeremy.md` que le costó más resolver?

**Ejercicio práctico:** convertir `medicines` en `List<PhaMedicine>` (enum) y corregir P1.

---

### Módulo 10 — Reclutamiento (`recru_`)

**Estudiante:** Mario (git: `MarioEspinoza16`) · **Branch:** `mario` · **PR:** #32 (`405336c`) · **Commit propio:** `faf53bd`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `RecruCrudActivity.kt:128-214` |
| F2 | 3 | 3 | Cumple | Adaptador propio con nombre y empresa (`RecruListActivity.kt:61-87`) |
| F3 | 3 | 3 | Cumple | `:97-126` |
| F4 | 3 | 3 | Cumple | Borra por `currentId` (`:216-227`) |
| F5 | 3 | 3 | Cumple | Persona y empresa únicas excluyendo la propia postulación (`RecruViewModel.kt:47-55`) |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 4 | Cumple | Persona y empresa 1; fecha no futura con `ResolverStyle.STRICT` (`:153-169`) 1; multiselección de roles 1; obligatorios y email 1 |
| F8 | 4 | 4 | Cumple | `ViewModelProvider` y repositorio compartido |
| B1 | 3 | 3 | Cumple | `RecruApplication : Identifier` con composición de `Person` y enum `RecruRole` |
| B2 | 2 | 2 | Cumple | Resultado tipado `RecruSaveResult` |
| B3 | 2 | 2 | Cumple | Layout sin textos nuevos (solo prefijó los IDs) |
| B4 | 2 | 2 | Cumple | IDs `recru_*` |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **48** | | |

**Hallazgos:** R-1 (baja, observación): comentario en español en `RecruCrudActivity.kt:96`. R-2 (baja): la clase `RecruListAdapter` está en el mismo archivo que la Activity.

**Resumen:** **nota final 48/50**. Es una de las implementaciones más sólidas.

**Análisis de uso de IA**
- Proceso: un solo commit con 310 líneas añadidas.
- Indicadores: técnicas por encima del nivel de la plantilla (`BigDecimal`, `ResolverStyle.STRICT`, `UUID`, enum de resultado, adaptador privado). Son compatibles con asistencia, pero no prueban nada. El comentario en español con redacción coloquial (`:96`) sugiere intervención propia.
- **Porcentaje trazable: no determinable (0 %).**

**Preguntas de defensa**
1. ¿Por qué el ID de la postulación es un `UUID` y no la cédula? ¿Qué regla del escenario lo exige?
2. ¿Qué hace `ResolverStyle.STRICT` y por qué usa `uuuu` en lugar de `yyyy`?
3. ¿Por qué `hasDuplicate` compara `existing.id != application.id`?
4. ¿Por qué usó `BigDecimal` para la pretensión salarial?

**Ejercicio práctico:** permitir dos postulaciones de la misma persona a la misma empresa solo si los roles son distintos.

---

### Módulo 11 — Subastas (`bid_`)

**Estudiante:** Krystal (git: `Krily0Angel`) · **Branch:** `krystal` · **PR:** #47 (`e9a4e84`) · **Commits propios:** `aeb3173`, `7bee8a3` ("Examen 1 Bid", con un minuto de diferencia)

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `BidCrudActivity.kt:143-217` |
| F2 | 3 | 3 | Cumple | `BidListActivity.kt:59-64` |
| F3 | 3 | 3 | Cumple | `:113-141`, revalidación en `update` |
| F4 | 3 | 3 | Cumple | Por `currentId` (`:219-240`) |
| F5 | 3 | 3 | Cumple | La regla del escenario (monto mayor que la puja anterior del artículo) se aplica en alta y edición excluyendo la propia puja (`BidViewModel.kt:83-90`) |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 4 | Cumple | Monto mayor que el máximo anterior 1; fecha no futura (Activity y VM) 1; lista de artículos 1; obligatorios 1 |
| F8 | 4 | 4 | Cumple | |
| B1 | 3 | 3 | Cumple | `Bid` hereda de `Person` |
| B2 | 2 | 2 | Cumple | Validación de negocio en el VM |
| B3 | 2 | 2 | Cumple | Sin literales nuevos |
| B4 | 2 | 1,5 | Cumple parcialmente | IDs sin prefijo |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **47,5** | | |

**Hallazgos:** B-1 (baja): un rechazo por monto insuficiente muestra el genérico `TextSaveError` (`:215`). B-2 (baja): la descripción del artículo se escribe a mano y no se deriva del código seleccionado.

**Resumen:** **nota final 47,5/50**.

**Análisis de uso de IA**
- Indicadores: formato muy vertical (cada argumento en su línea, `BidCrudActivity.kt:52-65`), **línea en blanco inicial** en `Bid.kt`, `BidViewModel.kt`, `BidCrudActivity.kt` y `BidListActivity.kt`. **La misma huella aparece en `ens_` (Jimena) y en `PayViewModel.kt` (Sharon).** Puede deberse a una fuente común (una misma herramienta, un formateador o código compartido), pero **no prueba generación por IA**.
- Proceso: dos commits casi simultáneos con el mismo mensaje y sin evolución visible.
- **Porcentaje trazable: no determinable (0 %).**

**Preguntas de defensa**
1. Explique `isValidBid`. ¿Por qué filtra `it.id != bid.id`?
2. Si edita una puja antigua cuando ya existe una mayor, ¿qué ocurre y por qué?
3. ¿Por qué `Bid` sobrescribe (`override`) las propiedades de `Person`?
4. ¿Qué herramienta o formato produjo la línea en blanco inicial de sus archivos?

**Ejercicio práctico:** mostrar un mensaje distinto cuando la puja es menor que la máxima y marcar automáticamente `awarded` en la puja más alta.

---

### Módulo 12 — SINPE Móvil (`sin_`)

**Estudiante:** Esmeralda · **Branch:** `esmeralda` · **PR:** #41 (`ffc5cae`) · **Commit propio:** `026fe45`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `SinCrudActivity.kt:87-155` |
| F2 | 3 | 3 | Cumple | |
| F3 | 3 | 3 | Cumple | `:70-85` |
| F4 | 3 | 2 | Cumple parcialmente | Borrado por ID tecleado (`:157-165`) |
| F5 | 3 | 2 | Cumple parcialmente | El ID de la transferencia es la cédula del remitente (`:129`, `:143-148`): **una persona solo puede registrar una transferencia** |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 3 | Cumple parcialmente | Teléfono destino de 8 dígitos 1; origen ≠ destino solo si se ingresa el teléfono de origen, que es opcional (`:112-120`) 0,5; fecha no futura 1; monto sin validar (`:97`) 0,5 |
| F8 | 4 | 4 | Cumple | |
| B1 | 3 | 3 | Cumple | `Sinpe : Identifier` |
| B2 | 2 | 1,5 | Cumple parcialmente | `object SinViewModel : IRepository` (`SinViewModel.kt:7`): actúa como repositorio, no como ViewModel |
| B3 | 2 | 2 | Cumple | |
| B4 | 2 | 1,5 | Cumple parcialmente | IDs sin prefijo; la entidad `Sinpe` no usa el prefijo exacto `Sin` |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **44** | | |

**Hallazgos:** S1 (media, F5): usar un ID de transacción (UUID o consecutivo) independiente de la cédula. S2 (media, F7): hacer obligatorio el teléfono de origen y validar `amount > 0`.

**Resumen:** **nota final 44/50**.

**Análisis de uso de IA**
- Indicadores: implementación mínima y cercana a la plantilla. Mensaje de commit en inglés con errores ("succesfully", "funtionality"), típico de un humano.
- **Porcentaje trazable: no determinable (0 %).**

**Preguntas de defensa**
1. ¿Puede la misma persona hacer dos SINPE? Pruébelo en vivo.
2. ¿Por qué `SinViewModel` implementa `IRepository`? ¿Qué capa representa realmente?
3. ¿Qué pasa si se deja vacío el teléfono de origen e igual al destino?
4. ¿Qué valida respecto al monto?

**Ejercicio práctico:** generar un ID de transacción con `UUID` y exigir `amount > 0`.

---

### Módulo 13 — Nómina (`pay_`)

**Estudiante:** Sharon (git: `Sharonjacamo`) · **Branch:** `sharon` · **PR:** #31 (`a3ff8ab`) · **Commits propios:** `a1d5e7f` y tres commits de README (`7b16840`, `4fb0a96`, `846db79`)

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `PayCrudActivity.kt:99-208` |
| F2 | 3 | 3 | Cumple | |
| F3 | 3 | 3 | Cumple | `:79-96` |
| F4 | 3 | 2 | Cumple parcialmente | Borrado por ID tecleado (`:233-241`) |
| F5 | 3 | 3 | Cumple | Cédula y número de empleado únicos, excluyendo el propio registro (`PayViewModel.kt:20-52`) |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 4 | Cumple | IBAN `CR` + 20 dígitos y **dígito de control mod-97** (`:210-231`) 1; mes 1..actual (`:150-155`) 1; lista de bancos 1; obligatorios, email y teléfono 1 |
| F8 | 4 | 4 | Cumple | |
| B1 | 3 | 3 | Cumple | `PayEmployee : Person` |
| B2 | 2 | 1,5 | Cumple parcialmente | `object PayViewModel` (`PayViewModel.kt:7`) |
| B3 | 2 | 2 | Cumple | |
| B4 | 2 | 1,5 | Cumple parcialmente | IDs sin prefijo |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **46** | | |

**Hallazgos:** N1 (baja): el mes no considera el año, así que en enero no se puede registrar el pago de diciembre anterior. N2 (baja): con la cédula como ID, un empleado solo puede tener un pago y no uno por mes.

**Resumen:** **nota final 46/50**. Evidencia de debugging completa (`Evidencias/01..17_*.png`, `README_Payroll_Sharon.md`).

**Análisis de uso de IA**
- Indicadores: el algoritmo IBAN mod-97 (`:210-231`) supera lo pedido y es un algoritmo conocido. `PayViewModel.kt` empieza con una línea en blanco (la huella compartida con `bid_` y `ens_`).
- Explicación alternativa: el algoritmo es estándar y aparece en documentación pública. Las 17 capturas numeradas muestran un proceso real de depuración (formulario vacío, `loadExistingData` comentado, delete comentado).
- **Porcentaje trazable: no determinable (0 %).**

**Preguntas de defensa**
1. Explique paso a paso el cálculo mod-97. ¿Por qué se mueven los primeros 4 caracteres al final?
2. ¿Por qué `isEmployeeNumberDuplicate` recibe `excludedId`?
3. ¿Cómo registraría la nómina de dos meses distintos para el mismo empleado?
4. ¿Qué mostraba la captura `09_Causa_LoadExistingData_Comentado.png`?

**Ejercicio práctico:** agregar el año de pago y validar que (año, mes) no sea posterior al actual.

---

### Módulo 14 — Inventario (`inv_`)

**Estudiante:** Bryan (git: `Bradza88`) · **Branch:** `bryan` · **PR:** #38 (`9c07a5b`) · **Commit propio:** `7bb9012` (923 líneas añadidas en un solo commit)
**Archivos:** `inv_InventoryEntry.kt`, `inv_Supplier.kt`, `inv_InventoryViewModel.kt`, `inv_SupplierViewModel.kt`, `InvCrudActivity.kt`, `InvListActivity.kt`, `inv_InventoryAdapter.kt`, layouts `inv_*`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `InvCrudActivity.kt:322-400` con confirmación |
| F2 | 3 | 3 | Cumple | Adaptador propio ordenado por fecha (`inv_InventoryViewModel.kt:24-28`) |
| F3 | 3 | 3 | Cumple | `:190-221` |
| F4 | 3 | 3 | Cumple | Por `inv_currentId`, oculto al crear |
| F5 | 3 | 3 | Cumple | Impide un ingreso idéntico en todos los campos (`inv_InventoryViewModel.kt:100-136`) y proveedores duplicados |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 4 | Cumple | Fecha no futura (`:97`) 1; lista de proveedores con alta en diálogo 1; obligatorios y email 1; cantidad > 0 y costo ≥ 0 1 |
| F8 | 4 | 4 | Cumple | |
| B1 | 3 | 3 | Cumple | Entidades `: Identifier`, composición de `Person` |
| B2 | 2 | 2 | Cumple | |
| B3 | 2 | 2 | Cumple | **Sin ningún literal** en layout ni Kotlin |
| B4 | 2 | 2 | Cumple | Prefijo `inv_` en todo |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **48** | | |

**Hallazgos (observaciones sin deducción)**
- I-1: los `EditText` del formulario no tienen hint ni etiqueta (`activity_inv_crud.xml:24-95`), así que el usuario no sabe qué campo es cada uno. Es una consecuencia de cumplir la restricción de *strings* y un problema de usabilidad.
- I-2: el prefijo se aplica incluso a nombres de clase (`inv_InventoryEntry`) y a valores de enum (`inv_success`). Esto rompe las convenciones de Kotlin (PascalCase y UPPER_CASE), aunque cumple la consigna.
- I-3: la regla de duplicados exige igualdad de todos los campos, lo que es muy laxo.

**Resumen:** **nota final 48/50**.

**Análisis de uso de IA**
- Proceso: 923 líneas en un único commit, sin evolución observable. Según el documento de análisis, esto justifica revisar la evolución del trabajo, pero no demuestra uso de IA.
- Indicadores: aplicación literal y exhaustiva de la consigna (prefijo en cada variable y lambda), técnicas no vistas en la base (`onSaveInstanceState` y `onRestoreInstanceState`, `ResolverStyle.STRICT`, `Locale.ROOT`, ViewModel de proveedores con diálogo), enum de resultados y estilo vertical uniforme. Es el módulo con **mayor densidad de indicadores compatibles con asistencia**. Aun así, **no son prueba**.
- **Porcentaje trazable: no determinable (0 %).** Se recomienda priorizar la defensa técnica.

**Preguntas de defensa**
1. ¿Por qué sobrescribe `onSaveInstanceState` y `onRestoreInstanceState`? ¿Qué problema resuelven en su pantalla?
2. ¿Qué diferencia hay entre `yyyy` y `uuuu` con `ResolverStyle.STRICT`?
3. ¿Por qué `inv_isDuplicate` compara todos los campos? Proponga una regla más útil.
4. ¿Por qué no hay hints en los campos? ¿Cómo sabe el usuario qué escribir?
5. Recorra con el depurador el alta de un proveedor desde el diálogo.

**Ejercicio práctico:** cambiar la regla de duplicado a "mismo código de producto, proveedor y fecha y hora" y mostrar `TextDuplicateData`.

---

### Módulo 15 — Naviera (`ship_`)

**Estudiante:** María (git: `MariM31`) · **Branch:** `maria` · **PR:** #37 (`fc8cdca`) · **Commit propio:** `16de95b`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `ShipCrudActivity.kt:128-280` |
| F2 | 3 | 3 | Cumple | Muestra contenedor y responsable |
| F3 | 3 | 3 | Cumple | Contenedor bloqueado y confirmación (`:101-125`, `:265-278`) |
| F4 | 3 | 3 | Cumple | Por `currentId` y verifica la existencia (`:284-322`) |
| F5 | 3 | 3 | Cumple | Contenedor único (`:211-220`) |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 4 | Cumple | Alfanumérico `^[A-Z0-9]+$` (`:164`) 1; fecha no futura 1; producto seleccionable 1; tipo húmedo/seco, obligatorios y peso > 0 1 |
| F8 | 4 | 4 | Cumple | |
| B1 | 3 | 3 | Cumple | `ShipMaintenance : Identifier` con composición de `Person` |
| B2 | 2 | 2 | Cumple | |
| B3 | 2 | 2 | Cumple | Arreglos (`:39-40`) y layout heredados |
| B4 | 2 | 1,5 | Cumple parcialmente | IDs sin prefijo |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **47,5** | | |

**Hallazgos:** S-1 (baja): si el registro no existe al cargar, muestra `TextSaveError` en vez de `TextDataNoFound` (`:94`).

**Resumen:** **nota final 47,5/50**.

**Análisis de uso de IA**
- Indicadores: formato vertical en los `Toast` y líneas en blanco dobles. El estilo es consistente con un editor y no hay rasgos concluyentes.
- **Porcentaje trazable: no determinable (0 %).**

**Preguntas de defensa**
1. ¿Por qué el número de contenedor es el ID del registro? ¿Qué implica para registrar varios mantenimientos del mismo contenedor?
2. Explique la condición `existingItem != null && currentId != containerNum`.
3. ¿Por qué decidió que el peso sea > 0 y la temperatura pueda ser negativa?

**Ejercicio práctico:** permitir varios mantenimientos por contenedor (ID compuesto contenedor + fecha) manteniendo la unicidad.

---

### Módulo 16 — Biblioteca (`lib_`)

**Estudiante:** F. Quirós (git: `Franc0Q`) · **Branch:** `f-quiros` · **PR:** #44 (`0fa08c0`) · **Commit propio:** `ea348ae`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `LibCrudActivity.kt:153-226` con confirmación |
| F2 | 3 | 3 | Cumple | `LibReservationAdapter.kt:20-28` muestra libros, sede y fechas |
| F3 | 3 | 3 | Cumple | `:125-151` |
| F4 | 3 | 3 | Cumple | Solo en modo edición (`:228-236`) |
| F5 | 3 | 3 | Cumple | `LibViewModel.kt:27-31` |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 3,5 | Cumple parcialmente | Devolución posterior a la reserva (`LibViewModel.kt:41-43`) 1; multiselección de libros ≥1 1; lista de sedes 1; obligatorios parciales (segundo apellido y dirección opcionales) 0,5 |
| F8 | 4 | 4 | Cumple | `by viewModels()` y repositorio compartido |
| B1 | 3 | 3 | Cumple | `LibReservation : Person` |
| B2 | 2 | 2 | Cumple | |
| B3 | 2 | 1,5 | Cumple parcialmente | Nuevos textos literales (en inglés) en el layout |
| B4 | 2 | 1,5 | Cumple parcialmente | IDs `lib_*` en el CRUD, pero el listado sigue con `rvList` y `btnAdd` |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **46,5** | | |

**Hallazgos:** L1 (baja): en `LibViewModel.getAll` (`:15-21`), el cast `item as LibReservation` lanzaría una excepción si el repositorio contuviera otro tipo. Conviene usar `filterIsInstance`. L2 (baja): los títulos de libro se leen del texto del `CheckBox` (`:141-143`), lo que acopla datos y UI.

**Resumen:** **nota final 46,5/50**.

**Análisis de uso de IA**
- Indicadores: bucle `for` manual con cast (estilo principiante, `LibViewModel.kt:17-19`) y error tipográfico en el commit ("implmentation"). Son rasgos poco típicos de generación automática.
- **Porcentaje trazable: no determinable (0 %).**

**Preguntas de defensa**
1. ¿Qué pasaría si `getAll` encontrara un objeto que no es `LibReservation`?
2. ¿Por qué la validación de fechas está en el ViewModel y no en la Activity?
3. ¿Cómo reservaría el mismo estudiante dos veces en fechas distintas?

**Ejercicio práctico:** reemplazar el bucle por `filterIsInstance` y permitir varias reservas por estudiante.

---

### Módulo 17 — Tipo de cambio (`exch_`)

**Estudiante:** Yul Reyes (git: `yultap`) · **Branch:** `yul-reyes` · **PR:** #30 (`23fc152`) · **Commit propio:** `00843fd`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL (el cambio de AGP no impide compilar) |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `ExchCrudActivity.kt:167-221` |
| F2 | 3 | 3 | Cumple | |
| F3 | 3 | 3 | Cumple | `:147-165` |
| F4 | 3 | 3 | Cumple | Botón y menú *Delete* ocultos al crear (`:97`, `:235-237`) |
| F5 | 3 | 2 | Cumple parcialmente | El ID es la cédula: una persona solo puede registrar un cambio de divisas |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 3 | Cumple parcialmente | Fecha no futura (selector con `maxDate` y validación) 1; banco desde lista 1; tasa y monto > 0 1; **el monto calculado ignora la dirección del cambio** 0 |
| F8 | 4 | 4 | Cumple | |
| B1 | 3 | 3 | Cumple | `ExchTransaction : Person` |
| B2 | 2 | 2 | Cumple | |
| B3 | 2 | 2 | Cumple | Literales del layout heredados |
| B4 | 2 | 1,5 | Cumple parcialmente | IDs sin prefijo |
| B5 | 1 | 1 | Cumple | `libs.versions.toml` no es un archivo restringido |
| **Total** | **50** | **45,5** | | |

**Hallazgos**
- **X1 (alta, F7, −1):** `total = rate * amount` (`:140`, `:192`) sin importar la moneda. Para CRC→USD hay que dividir (`amount / rate`). **Corrección:** `if (currency == "USD") amount * rate else amount / rate`.
- X2 (media, proyecto): el PR bajó AGP de `9.4.1` a `9.3.0` en `gradle/libs.versions.toml`, lo que afecta a todos los módulos. Debió consultarse o documentarse.
- X3 (baja): `insert()` duplica a `save()` y no se usa (`ExchViewModel.kt:27-29`). `README_EXCHANGE.md` está vacío (0 líneas).

**Resumen:** **nota final 45,5/50**.

**Análisis de uso de IA**
- Indicadores: el ajuste de AGP es un arreglo de entorno típico de quien tuvo errores locales de Gradle. El método redundante y el README vacío sugieren trabajo apresurado y propio.
- **Porcentaje trazable: no determinable (0 %).**

**Preguntas de defensa**
1. Si cambio 10 000 colones a dólares con un tipo de 520, ¿cuánto debería mostrar la app? ¿Y cuánto muestra?
2. ¿Por qué modificó la versión de AGP? ¿Qué error le dio Gradle?
3. ¿Para qué sirve `insert()` si ya existe `save()`?

**Ejercicio práctico:** corregir X1 según la moneda seleccionada y recalcular al cambiar el `Spinner`.

---

### Módulo 18 — Capacitación (`train_`)

**Estudiante:** JP Ríos (git: `joriosb145` / `Jose Pablo Rios`) · **Branch:** `jp-rios` · **PR:** #43 (`f2aa074`) · **Commit propio:** `1efd08a`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `TrainCrudActivity.kt:132-180` |
| F2 | 3 | 3 | Cumple | |
| F3 | 3 | 3 | Cumple | Confirmación al editar (`:124-130`) |
| F4 | 3 | 3 | Cumple | Solo en modo edición (`:182-192`) |
| F5 | 3 | 3 | Cumple | `:168-172` |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 3,5 | Cumple parcialmente | Fecha no anterior a hoy (`:151`) 1; multiselección ≥1 curso 1; obligatorios 1; email sin validar formato 0,5 |
| F8 | 4 | 4 | Cumple | |
| B1 | 3 | 3 | Cumple | `TrainRegistration : Person` y enum `TrainCourse` |
| B2 | 2 | 2 | Cumple | |
| B3 | 2 | 1,5 | Cumple parcialmente | Nuevos textos literales (en inglés) en el layout |
| B4 | 2 | 2 | Cumple | IDs `train_*` |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **47** | | |

**Resumen:** **nota final 47/50**.

**Análisis de uso de IA**
- Indicadores: enum con `displayName` y `toString`. Es un patrón conocido y no hay rasgos concluyentes.
- **Porcentaje trazable: no determinable (0 %).**

**Preguntas de defensa**
1. ¿Por qué compara `toLocalDate()` y no la fecha y hora completas en `:151`?
2. ¿Qué ventaja tiene `TrainCourse` como enum frente a strings?
3. ¿Cómo inscribiría a la misma persona en otro curso en una fecha distinta?

**Ejercicio práctico:** impedir dos inscripciones de la misma persona al mismo curso en la misma fecha.

---

### Módulo 19 — Servicio de correo (`notif_`)

**Estudiante:** Nailea (git: `naisoto04`) · **Branch:** `nailea` · **PR:** #33 (`09f4ef3`) · **Commit propio:** `2d9c062`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `NotifCrudActivity.kt:170-224` |
| F2 | 3 | 3 | Cumple | `fullName` con título y remitente |
| F3 | 3 | 3 | Cumple | `:142-168` |
| F4 | 3 | 2 | Cumple parcialmente | Borrado por ID tecleado (`:226-234`) |
| F5 | 3 | 2 | Cumple parcialmente | El ID es la cédula del remitente: un remitente solo puede tener una notificación |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 3 | Cumple parcialmente | Envío posterior a hoy (`:183`) 1; multiselección de destinatarios presente pero **no obligatoria** (`:188-191`) 0,5; CC y CCO sin validar como email 0,5; título y mensaje obligatorios 1 |
| F8 | 4 | 4 | Cumple | |
| B1 | 3 | 3 | Cumple | `Notif : Person` |
| B2 | 2 | 2 | Cumple | |
| B3 | 2 | 2 | Cumple | Destinatarios en Kotlin reflejan las etiquetas heredadas del layout |
| B4 | 2 | 1,5 | Cumple parcialmente | IDs sin prefijo; comentarios en español (`:182`, `:212`) |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **44,5** | | |

**Hallazgos:** N-1 (media): exigir al menos un destinatario y validar CC y CCO. N-2 (baja): `cleanScreen()` antes de `finish()` (`:87`, `:245`) no tiene efecto. N-3 (baja): mezcla `Calendar` (`:111-117`) con `java.time`.

**Resumen:** **nota final 44,5/50**.

**Análisis de uso de IA**
- Indicadores: comentarios en español, mezcla de API antigua y moderna, código redundante (`cleanScreen`). Rasgos de trabajo manual.
- **Porcentaje trazable: no determinable (0 %).**

**Preguntas de defensa**
1. ¿Por qué no es obligatorio seleccionar destinatarios? ¿Tiene sentido un correo sin destinatarios?
2. ¿Qué efecto tiene `cleanScreen()` si después llama a `finish()`?
3. ¿Cómo enviaría el mismo remitente dos notificaciones?

**Ejercicio práctico:** exigir ≥1 destinatario y validar que CC y CCO sean correos válidos (`Patterns.EMAIL_ADDRESS`).

---

### Módulo 20 — Contribution Dashboard (`dash_`)

**Estudiante:** Kristel (git: `KrissUgalde`) · **Branch:** `kristel` · **PR:** #48 (`c218b88`) · **Commit propio:** `368e80f`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `DashCrudActivity.kt:104-153` |
| F2 | 3 | 3 | Cumple | `fullName` con persona, total y periodo |
| F3 | 3 | 3 | Cumple | ID, mes y año bloqueados porque forman la clave (`:93-96`) |
| F4 | 3 | 3 | Cumple | Por `currentId` |
| F5 | 3 | 3 | Cumple | Clave compuesta persona-mes-año (`DashContribution.kt:8`, `DashViewModel.kt:22-26`) |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 3 | Cumple parcialmente | Unicidad persona+mes+año 1; total > 0 1; mes y año válidos 1; **falta el campo "día"** requerido por el escenario 0 |
| F8 | 4 | 4 | Cumple | |
| B1 | 3 | 2,5 | Cumple parcialmente | `DashListAdapter` duplica `ListAdapter` sin agregar nada (`DashListAdapter.kt:8-28`) |
| B2 | 2 | 1,5 | Cumple parcialmente | `private val viewModel = DashViewModel()` (`:33`) evita `ViewModelProvider` |
| B3 | 2 | 2 | Cumple | Sin textos nuevos |
| B4 | 2 | 2 | Cumple | IDs `dash_*` |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **46** | | |

**Resumen:** **nota final 46/50**. La solución del ID compuesto es elegante.

**Análisis de uso de IA**
- Indicadores: comentarios coloquiales en minúscula ("here the position is used directly", "these 3 fields make the id…"). La constante `PHONE_LENGTH` es buena práctica. No hay rasgos concluyentes.
- **Porcentaje trazable: no determinable (0 %).**

**Preguntas de defensa**
1. ¿Por qué el ID se construye como `persona-mes-año`? ¿Qué pasaría si permitiera editar el mes?
2. ¿Dónde está el campo "día" que pide el escenario?
3. ¿Qué diferencia hay entre `DashViewModel()` y `by viewModels()`?

**Ejercicio práctico:** agregar el día con validación de fecha real (por ejemplo, rechazar el 31/02).

---

### Módulo 21 — Seguros médicos (`payen_`)

**Estudiante:** Allen (git: `AllenVC`) · **Branch:** `allen` · **PR:** #28 (`8959ead`) · **Commit propio:** `ce46346`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `PayenCrudActivity.kt:124-186` |
| F2 | 3 | 3 | Cumple | |
| F3 | 3 | 3 | Cumple | `:102-122` |
| F4 | 3 | 2 | Cumple parcialmente | Borrado por código tecleado (`:188-196`) |
| F5 | 3 | 3 | Cumple | Código de solicitud único; varias solicitudes por persona con coherencia de datos (`:156-161`) |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 3 | Cumple parcialmente | Reembolso del 80 % en vivo 1; multiselección de medicamentos 1; varias solicitudes por persona 1; **fechas y montos sin validar**: una fecha inválida se reemplaza en silencio por `now()` (`:136-137`) y se aceptan montos negativos 0 |
| F8 | 4 | 4 | Cumple | |
| B1 | 3 | 2 | Cumple parcialmente | Entidad `PayenClaim` declarada en el archivo del ViewModel (`PayenViewModel.kt:45-71`); constantes `MEDICINE_*` sin usar (`:67-69`) |
| B2 | 2 | 2 | Cumple | |
| B3 | 2 | 0,5 | Cumple parcialmente | Toast nuevo en español (`:159`); se conserva el literal heredado (`:132`); nuevo hint "Codigo de Solicitud" |
| B4 | 2 | 1,5 | Cumple parcialmente | Solo `payen_txtClaimId` tiene prefijo; KDoc en español |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **43** | | |

**Hallazgos:** P-1 (media, F7): validar el formato de fecha (sin fallback silencioso), montos ≥ 0 y que la solicitud no sea anterior a la cita. P-2 (baja): la variable `reimbursement` (`:144`) no se usa y repite el número mágico `0.80` en lugar de `REIMBURSEMENT_RATE`.

**Resumen:** **nota final 43/50**.

**Análisis de uso de IA**
- Indicadores: KDoc en español, constantes declaradas y luego no usadas, código muerto. Son rasgos de refactor manual incompleto.
- **Porcentaje trazable: no determinable (0 %).**

**Preguntas de defensa**
1. ¿Por qué `PayenClaim` está en `PayenViewModel.kt`? ¿Dónde debería estar?
2. ¿Qué sucede si escribe "abc" en la fecha de la cita?
3. ¿Para qué sirve `getPersonById(id, claimId)`?
4. ¿Por qué no usa las constantes `MEDICINE_*`?

**Ejercicio práctico:** mover la entidad a `domain/model`, usar las constantes y validar que la fecha de solicitud sea igual o posterior a la de la cita.

---

### Módulo 22 — Campañas de marketing (`mark_`)

**Estudiante:** Diana (git: `Diana130711` / `Diana Gomez`) · **Branch:** `diana` · **PR:** #36 (`78ac15e`) · **Commit propio:** `69aaf2c`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `MarkCrudActivity.kt:129-187` |
| F2 | 3 | 3 | Cumple | `fullName` = código y nombre |
| F3 | 3 | 3 | Cumple | ID y código bloqueados (`:108-117`) |
| F4 | 3 | 3 | Cumple | Por `currentId` y verifica la existencia (`:189-200`) |
| F5 | 3 | 2 | Cumple parcialmente | El ID es la cédula del responsable y se combina con un código único (`:176`): **un responsable no puede tener dos campañas** |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 4 | Cumple | Presupuesto > 0 1; canal permitido 1; inicio ≤ fin 1; lista de provincias y obligatorios 1 |
| F8 | 4 | 4 | Cumple | |
| B1 | 3 | 3 | Cumple | `MarkCampaign : Person` |
| B2 | 2 | 1,5 | Cumple parcialmente | `private val markViewModel = MarkViewModel()` (`:39`) |
| B3 | 2 | 2 | Cumple | **Layout sin literales** |
| B4 | 2 | 2 | Cumple | IDs `mark_*` |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **46,5** | | |

**Hallazgos:** M-1 (media, F5): usar el código de campaña como ID. M-2 (observación): sin hints, los campos del formulario no tienen etiqueta. **Fortaleza:** documentó la mala práctica de `MemoryDataManager` (no singleton) sin modificar el archivo (`mark_docs/readmeDiana.md:63`), como exigía la consigna.

**Resumen:** **nota final 46,5/50**.

**Análisis de uso de IA**
- Indicadores: documentación propia y precisa de un defecto del proyecto base, lo que demuestra comprensión. No hay rasgos concluyentes.
- **Porcentaje trazable: no determinable (0 %).**

**Preguntas de defensa**
1. Explique por qué `MemoryDataManager()` en cada pantalla rompe el CRUD y cómo lo resolvió.
2. ¿Puede el mismo responsable dirigir dos campañas? ¿Por qué no?
3. ¿Por qué permite inicio igual a fin?

**Ejercicio práctico:** usar `code` como ID y permitir varias campañas por responsable.

---

### Módulo 23 — Pólizas empresariales (`ens_`)

**Estudiante:** Jimena (git: `jimena2134` / `Jimena Acosta Araya`) · **Branch:** `jimena` · **PR:** #35 (`ea81165`) · **Commit propio:** `c58394f`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `EnsCrudActivity.kt:207-284` y validación en VM |
| F2 | 3 | 3 | Cumple | |
| F3 | 3 | 3 | Cumple | Número de póliza bloqueado (`:177-178`) |
| F4 | 3 | 3 | Cumple | Por `currentId` (`:286-313`) |
| F5 | 3 | 3 | Cumple | Póliza única sin distinguir mayúsculas (`ens_InsuranceViewModel.kt:39-48`) |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 4 | Cumple | Póliza única 1; vencimiento posterior al inicio (`:130`) 1; empresa y tipo desde listas 1; prima > 0 y obligatorios 1 |
| F8 | 4 | 4 | Cumple | `ViewModelProvider` |
| B1 | 3 | 2,5 | Cumple parcialmente | Fechas guardadas como `String` (`ens_InsurancePolicy.kt:8-9`) y parseadas con `SimpleDateFormat` en lugar de `java.time` |
| B2 | 2 | 2 | Cumple | |
| B3 | 2 | 1,5 | Cumple parcialmente | Layout reescrito con nuevos literales (en inglés) |
| B4 | 2 | 1,5 | Cumple parcialmente | IDs sin prefijo (`txtPolicyNum`, `spnCompany`) aunque reescribió el layout |
| B5 | 1 | 1 | Cumple | |
| **Total** | **50** | **46,5** | | |

**Hallazgos:** E-1 (baja): el chequeo `it !== current` en `updatePolicy` (`:63-68`) es redundante, porque el ID es inmutable. E-2 (baja): se eliminó `enableEdgeToEdge` de la plantilla (`EnsListActivity`). E-3: `Evidencias/error.md` documenta errores y soluciones.

**Resumen:** **nota final 46,5/50**.

**Análisis de uso de IA**
- Indicadores: estilo vertical, línea en blanco inicial y enum `SaveResult`, **la misma huella que `bid_`**. El chequeo redundante `!==` es típico de código generado "por si acaso", pero también de inexperiencia.
- **Porcentaje trazable: no determinable (0 %).** Conviene contrastar en la defensa con `bid_`.

**Preguntas de defensa**
1. ¿Puede `updatePolicy` llegar a devolver `DUPLICATE`? Explique `it !== current`.
2. ¿Por qué guardó las fechas como `String` y usó `SimpleDateFormat`?
3. ¿Por qué eliminó `enableEdgeToEdge` del listado?

**Ejercicio práctico:** convertir las fechas a `LocalDate` con `util.parseStringToDateModern`.

---

### Módulo 24 — Autonomía de vehículos (`veh_`)

**Estudiante:** Saray (git: `saCastillo1` / `Saray Castillo`) · **Branch:** `saray` · **PR:** #42 (`5233632`) · **Commits propios:** `5bf3ac6`, `0ff4be3`, `d8f1e11`, `05d171b`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 3 | Cumple | `VehCrudActivity.kt:110-177` |
| F2 | 3 | 3 | Cumple | |
| F3 | 3 | 3 | Cumple | `:89-108` |
| F4 | 3 | 2 | Cumple parcialmente | **El botón `veh_btnDelete` existe en el layout pero no tiene listener** (`:85-86`); solo funciona *Delete* del menú |
| F5 | 3 | 2 | Cumple parcialmente | El ID es la cédula del propietario (`:166`): un propietario solo puede registrar una carga |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 4 | Cumple | Autonomía > 0 1; porcentaje final ≤ 100 1; listas de marca y tipo (Sedan/Cargo/SUV/Van) 1; obligatorios y fecha automática 1 |
| F8 | 4 | 4 | Cumple | |
| B1 | 3 | 3 | Cumple | `VehCharge : Person` |
| B2 | 2 | 2 | Cumple | |
| B3 | 2 | 1 | Cumple parcialmente | Toast nuevo en español (`:139`); conserva tres literales heredados (`:128`, `:133`, `:142`) |
| B4 | 2 | 2 | Cumple | IDs `veh_*` |
| B5 | 1 | 1 | Cumple | El cambio a `ListAdapter.kt` en su rama no llegó a `development` |
| **Total** | **50** | **45** | | |

**Hallazgos**
- V-1 (media, F4): conectar `veh_btnDelete`.
- V-2 (media, observación): la validación "final > inicial" (`:138-141`) está anidada dentro del `if` de fuera de rango, así que **nunca se ejecuta con valores válidos**. Es código inalcanzable para el caso normal.
- **Fortaleza:** detectó y corrigió por su cuenta el defecto de la base en `ListAdapter` (`d8f1e11`), lo que muestra capacidad de depuración.

**Resumen:** **nota final 45/50**.

**Análisis de uso de IA**
- Proceso: 4 commits pequeños en español con evolución lógica (modelo → CRUD → corrección del adaptador → validaciones).
- Indicadores: el error lógico de anidamiento y los mensajes en español son rasgos de trabajo manual.
- **Porcentaje trazable: no determinable (0 %).** La evidencia de proceso favorece autoría propia.

**Preguntas de defensa**
1. ¿Cómo encontró el error de `items[position - 1]` en `ListAdapter`?
2. Con inicial = 80 y final = 20, ¿qué mensaje aparece? ¿Por qué?
3. ¿Por qué el botón *Eliminar* no hace nada?
4. ¿Cómo registraría dos cargas del mismo vehículo?

**Ejercicio práctico:** sacar la validación final > inicial del bloque anidado y conectar el botón *Eliminar*.

---

### Módulo 25 — Órdenes de producción (`prod_`)

**Estudiante:** Jordan (git: `albdrag`) · **Branch asignado:** `jordan` · **Branch real:** `Jordan` · **PR:** **ninguno fusionado a `development`** · **Commit evaluado:** `e7bac47`
**Archivos:** `ProdOrder.kt`, `ProdViewModel.kt`, `ProdCrudActivity.kt`, `ProdListActivity.kt`, `README.md`, `.artifacts/75992e73-15b5-4e8b-a981-000c6e721d46/scratch/pr_description.md`

| Indicador | Máx | Obt | Estado | Evidencia |
|---|---:|---:|---|---|
| E1 | 5 | 5 | Cumple | BUILD SUCCESSFUL en `Jordan@e7bac47` |
| E2 | 5 | 5 | Cumple | Por instrucción |
| E3 | 5 | 3 | Cumple parcialmente | Por instrucción |
| F1 | 3 | 2 | Cumple parcialmente | El formulario pide los datos del encargado (nombre, teléfono, email…), pero `ProdOrder` no los guarda y se pierden |
| F2 | 3 | 3 | Cumple | `fullName` = "Order #… - Company: …" |
| F3 | 3 | 3 | Cumple | `ProdCrudActivity.kt:85-98` |
| F4 | 3 | 2 | Cumple parcialmente | Borrado por ID tecleado (`:159-167`) |
| F5 | 3 | 2 | Cumple parcialmente | Duplicado solo por `txtId` (`:145-149`). El **número de orden puede repetirse**, aunque la descripción del PR afirma "by ID/order number" |
| F6 | 2 | 2 | Cumple | |
| F7 | 4 | 3,5 | Cumple parcialmente | Cantidad > 0 1; entrega posterior al inicio 1; multiselección de productos, lista de empresas y cantidad única 1; fechas inválidas reemplazadas en silencio (`:115-116`) 0,5 |
| F8 | 4 | 4 | Cumple | |
| B1 | 3 | 2,5 | Cumple parcialmente | `ProdOrder : Identifier`, pero el formulario y la entidad no coinciden |
| B2 | 2 | 2 | Cumple | |
| B3 | 2 | 1,5 | Cumple parcialmente | Toasts nuevos literales en inglés (`:106`, `:111`, `:119`, `:129`) |
| B4 | 2 | 1,5 | Cumple parcialmente | IDs sin prefijo |
| B5 | 1 | 1 | Cumple | El commit no toca archivos restringidos |
| **Total** | **50** | **43** | | |

**Hallazgos:** J-1 (media, F1/B1): agregar la persona responsable a `ProdOrder` (composición con `Person`) o quitar esos campos del formulario. J-2 (media, F5): validar que el número de orden sea único. J-3 (alta, Git, fuera de los 50 puntos): no existe un PR hacia `development`, lo que incumple la instrucción 4. Además modificó el `README.md` raíz, que es compartido.

**Resumen:** **nota final 43/50** (sobre la rama `Jordan`; queda a criterio del docente si se aplica por no integrar el trabajo).

**Análisis de uso de IA (con trazabilidad verificable)**
- **Evidencia verificable:** el commit `e7bac47` incluye `.artifacts/75992e73-15b5-4e8b-a981-000c6e721d46/scratch/pr_description.md` (40 líneas). Es un **directorio de trabajo con UUID típico de un agente de IA de programación**. El texto contiene frases de salida de herramienta ("`app:assembleDebug` completed with status `success=true`") y plantillas sin completar ("*(Attach screenshots here …)*").
- **Inconsistencia que lo respalda:** el documento afirma "Checked for existing records by ID/order number", pero el código solo verifica el ID (`:145-149`).
- **Porcentaje con trazabilidad verificable:** al menos **40 de 153 líneas añadidas en el commit (≈ 26 %)** corresponden a un artefacto generado por un agente. **La autoría de las 113 líneas restantes (código y README) no se puede determinar** a partir del código.
- Según la política acordada, **no se aplica deducción** en la nota de 50 por este hallazgo. Se recomienda una defensa técnica prioritaria.

**Preguntas de defensa**
1. ¿Qué herramienta generó la carpeta `.artifacts/…/scratch/`? ¿Qué partes del módulo produjo esa herramienta?
2. Su descripción dice que valida duplicados "by ID/order number". Muestre dónde se valida el número de orden.
3. ¿Dónde se guardan el nombre y el email del encargado que se capturan en el formulario?
4. ¿Por qué no abrió el PR hacia `development`?
5. ¿Qué ocurre si escribe una fecha de inicio inválida?

**Ejercicio práctico:** en vivo y sin asistencia, validar la unicidad de `orderNumber` y agregar la persona responsable a `ProdOrder`.

---

### Módulo 26 — Calidad del agua (`wat_`)

**Estudiante:** *No asignado* · **Branch:** *Pendiente de asignación*

No es evaluable: no hay estudiante asignado ni entrega. El módulo sigue en el estado de la plantilla (`WatCrudActivity.kt:77`, `:134-151` comentados; `WatListActivity.kt:42` `emptyList()`). No recibe puntaje.

---

## 3. Matriz consolidada (sobre 50)

| N.º | Prefijo | Estudiante / branch | PR | E (15) | F (25) | B (10) | **Total** | Hallazgo principal | IA trazable |
|---:|---|---|---|---:|---:|---:|---:|---|---|
| 1 | `app_` | Pablo Agüero / `pablo-aguero` | #29 | 13 | 25 | 10 | **48** | Sin defectos relevantes | No determinable |
| 2 | `vac_` | Carlos / `Caguirret` | #39 | 13 | 21 | 9,5 | **43,5** | `save()` devuelve `false`; edición sin ID | No determinable |
| 3 | `lic_` | José Andrés / *(inexistente)* | — | 8 | 0 | 0 | **8*** | Sin entrega | N/A |
| 4 | `med_` | Luis Blandón / `luis-blandon` | #45 | 13 | 24 | 9,5 | **46,5** | Borrado por ID tecleado | No determinable |
| 5 | `cli_` | C. Bonilla / `c-bonilla` | #27 | 13 | 23 | 9 | **45** | Regex de cédula jurídica laxa | No determinable |
| 6 | `fli_` | B. Conejo / `b-conejo` | #26 | 13 | 21,5 | 8,5 | **43** | Delete comentado con falso éxito | No determinable |
| 7 | `rent_` | Yordi / `yordi` | #40 | 13 | 25 | 8,5 | **46,5** | Mensajes literales en inglés | No determinable |
| 8 | `eve_` | Isaac / `isaac` | #34 | 13 | 21 | 2,5 | **36,5** | Sin ViewModel, sin `MemoryManager`, sin `Identifier` | No determinable |
| 9 | `pha_` | Jeremy / `JeremyDlg` | #49 | 13 | 23,5 | 9,5 | **46** | Borrado por ID tecleado | No determinable |
| 10 | `recru_` | Mario / `mario` | #32 | 13 | 25 | 10 | **48** | Sin defectos relevantes | No determinable |
| 11 | `bid_` | Krystal / `krystal` | #47 | 13 | 25 | 9,5 | **47,5** | IDs sin prefijo | No determinable |
| 12 | `sin_` | Esmeralda / `esmeralda` | #41 | 13 | 22 | 9 | **44** | Una transferencia por persona | No determinable |
| 13 | `pay_` | Sharon / `sharon` | #31 | 13 | 24 | 9 | **46** | `object` como ViewModel | No determinable |
| 14 | `inv_` | Bryan / `bryan` | #38 | 13 | 25 | 10 | **48** | Formulario sin etiquetas (obs.) | No determinable |
| 15 | `ship_` | María / `maria` | #37 | 13 | 25 | 9,5 | **47,5** | IDs sin prefijo | No determinable |
| 16 | `lib_` | F. Quirós / `f-quiros` | #44 | 13 | 24,5 | 9 | **46,5** | Literales nuevos en el layout | No determinable |
| 17 | `exch_` | Yul Reyes / `yul-reyes` | #30 | 13 | 23 | 9,5 | **45,5** | Cálculo ignora la dirección del cambio | No determinable |
| 18 | `train_` | JP Ríos / `jp-rios` | #43 | 13 | 24,5 | 9,5 | **47** | Email sin validar | No determinable |
| 19 | `notif_` | Nailea / `nailea` | #33 | 13 | 22 | 9,5 | **44,5** | Destinatarios no obligatorios | No determinable |
| 20 | `dash_` | Kristel / `kristel` | #48 | 13 | 24 | 9 | **46** | Falta el campo "día" | No determinable |
| 21 | `payen_` | Allen / `allen` | #28 | 13 | 23 | 7 | **43** | Fechas y montos sin validar; literales en español | No determinable |
| 22 | `mark_` | Diana / `diana` | #36 | 13 | 24 | 9,5 | **46,5** | Un responsable = una campaña | No determinable |
| 23 | `ens_` | Jimena / `jimena` | #35 | 13 | 25 | 8,5 | **46,5** | Fechas como `String` | No determinable |
| 24 | `veh_` | Saray / `saray` | #42 | 13 | 23 | 9 | **45** | Botón *Eliminar* sin listener | No determinable |
| 25 | `prod_` | Jordan / `Jordan` | *sin PR* | 13 | 21,5 | 8,5 | **43** | Datos del encargado se pierden; sin PR | **≥ 26 % de líneas del commit (artefacto de agente)** |
| 26 | `wat_` | *No asignado* | — | — | — | — | **N/A** | Sin asignación | N/A |

\* `lic_`: los 8 puntos provienen solo de E2 y E3, asignados por instrucción. Se recomienda confirmar 0/50 por falta de entrega.

**Estadística (24 módulos entregados, excluye `lic_` y `wat_`):** promedio **45,4/50** (suma 1089,5 / 24), máximo 48 (`app_`, `recru_`, `inv_`) y mínimo 36,5 (`eve_`).

---

## 4. Análisis de autoría y comprensión (separado de la nota de 50)

### 4.1 Conclusión general sobre el uso de IA

- **Porcentaje de uso de IA detectado:** **no determinable de forma confiable a partir del código** en 23 de 24 entregas.
- **Única evidencia trazable:** `prod_` (Jordan), con un artefacto de agente versionado en el commit (≥ 40/153 líneas, ≈ 26 %).
- **Porcentaje declarado:** ningún estudiante incluyó en el repositorio una declaración de uso de herramientas de IA. Si la institución la exige, debe solicitarse.
- **No se aplicaron deducciones** en la calificación de 50 puntos por sospechas de asistencia.

### 4.2 Indicadores compatibles con asistencia (no son prueba)

| Indicador | Módulos | Explicación alternativa |
|---|---|---|
| Línea en blanco inicial y formato vertical idéntico en varios estudiantes | `bid_`, `ens_`, `pay_` (`PayViewModel.kt`) | Mismo editor o formateador, código compartido entre compañeros o una misma herramienta |
| Técnicas por encima de la plantilla (`ResolverStyle.STRICT`, `onSaveInstanceState`, `BigDecimal`, enums de resultado) | `inv_`, `recru_`, `ens_`, `pay_` | Conocimiento previo o documentación oficial |
| Muchas líneas en un único commit | `inv_` (923), `recru_` (310), `ens_` (528), `eve_` (commit raíz) | Trabajo local acumulado y subido al final |
| Comentarios que citan la consigna ("as required by exam guidelines") | `cli_` | Disciplina documental del estudiante |
| Artefacto de agente en el commit | `prod_` | Ninguna razonable: es evidencia directa del uso de una herramienta |

### 4.3 Evidencia de proceso que favorece autoría propia

Commits incrementales y coherentes en `med_` (5) y `veh_` (4). Debugging documentado con capturas en `pay_`, `vac_`, `med_` y `ens_`; además `app_` (`debugging.txt`), `pha_` (`Errores-Jeremy.md`) y `mark_` (análisis correcto de `MemoryDataManager`). Corrección autónoma del defecto de la base en `veh_`.

### 4.4 Rúbrica complementaria de comprensión (100 pts)

Se aplica **solo después** de la defensa técnica con las preguntas y ejercicios de cada módulo: arquitectura 20, CRUD 25, validaciones 20, modificación autónoma 25 y debugging 10. **Prioridad sugerida de defensa:** `prod_`, `inv_`, `eve_`, `bid_` y `ens_` (huella compartida), luego `cli_` y `recru_`.

---

## 5. Acciones prioritarias recomendadas

1. **Críticas:** `fli_` (borrado comentado con falso éxito), `vac_` (`save()` devuelve `false`; edición sin ID), `eve_` (migrar a MVVM con `MemoryDataManager` e `Identifier`).
2. **Altas:** `exch_` (cálculo según la dirección del cambio), `prod_` (integrar mediante PR y unicidad del número de orden), `lic_` (confirmar la falta de entrega).
3. **Transversal:** corregir el patrón de borrado por ID tecleado heredado de la plantilla (`med_`, `cli_`, `pha_`, `sin_`, `pay_`, `notif_`, `payen_`, `eve_`, `prod_`).
4. **Proyecto base (docente):** convertir `MemoryDataManager` en `object` o documentar el patrón de instancia compartida, y agregar recursos `string` de etiquetas para que los formularios no queden sin labels (`inv_`, `mark_`).
