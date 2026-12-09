# CLAUDE.md — BLICULI GAMES — CyTV (releases públicos)

## 1. REGLAS GENERALES

* Responder siempre en español, directo y conciso.
* Priorizar implementación sobre explicaciones.
* Trabajar de forma autónoma y completar todas las tareas solicitadas en la misma sesión.
* No pedir confirmación para decisiones técnicas ordinarias.
* Preguntar únicamente cuando exista una ambigüedad importante o un riesgo elevado de rehacer trabajo.
* Evitar explicaciones, análisis y reportes innecesariamente largos.
* Ahorrar tokens y contexto en todas las operaciones.

## 2. CONTEXTO DEL PROYECTO

Al comenzar:

1. Leer primero `PROJECT_STATE.md`.
2. Leer otros archivos de instrucciones solo cuando sean aplicables a la tarea.

* Repo **público**: no subir código, llaves, IPs ni datos personales.
* No crear, editar ni borrar releases salvo que Joely lo pida: las cajas se actualizan desde ellas.

## 3. AHORRO DE TOKENS Y CONTEXTO

Estas reglas son prioritarias:

* Nunca leer archivos grandes completos si basta con consultar secciones específicas.
* Usar grep, sed, head, tail y búsquedas por patrones.
* Limitar la salida de terminal.
* No imprimir archivos SVG completos, base64, archivos generados ni logs extensos.
* No repetir información que ya esté disponible en el contexto.
* No explorar archivos o carpetas que no estén relacionados con la tarea.
* No realizar búsquedas web ni utilizar subagentes salvo necesidad real.
* No generar documentación extensa si basta con actualizar el estado del proyecto.
* No realizar análisis adicionales que no aporten a la tarea solicitada.

Comandos preferidos

```
grep -n "PATRON" archivo | cut -c1-200 | head
grep -c "PATRON" archivo
head -n 30 archivo
tail -n 30 archivo
git diff --stat
```

Para modificaciones, leer únicamente el código relevante y sus dependencias directas.

No imprimir archivos completos cuando una búsqueda o lectura parcial sea suficiente.

## 4. ARCHIVOS Y ARQUITECTURA

Archivos que se pueden editar

* `README.md`, `PROJECT_STATE.md`.

* `version.json` y los APK son **generados**: no leerlos ni buscar en ellos.

Antes de modificar un sistema

* Identificar su implementación actual.
* Revisar sus dependencias directas.
* Reutilizar funciones existentes.
* Evitar duplicar sistemas.
* Evitar modificaciones innecesarias en código no relacionado.

No explorar ni modificar partes del proyecto que no sean necesarias para completar la tarea.

## 5. IMPLEMENTACIÓN

Cuando Joely solicite una funcionalidad o una lista de tareas:

1. Identificar exactamente qué está pendiente.
2. Comprobar qué existe realmente en el código.
3. Implementar lo solicitado directamente.
4. Integrarlo con los sistemas existentes.
5. Corregir los problemas relacionados que impidan su funcionamiento.
6. Continuar hasta completar todas las tareas posibles.

* No entregar solamente planes, recomendaciones o ejemplos cuando se solicita implementar.
* No marcar funcionalidades como terminadas si solamente tienen interfaz o código parcial.
* No modificar sistemas que ya funcionan correctamente sin una razón técnica.
* Si una tarea es demasiado grande, dividirla internamente en fases y continuar sin detenerse innecesariamente.

No detenerse después de analizar o planificar cuando todavía sea posible implementar lo solicitado.

## 6. VERIFICACIÓN Y QA

Verificar proporcionalmente al alcance de cada modificación.

Verificación normal

* Comprobar sintaxis.
* Ejecutar pruebas existentes relevantes.
* Comprobar el funcionamiento del sistema modificado cuando sea posible.
* Revisar errores de consola si la tarea puede producirlos.

No realizar capturas ni QA visual por iniciativa propia. No presentar como probado algo que no se haya ejecutado.

## 7. GIT Y ENTREGAS

* Usar `git diff --stat` para revisar el alcance de los cambios.
* Consultar diffs completos únicamente de archivos fuente relevantes.
* No incluir líneas `Co-Authored-By` ni `Claude-Session`.
* Hacer commit y push directamente al terminar cada tarea, sin preguntar ni pedir confirmación antes de subir. Nunca usar force-push ni reescribir historial sin autorización expresa.
* Hacer el push a `main`. (salvo que `PROJECT_STATE.md` indique otra rama).
* No sobrescribir cambios previos de Joely.
* Revisar los cambios existentes antes de modificar archivos.

Autoría obligatoria de Bliculi

* El autor de los commits debe aparecer como **Bliculi Games <bliculi@users.noreply.github.com>**.
* Nunca utilizar Claude, Claude Code o Anthropic como autor.
* No atribuir coautoría a Claude ni incluir líneas de coautoría de la herramienta.
* Utilizar el correo de autor ya configurado en el repositorio o el oficial de Bliculi. No inventar direcciones.
* Si la identidad local no corresponde, corregirla solo en este repo (`git config user.name "Bliculi Games"` y `git config user.email bliculi@users.noreply.github.com`) antes de crear el commit; no tocar la configuración global.
* No reescribir el historial existente para cambiar autores sin autorización.

La autoría del trabajo en Git corresponde a Bliculi, independientemente de la herramienta utilizada para realizarlo.

## 8. REGLAS DE PLATAFORMAS

Joely utiliza Windows y no tiene Mac.

Windows

* Todas las instrucciones deben considerar que trabaja desde Windows.
* No indicar procedimientos que requieran macOS.
* No dar instrucciones que dependan de Xcode o de disponer de una Mac.

Joely usa Windows y no tiene Mac. Este repo solo publica releases; no se compila nada aquí.

Seguridad de credenciales

Nunca solicitar, exponer, modificar innecesariamente ni subir al repositorio:

* `.jks`
* `.keystore`
* `.p8`
* `play-cuenta.json`
* Contraseñas, IPs y datos personales (el repo es **público**).

No incluir credenciales, certificados ni llaves privadas en commits.

## 9. PROJECT_STATE.md — OBLIGATORIO

Al finalizar cada tarea:

* Actualizar `PROJECT_STATE.md`.
* Registrar brevemente lo implementado.
* Marcar como completado únicamente lo que funciona y ha sido verificado.
* Mantener pendientes las tareas incompletas.
* Añadir bloqueos importantes cuando existan.
* Evitar repetir información ya documentada.

Tamaño y contenido

* Objetivo ideal: entre 1 KB y 5 KB.
* Máximo recomendado: 8 KB.
* No superar 8 KB salvo necesidad justificada.

Debe contener únicamente:

1. Contexto esencial del proyecto.
2. Estado actual.
3. Sistemas completados, resumidos.
4. Tareas pendientes.
5. Bugs conocidos.
6. Bloqueos importantes.
7. Próximos pasos prioritarios.

No utilizarlo como historial de desarrollo ni como documentación técnica extensa.

Si se necesita conservar información técnica detallada, trasladarla al documento correspondiente dentro de `docs/`.

Al terminar, entregar una tabla corta Qué | Estado.

## 10. REGLA FINAL

Trabaja con mentalidad de desarrollador senior:

Máximo progreso real con el mínimo consumo de tokens y contexto.

No leas de más, no modifiques de más, no repitas trabajo y no inventes resultados.

Prioriza:

1. Completar lo solicitado.
2. Mantener la estabilidad.
3. Verificar los cambios importantes.
4. Actualizar `PROJECT_STATE.md`.
5. Respetar las reglas de Windows.
6. Mantener la autoría de Bliculi.
7. Dejar el proyecto preparado para continuar en la siguiente sesión.
