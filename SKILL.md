---
name: instalar-plugin-github-cowork
description: >-
  Instala un plugin de Claude (skills + conectores MCP) desde un repositorio de
  GitHub en Claude Desktop / Cowork (Windows) usando Desktop Commander y el CLI
  de Claude Code incluido (claude.exe). Cubre el caso REAL más común: el repo es
  un PLUGIN SUELTO (tiene .claude-plugin/plugin.json pero NO marketplace.json),
  por lo que hay que envolverlo en un marketplace local de tipo directory antes
  de instalarlo. ACTIVAR cuando Carlos diga "instala este plugin", "añade este
  plugin de GitHub", "mete este repo como plugin", "instala el plugin en Cowork",
  "instala con Desktop Commander este plugin", pase una URL de GitHub de un
  plugin de Claude, o el "Añadir plugins..." de la app no le sirva y quiera
  hacerlo por archivos. Requiere el MCP de Desktop Commander activo en la
  máquina Windows. Triggers: "instalar plugin github", "plugin claude desktop",
  "claude plugin install", "marketplace local", "plugin suelto sin marketplace",
  "envolver plugin en marketplace", "el plugin no aparece en cowork".
---

# Instalar un plugin de Claude desde GitHub en Cowork (Windows) con Desktop Commander

## Para qué sirve

Instala en Claude Desktop / Cowork un plugin de Claude (paquete de skills +
posibles conectores MCP) alojado en un repositorio de GitHub, **sin usar el
diálogo "Añadir plugins…" de la app**: todo por línea de comandos y archivos,
controlando la máquina con Desktop Commander.

Esta skill nace de una instalación real (plugin
`litigacion-gerardo-saucedo`, repo `lexiaipro1/litigacion-gerardo-saucedo`).
Documenta el camino que funcionó **y los errores que cometí por el camino**
para que no se repitan.

---

## ⚠️ ERRORES QUE COMETÍ (no repetir)

Esto es lo más valioso de la skill. Lee esto ANTES de actuar.

### Error 1 — Decir que era imposible
Al principio respondí que **no podía instalar el plugin** y mandé a Carlos a
hacerlo a mano por el menú `+ → "Añadir plugins…"`. **Mal.** Sí se puede, y de
forma totalmente automatizada con Desktop Commander + el `claude.exe` que ya
viene dentro de Claude Desktop. Nunca declares imposible una instalación de
plugin sin antes mirar el sistema de archivos y el CLI incluido.

### Error 2 — Asumir que Cowork solo lee de un marketplace en servidor
Vi que Cowork mantiene su propio registro en
`...\local-agent-mode-sessions\<...>\rpm\manifest.json` con plugins
sincronizados desde marketplaces de servidor ("My Uploads",
"knowledge-work-plugins") y di por hecho que un plugin instalado en local
**no lo cogería**. En realidad Cowork está construido sobre Claude Code y
**también** carga los plugins de usuario del CLI
(`~/.claude/settings.json` → `enabledPlugins` + `extraKnownMarketplaces`).
Instalar por CLI funciona; solo hay que **reiniciar la app**.

### Error 3 — `marketplace add` directo al repo de GitHub
Primer intento:
```
claude plugin marketplace add lexiaipro1/litigacion-gerardo-saucedo
```
Falló con:
```
✘ Failed to add marketplace: Marketplace file not found at
  ...\.claude\plugins\marketplaces\lexiaipro1-litigacion-gerardo-saucedo\.claude-plugin\marketplace.json
```
**Causa:** el repo es un **PLUGIN**, no un **MARKETPLACE**. Tiene
`.claude-plugin/plugin.json`, pero `marketplace add` exige
`.claude-plugin/marketplace.json`. → Hay que **envolver el plugin en un
marketplace local** (paso 4).

### Error 4 — Confundir los dos sistemas de plugins
En esta máquina conviven DOS sistemas distintos. No los mezcles:

| Sistema | Dónde vive | Quién lo gestiona |
|---|---|---|
| **Cowork / servidor** | `...\local-agent-mode-sessions\<env>\<proj>\rpm\manifest.json` y `rpm\plugin_<id>\` | La app, sincronizado desde marketplaces de servidor. IDs tipo `plugin_01...`. **No editar a mano** (se sobrescribe al sincronizar). |
| **Claude Code CLI (usuario)** | `C:\Users\<user>\.claude\settings.json` (`enabledPlugins`, `extraKnownMarketplaces`), `~\.claude\plugins\` | El `claude.exe`. Es el que SÍ debemos usar para instalar desde local. |

Instala siempre por el sistema **CLI de usuario**. No toques `rpm\manifest.json`.

---

## Requisitos previos

- **Desktop Commander** (MCP) activo y con acceso a la máquina Windows.
- **git** instalado (`git --version`).
- **Claude Desktop** instalado (trae el CLI `claude.exe` dentro).

---

## PROCESO QUE FUNCIONA (paso a paso)

### Paso 0 — Localizar el `claude.exe` incluido
No asumas la versión: la carpeta cambia (`2.1.187`, etc.). Búscala:
```powershell
$cc = Get-ChildItem "C:\Users\$env:USERNAME\AppData\Roaming\Claude\claude-code" -Directory |
      Sort-Object Name -Descending | Select-Object -First 1
$claude = Join-Path $cc.FullName "claude.exe"
$claude
& $claude plugin --help
```
Guarda `$claude` para los siguientes pasos. Subcomandos clave:
`plugin marketplace add`, `plugin install`, `plugin list`,
`plugin uninstall`, `plugin update`, `plugin validate`.

### Paso 1 — Verificar que el repo es un plugin de Claude
Mira el repo (web o raw). Debe tener al menos:
- `.claude-plugin/plugin.json`  ← define el plugin (campo `name`)
- `skills/`  ← las skills
- opcional `.mcp.json`  ← conector(es) MCP del plugin
- opcional `CLAUDE.md`

Lee el **nombre exacto** del plugin desde raw (lo necesitas para instalar):
```
https://raw.githubusercontent.com/<owner>/<repo>/main/.claude-plugin/plugin.json
```
Ejemplo real → `"name": "litigacion-gerardo-saucedo"`.

> Si el repo tiene `.claude-plugin/marketplace.json` en vez de `plugin.json`,
> ENTONCES sí es un marketplace y puedes saltar al Paso 5 usando el repo
> directamente (`claude plugin marketplace add <owner>/<repo>`).

### Paso 2 — Clonar el repo a una carpeta permanente
No lo dejes en temporales: el marketplace local apuntará aquí de forma fija.
```powershell
New-Item -ItemType Directory -Force -Path "C:\Users\$env:USERNAME\dv-plugins" | Out-Null
cd "C:\Users\$env:USERNAME\dv-plugins"
git clone --depth 1 https://github.com/<owner>/<repo>.git
```
> NOTA: git escribe `Cloning into '...'` por **stderr**. En PowerShell eso
> aparece como "error" en rojo aunque haya ido bien. Comprueba el código real
> con `echo "EXIT:$LASTEXITCODE"` → `EXIT:0` = correcto. No te asustes por el rojo.

Resultado esperado dentro de `dv-plugins\<repo>\`:
`.claude-plugin\`, `.git\`, `.mcp.json`, `CLAUDE.md`, `skills\`.

### Paso 3 — (Si es plugin suelto) crear el marketplace que lo envuelve
Crea la carpeta `.claude-plugin` **un nivel por encima** del plugin clonado y
dentro un `marketplace.json` que apunte al plugin con `source` relativo:

Ruta: `C:\Users\<user>\dv-plugins\.claude-plugin\marketplace.json`
```json
{
  "name": "dv-gerardo-saucedo",
  "owner": { "name": "Gerardo Saucedo" },
  "plugins": [
    {
      "name": "litigacion-gerardo-saucedo",
      "source": "./litigacion-gerardo-saucedo",
      "description": "Litigacion civil/mercantil/familia. LO 1/2025, LEC, EGA. 41 skills + Jurisprudenciator."
    }
  ]
}
```
Reglas:
- `name` (marketplace) lo eliges tú; será el sufijo `@<marketplace>` al instalar.
- `plugins[].name` debe ser **idéntico** al `name` del `plugin.json`.
- `plugins[].source` es la ruta **relativa** desde la carpeta del marketplace a
  la carpeta del plugin (aquí, la subcarpeta clonada).

Estructura final:
```
dv-plugins\
├── .claude-plugin\
│   └── marketplace.json        ← marketplace (lo creas tú)
└── litigacion-gerardo-saucedo\ ← plugin clonado
    ├── .claude-plugin\plugin.json
    ├── .mcp.json
    └── skills\
```

### Paso 4 — Validar (opcional pero recomendado)
```powershell
& $claude plugin validate "C:\Users\$env:USERNAME\dv-plugins"
```

### Paso 5 — Añadir el marketplace local
```powershell
& $claude plugin marketplace add "C:\Users\$env:USERNAME\dv-plugins"
```
Esperado: `✔ Successfully added marketplace: <nombre> (declared in user settings)`.

### Paso 6 — Instalar el plugin
Formato `plugin@marketplace`:
```powershell
& $claude plugin install litigacion-gerardo-saucedo@dv-gerardo-saucedo
```
Esperado: `✔ Successfully installed plugin: ... (scope: user)`.

### Paso 7 — Verificar
```powershell
& $claude plugin list
$s = Get-Content "C:\Users\$env:USERNAME\.claude\settings.json" -Raw | ConvertFrom-Json
$s.enabledPlugins
$s.extraKnownMarketplaces | ConvertTo-Json -Depth 5
(Get-ChildItem "C:\Users\$env:USERNAME\dv-plugins\<repo>\skills" -Directory).Count
```
Comprobaciones:
- `plugin list` → el plugin como **enabled**, scope **user**.
- `settings.json` → `enabledPlugins` con `"<plugin>@<marketplace>": true`.
- `settings.json` → `extraKnownMarketplaces` con el marketplace tipo `directory`.
- nº de skills coincide con lo anunciado por el repo (ej. **41**).

### Paso 8 — Reiniciar Claude
Los plugins se cargan **al arrancar la sesión**. Cierra y abre Claude Desktop
(o abre un chat nuevo). Hasta entonces las skills nuevas NO aparecen en la
sesión actual.

### Paso 9 — Activar conectores MCP del plugin
Si el plugin trae `.mcp.json` (conector remoto), hay que **activarlo** en el
chat/proyecto tras reiniciar. Avisa a Carlos de a qué servidor externo da
acceso (ej. `mcp.jurisprudenciator.lexiaipro.org`) por transparencia.

---

## Mantenimiento

- **Actualizar** el plugin:
  ```powershell
  cd "C:\Users\$env:USERNAME\dv-plugins\<repo>"; git pull
  & $claude plugin update <plugin>@<marketplace>
  ```
  (reinicio necesario para aplicar)
- **Desinstalar**:
  ```powershell
  & $claude plugin uninstall <plugin>@<marketplace>
  ```
- **Quitar el marketplace**:
  ```powershell
  & $claude plugin marketplace remove <marketplace>
  ```

---

## Avisos

- **No borres** la carpeta `C:\Users\<user>\dv-plugins\<repo>`: el marketplace
  es de tipo `directory` y apunta ahí. Si la borras, el plugin deja de cargar.
- **Skills duplicadas:** si instalas un plugin casi idéntico a otro ya presente,
  tendrás skills con el mismo nombre (ej. dos `redactar-demanda`). Si quieres
  sustituir, desinstala el antiguo.
- **No edites** `rpm\manifest.json` de Cowork a mano: se sincroniza desde
  servidor y se sobrescribe.
- **Legislación:** este flujo es técnico; no afecta a contenido jurídico. Para
  los plugins jurídicos se usa siempre legislación española.

---

## Resumen de una línea
Plugin suelto de GitHub → clónalo → envuélvelo en un `marketplace.json` local
tipo `directory` → `claude.exe plugin marketplace add <carpeta>` →
`claude.exe plugin install <plugin>@<marketplace>` → reinicia Claude.
