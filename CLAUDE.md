# Reglas de trabajo (CyTV, releases)

- Lee solo `PROJECT_STATE.md` primero.
- Repo **público**: no subir código, llaves, IPs ni datos personales.
- No crear, editar ni borrar releases salvo que Joely lo pida: las cajas se actualizan desde ellas.
- Salidas cortas. Sin subagentes, capturas ni búsquedas web salvo que sea necesario.
- Se edita `README.md`. `version.json` y los APK son **generados**: no leerlos ni buscar en ellos.
- Búsquedas cortadas: `grep -n PATRÓN archivo | cut -c1-200 | head`.
- Usa `git diff --stat`; diff completo solo de archivos concretos.
- `docs/REFERENCIA.md` (si existe): leer solo la sección necesaria.
- Responder en español, directo, con tablas.
- Git: autor de los commits **Bliculi Games <bliculi@users.noreply.github.com>**; nunca Claude, Claude Code ni Anthropic como autor, y **sin** líneas `Co-Authored-By` ni `Claude-Session`. Si la identidad local no coincide, corrígela solo en este repo. Commit y push a `main` solo como parte de la tarea pedida.
- Joely usa Windows (sin Mac). Nunca pedir ni subir llaves (`.jks`, `.keystore`), contraseñas ni credenciales.
- Mantener `PROJECT_STATE.md` bajo 8 KB.
