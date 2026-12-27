# Instrucciones para agentes

<!-- grow-ubuntu-faceid:start -->
## Pruebas, builds y producción (Grow, 2026-12-27)

**Pruebas y builds: en Ubuntu, no en la Mac** (la Mac colapsa). Manda sobre cualquier otro texto del repo sobre dónde probar.
- Usa los comandos normales: `bun`, `pnpm`, `npm` (test, check, verify, typecheck, lint, build, e2e), `go test|vet`, `flutter test|analyze`. En la Mac de Grow se envían solos a Ubuntu, con los cambios sin commit incluidos.
- No esquives el desvío: nada de `npx`, `bunx`, `vitest`/`jest`/`tsc` sueltos ni rutas absolutas al binario. Usa el script del proyecto o `pnpm exec …`.
- Lo que no pasa por esos comandos (scripts propios, `pytest`): `~/GIT/GROW/INTERNAL/arquitectura/ops/remoto.sh run --repo . --commit <sha> -- <comando>`.
- Quedan en la Mac, de a una tarea pesada: Swift/Xcode, Android/Gradle, iPhone, los archivos que deja un build, publicar o desplegar. `cardumen verify` se lanza en la Mac y sus pruebas van a Ubuntu. Para forzar la Mac: `GROW_LOCAL=1`. Si Ubuntu está apagado, el desvío vuelve solo a la Mac.
- «En local» significa tu árbol local verificado así, no el procesador de la Mac.
- AWS como máquina de pruebas (`GROW_BUILDER=aws`) solo con permiso de devops.

**Producción**
- Solo por el proceso oficial y con el sí del responsable para esa versión; un sí anterior no vale.
- El sí se pide con Face ID desde la app (`cardumen approval review`), con evidencia propia de esa versión: al menos 3 capturas con título, un video del flujo y un diagrama. Vale 24 h. Si la CLI no puede pedirlo aquí, dilo y pide el sí directo; no simules la aprobación.
- **Este repo todavía no tiene la compuerta Face ID en su despliegue** (comprobado el 2026-12-27): nada lo bloquea solo, así que respétalo tú.
- Cómo se publica hoy: este repo no tiene despliegue automatizado. No publiques ni distribuyas nada (web, tienda, paquete, servidor) sin ese sí. En KidsFin, migraciones y despliegues necesitan el sí directo de Miguel en cada corrida.
<!-- grow-ubuntu-faceid:end -->
