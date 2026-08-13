# Alternativas gratuitas a Claude Code

Infraestructura Docker para probar, en tu propia máquina, las alternativas gratuitas a
Claude Code que se documentan en
[esta página](https://pablopedernera0.github.io/alternativas-claude-code/index.html).
Todo lo de acá se probó de verdad antes de publicarse — no es solo lo que dice la
documentación de cada herramienta.

## Qué incluye

- **`ollama`** — servidor de modelos locales, sin cuenta ni tarjeta.
- **`workbench`** — un contenedor con todas las herramientas de la página instaladas:
  `opencode`, `gemini` (Gemini CLI), `copilot` (GitHub Copilot CLI), `gh` (GitHub CLI) y
  `aider`.

## Requisitos

Solo Docker y `docker compose`. Nada más — ninguna herramienta se instala en tu máquina,
todo corre adentro de los contenedores.

## Arrancar

```bash
git clone <url-de-este-repo>
cd alternativas-ia-gratis
cp .env.example .env
docker compose up -d --build
```

La primera vez tarda unos minutos (instala Node, GitHub CLI y los paquetes de cada
herramienta). Una vez levantado:

```bash
docker compose exec workbench bash
```

Y ya estás adentro, en `/work` (que es la carpeta `proyecto/` de este repo — lo que hagas
ahí queda en tu disco, no se pierde si tirás el contenedor).

## Usar cada herramienta

### GitHub Copilot CLI (opción principal — necesita verificarte como estudiante)

```bash
gh auth login          # login por navegador, una vez
copilot                # modo interactivo
copilot -p "tu prompt" # modo no interactivo
```

### OpenCode (sin verificación, con tu propio modelo)

```bash
opencode
```

La primera vez te pide elegir un proveedor. Para usar Ollama (ver abajo) o cualquier otro
backend gratuito, seguí la guía de configuración de OpenCode.

### Ollama + Aider (100% local, cero cuenta)

Primero bajá un modelo — **usá 7B o más grande**, confirmamos que los modelos de 1-2B
corrompen archivos al editar:

```bash
docker compose exec ollama ollama pull qwen2.5-coder:7b
```

Después, desde adentro del `workbench` (`OLLAMA_API_BASE` ya apunta al servicio `ollama`):

```bash
aider --model ollama_chat/qwen2.5-coder:7b
```

### Gemini CLI (opción secundaria — puede pedir verificar con tarjeta)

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

## Hallazgos reales de esta infraestructura (para quien la mantenga)

- La imagen oficial `ollama/ollama` tuvo un problema de red no resuelto en el entorno de
  desarrollo usado para armar esto — se optó por construir Ollama desde el script oficial
  de instalación (`Dockerfile.ollama`) en vez de usar la imagen. Necesita el paquete
  `zstd` instalado, si no el instalador falla.
- El `ollama serve` instalado por script **escucha en `127.0.0.1` por defecto** — hace
  falta `OLLAMA_HOST=0.0.0.0:11434` explícito para que otros contenedores lo alcancen. La
  imagen oficial no tiene este problema (escucha en todas las interfaces por defecto), pero
  no se usó por el punto anterior.
- `@github/copilot` (el paquete real de GitHub Copilot CLI) pide Node 22+, no alcanza con
  Node 20.
