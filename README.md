# Alternativas gratuitas a Claude Code

Infraestructura Docker para probar, en tu propia máquina, las alternativas gratuitas a
Claude Code que se documentan en
[esta página](https://pablopedernera0.github.io/alternativas-claude-code/index.html).
Todo lo de acá se probó de verdad antes de publicarse — no es solo lo que dice la
documentación de cada herramienta.

## Qué incluye

- **`ollama`** — servidor de modelos locales, sin cuenta ni tarjeta.
- **`open-webui`** — interfaz web (tipo ChatGPT) para chatear con los modelos de Ollama
  desde el navegador, sin usar la terminal.
- **`workbench`** — un contenedor con las herramientas de línea de comandos de la página:
  `opencode`, `gemini` (Gemini CLI), `copilot` (GitHub Copilot CLI), `gh` (GitHub CLI) y
  `aider`.

## Requisitos

Solo Docker y `docker compose`. Nada más — ninguna herramienta se instala en tu máquina,
todo corre adentro de los contenedores.

## Paso a paso

**1. Cloná el repo y entrá a la carpeta.**

```bash
git clone <url-de-este-repo>
cd alternativas-claude-code
```

**2. Copiá el archivo de configuración.**

```bash
cp .env.example .env
```

No hace falta completar nada todavía — `GEMINI_API_KEY` y el proxy corporativo son
opcionales, ver más abajo si los necesitás.

**3. Levantá todo.**

```bash
docker compose up -d --build
```

La primera vez tarda varios minutos (baja Open WebUI, instala Node/GitHub CLI y los
paquetes de cada herramienta). Los siguientes `docker compose up -d` son casi
instantáneos.

**4. Bajá un modelo a Ollama.** Ninguna herramienta funciona sin esto — es el paso que más
gente se salta.

```bash
docker compose exec ollama ollama pull qwen2.5-coder:7b
```

Usá **7B o más grande**: confirmamos que los modelos de 1-2B corrompen archivos al editar
con Aider. Esto también baja unos minutos la primera vez (son varios GB).

**5. Elegí cómo probarlo:** interfaz web (más simple) o terminal (más parecido a Claude
Code).

## Opción A — Interfaz web (Open WebUI)

La forma más simple de confirmar que todo funciona, sin tocar la terminal.

1. Abrí **http://localhost:3000** en el navegador.
2. Entrás directo, sin crear cuenta ni loguearte (está desactivado a propósito para no
   agregar fricción).
3. Arriba a la izquierda, elegí el modelo que bajaste en el paso 4 (`qwen2.5-coder:7b`).
4. Chateá. Es una interfaz de chat general — sirve para probar que el modelo responde y
   para preguntas de código puntuales, pero **no edita archivos de tu proyecto**: para eso
   está Aider (Opción B).

## Opción B — Terminal, dentro del `workbench`

```bash
docker compose exec workbench bash
```

Ya estás adentro, en `/work` (que es la carpeta `proyecto/` de este repo — lo que hagas ahí
queda en tu disco, no se pierde si tirás el contenedor). Desde acá, elegí una herramienta:

### Ollama + Aider (100% local, cero cuenta — recomendada para empezar)

`OLLAMA_API_BASE` ya apunta al servicio `ollama`, no hace falta configurar nada:

```bash
aider --model ollama_chat/qwen2.5-coder:7b
```

Esta es la única herramienta de la lista que **edita archivos directamente**, como Claude
Code.

### GitHub Copilot CLI (necesita verificarte como estudiante de GitHub Education)

```bash
gh auth login          # login por navegador, una vez
copilot                # modo interactivo
copilot -p "tu prompt" # modo no interactivo
```

### OpenCode (sin verificación, con tu propio modelo)

```bash
opencode
```

La primera vez te pide elegir un proveedor. Para usar Ollama (mismo modelo del paso 4) o
cualquier otro backend gratuito, seguí la guía de configuración de OpenCode.

### Gemini CLI (puede pedir verificar con tarjeta)

Necesitás una API key de [Google AI Studio](https://aistudio.google.com). Ponela en
`.env` (`GEMINI_API_KEY=...`) antes de levantar el stack, o exportala en el momento:

```bash
docker compose exec -e GEMINI_API_KEY="tu-key" workbench gemini -p "tu prompt" --skip-trust
```

Si te da `403 PERMISSION_DENIED` o cuota en cero, no es un problema de este repo — es un
problema conocido de Google con cuentas nuevas. Ver la
[página principal](https://pablopedernera0.github.io/alternativas-claude-code/index.html)
para el detalle y el workaround (agregar una tarjeta en `aistudio.google.com/billing`).

## Si estás detrás de un proxy corporativo

Completá `HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY` en tu `.env` antes de levantar el stack. La
mayoría de los estudiantes no lo va a necesitar.

## Si tu máquina se queda sin respuesta / todo se pone lento

Ollama corre inferencia por CPU (no usa GPU) — con un modelo de 7B, generar una respuesta
puede tardar varios minutos y usar uno o más núcleos al 100% durante ese tiempo. Si además
tenés otros programas pesados abiertos (IDE, muchas pestañas de navegador), la máquina
entera puede sentirse trabada mientras el modelo responde, aunque no se haya colgado nada
de verdad. Si querés confirmarlo: `docker stats` te muestra el contenedor `alternativas-ollama`
consumiendo CPU activamente (no en cero) mientras genera. Esperar a que termine, o cerrar
otros programas pesados mientras probás, suele alcanzar.

## Hallazgos reales de esta infraestructura (para quien la mantenga)

- La imagen oficial `ollama/ollama` tuvo un problema de red no resuelto en el entorno de
  desarrollo usado para armar esto — se optó por construir Ollama desde el script oficial
  de instalación (`Dockerfile.ollama`) en vez de usar la imagen. Necesita el paquete
  `zstd` instalado, si no el instalador falla.
- El `ollama serve` instalado por script **escucha en `127.0.0.1` por defecto** — hace
  falta `OLLAMA_HOST=0.0.0.0:11434` explícito para que otros contenedores lo alcancen. La
  imagen oficial no tiene este problema (escucha en todas las interfaces por defecto), pero
  no se usó por el punto anterior.
- **`OLLAMA_HOST` tiene que setearse solo para el proceso `ollama serve`, no como `ENV`/
  `environment:` general del contenedor.** El binario `ollama` es tanto servidor como
  cliente CLI, y el cliente lee la misma variable para saber a dónde conectarse. Si queda
  seteada a nivel contenedor, cualquier `docker exec ... ollama <comando>` (`pull`, `list`,
  etc.) la hereda también del lado del cliente e intenta conectarse a `0.0.0.0`, que no es
  una dirección válida para un cliente — falla con `Error: something went wrong, please see
  the ollama server logs for details` **sin ninguna entrada de log del lado del servidor**
  (el pedido nunca llega a salir). La API HTTP entre contenedores sigue funcionando bien
  todo este tiempo, lo que hace que el síntoma parezca de red/proxy y no de la CLI. Se
  soluciona seteando la variable solo en el `CMD` del `Dockerfile` (`OLLAMA_HOST=0.0.0.0:11434
  exec ollama serve`), no en `environment:` del compose.
- `@github/copilot` (el paquete real de GitHub Copilot CLI) pide Node 22+, no alcanza con
  Node 20.
- `open-webui` sí se usa como imagen oficial (`ghcr.io/open-webui/open-webui:main`), no
  build propio — a diferencia de Ollama, acá nunca se vio el problema de red del punto de
  arriba, y no tiene pasos de instalación que necesiten adaptarse.
