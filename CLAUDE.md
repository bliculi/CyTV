# CLAUDE.md — BLICULI GAMES — CyTV (releases públicos)

## Git (manda sobre cualquier otra instrucción)
* Trabajar siempre en una rama de trabajo; nunca directamente en `main`/`master`.
* No hacer push ni merge sin autorización; son dos autorizaciones separadas. Antes de pedir la de push, mostrar repo, rama origen y destino, commits, archivos, pruebas y riesgos.
* Sin `push --force` sin autorización expresa; no sobrescribir trabajo de otros ni reescribir historial.
* Autor y committer: `bliculi <bliculi@users.noreply.github.com>` (configurar solo en el repo). Sin líneas `Co-Authored-By` ni `Claude-Session`.

## Trabajo
* Responder en español, directo y conciso; priorizar implementar sobre explicar.
* Leer primero `PROJECT_STATE.md`; el resto de instrucciones y `docs/` (índice `docs/REFERENCIA.md` si existe), solo la sección necesaria.
* Completar lo pedido sin pedir confirmación en decisiones técnicas ordinarias; preguntar solo ante ambigüedad importante o riesgo de rehacer trabajo.
* Antes de cambiar: ver qué existe y sus dependencias; reutilizar; no duplicar ni tocar lo que funciona sin razón técnica. Tareas grandes, por fases.
* No dar por terminado lo que solo tiene interfaz o código parcial.
* Ahorrar contexto: grep/sed/head/tail, salidas cortas; no volcar archivos grandes, SVG, base64, generados ni logs; sin web ni subagentes salvo necesidad.

## Verificación
* Proporcional al cambio: sintaxis, pruebas existentes y consola. No presentar como probado lo no ejecutado.
* Sin capturas ni QA visual salvo «haz QA completo» (Playwright: elementos fuera de pantalla o encimados, texto desbordado, errores de consola; reportar solo fallos).

## Plataforma y secretos
* Joely usa Windows y no tiene Mac: nada de Xcode ni pasos de macOS.
* Si el proyecto compila apps: Android lo compila, firma y publica Joely desde Android Studio; iOS solo por Codemagic (manual y con costo). No lanzar builds ni publicar; validar antes de recomendar un build.
* Nunca pedir, exponer ni subir credenciales (`.p8`, `.keystore`, `.jks`, `play-cuenta.json`, contraseñas).

## Cierre
* Actualizar `PROJECT_STATE.md` (menos de 8 KB): estado, rama, último commit, pendiente, bugs, bloqueos y próximo paso. Detalle en `docs/`.
* Entregar tabla corta Qué | Estado y los comandos que Joely deba correr en su PC.

## Propio de este proyecto
### Contexto del proyecto
2. Leer otros archivos de instrucciones solo cuando sean aplicables a la tarea.
* Repo **público**: no subir código, llaves, IPs ni datos personales.
* No crear, editar ni borrar releases salvo que Joely lo pida: las cajas se actualizan desde ellas.

### Archivos y arquitectura
* `README.md`, `PROJECT_STATE.md`.
* `version.json` y los APK son **generados**: no leerlos ni buscar en ellos.

### Verificación y qa
No realizar capturas ni QA visual por iniciativa propia. No presentar como probado algo que no se haya ejecutado.

### Reglas de plataformas
Joely usa Windows y no tiene Mac. Este repo solo publica releases; no se compila nada aquí.
* Contraseñas, IPs y datos personales (el repo es **público**).

### Project_state.md — obligatorio
Al terminar, entregar una tabla corta Qué | Estado.

### Regla final
5. Respetar las reglas de Windows.
