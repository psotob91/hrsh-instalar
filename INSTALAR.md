<!-- Copia generada por tools/sync_instalar_publico.py del arnés hrsh; no la edites aquí. -->
# Instalar el arnés hrsh (para que Claude lo ejecute)

**Para la persona:** abre Claude Code (app de escritorio, pestaña Code) en cualquier carpeta y escribe:

> **Instala hrsh desde github.com/psotob91/hrsh-instalar**

Antes de escribirlo, elige en la fila bajo el cuadro de mensaje **Sonnet 5.5 · esfuerzo medium** (instalar es mecánico;
para crear un estudio, Opus 5.5 · high). Ese repo es público y solo trae este instalador; Claude lo lee sin sesión de GitHub y sigue estos pasos. Tú solo haces
clics (autorizar en GitHub, aceptar con botones). ¿Ya está instalado? Escribe **hrsh** o **nuevo estudio**
([manual de arranque](MANUAL.md)).

*Alternativa, si el repo público aún no existe o no se puede leer:* **adjunta este archivo (`INSTALAR.md`, te lo envía
Percy)** al chat y pega: «Instala el arnés hrsh en mi computadora (Windows) siguiendo el `INSTALAR.md` adjunto, paso a
paso. Al terminar dime «listo» o qué falló.»

**Para Claude:** la persona solo usa prompts. Ejecuta tú todos los comandos (winget, gh, `claude plugin ...`) con tu
herramienta de shell, en PowerShell; no le pidas a la persona que escriba comandos. Solo si es imprescindible (por ejemplo
una aprobación de permiso que solo ella puede dar) le pides una acción puntual, con la frase exacta. Ejecuta los pasos en orden. Verifica cada uno con su comprobación antes de seguir.
No sigas si un paso falla: di cuál falló, el mensaje exacto y qué debe hacer la persona. No pidas contraseñas ni
tokens: `gh auth login` los maneja el navegador. Cada instalación (winget, plugin, clon) es un cambio en su
computadora: antes de cada una di qué es y para qué sirve, y pide el sí con botones («Instalar (Recomendado)» /
«Ahora no»). Responde en español.

**Si no tienes este archivo**: léelo del repo público `https://raw.githubusercontent.com/psotob91/hrsh-instalar/main/INSTALAR.md`
(no hace falta sesión). Si ese repo no existe, el del arnés es privado y sin sesión de GitHub no se puede leer por URL:
haz primero §1 (herramientas) y §2 (`gh auth login --web`, lo corres tú) y **solo después** léelo con
`gh api repos/psotob91/health-research-study-harness/contents/INSTALAR.md -H "Accept: application/vnd.github.raw"`.
Si aun así no puedes (sin acceso al repo), pide a la persona que adjunte `INSTALAR.md` al chat (Percy se lo envía).

## 0. Dónde corres (comprueba antes de instalar)

Estos pasos instalan en **la computadora Windows de la persona**. Comprueba que tu shell es PowerShell en Windows
(`$env:OS` es `Windows_NT`) y que es su equipo, no un entorno aislado o en la nube. Si no puedes ejecutar comandos
en su Windows (por ejemplo, tu entorno es Linux o un sandbox remoto), **detente**: di que esta instalación no se puede
hacer desde aquí y que debe abrir Claude Code en su equipo (o pedir ayuda a Percy). No marques «listo» en ese caso.

## 1. Herramientas: git, uv, gh y Python

Comprueba cada una (`git --version`, `uv --version`, `gh --version`, `python --version`). Python debe ser **3.10 o
más**: los guardas del arnés (rutas protegidas, secretos, descargas, exportación), el chequeo de arranque, el «siguiente
paso» y la barra de estado se ejecutan con `python`, y sin él no protegen ni guían y nadie lo ve (decisión F1-131).
Si `python --version` dice que no se encontró Python, abre Microsoft Store o da una versión menor que 3.10, cuenta como
que falta. Para las que falten:

```powershell
winget install --id Git.Git -e --source winget
winget install --id astral-sh.uv -e --source winget
winget install --id GitHub.cli -e --source winget
winget install --id Python.Python.3.12 -e --source winget
```

En Linux o WSL (Ubuntu), el comando debe llamarse `python`, no solo `python3`. Si `python --version` no responde pero
`python3 --version` sí, instala el alias con `sudo apt install python-is-python3`; la persona escribe su contraseña.

Desde F1-158, si `python` no arranca, cada escritura o comando pide confirmación con el aviso «no pude arrancar python»,
y al abrir la sesión aparece un aviso. Si los ves, arregla Python antes de seguir.

Tras instalar, **abre una terminal nueva** (o actualiza el PATH de la sesión) y repite la comprobación. Si `winget`
no existe, dilo y detente: la persona debe instalar «App Installer» desde Microsoft Store.

## 2. Sesión de GitHub

```powershell
gh auth status
```

Si dice que no hay sesión, **ejecútalo tú**, no le pidas comandos a la persona:

```powershell
gh auth login --hostname github.com --git-protocol https --web
```

El comando imprime un código de un solo uso y abre el navegador. Dile a la persona solo esto: «copia este código
(`XXXX-XXXX`), pégalo en la página de GitHub que se abrió y pulsa Autorizar». Cuando avise, vuelve a correr
`gh auth status`. El repo del arnés es privado: sin esta sesión no se instala.

### 2b. Acceso al repo privado del arnés

```powershell
gh repo view psotob91/health-research-study-harness --json name
```

Comprobación: responde con `"name"`. Si dice que no encuentra el repo, la cuenta no tiene acceso: **no es un fallo de
la instalación**. Averigua el usuario (`gh api user --jq .login`) y di a la persona: «pide a Percy acceso de lectura al
repo `psotob91/health-research-study-harness` para tu usuario `<usuario>`; cuando te avise, escribe *sigue con la
instalación de hrsh*». Detente aquí y no digas «listo».

## 3. Marketplace del arnés (nivel usuario, versión fija)

```powershell
claude plugin marketplace add "psotob91/health-research-study-harness#v0.4.7-beta" --scope user
claude plugin marketplace list --json
```

Comprobación: la lista muestra `hrsh` con `"ref": "v0.4.7-beta"`. El sufijo `#<tag>` fija la versión (sin él, la CLI
sigue `main`). *Verificado* el 2026-12-13 con `claude plugin marketplace add "psotob91/health-research-study-harness#v0.4.0-beta"`
en una configuración aislada: clona con `(ref: v0.4.0-beta)` y `marketplace list --json` muestra `ref`. Si `hrsh` ya
estaba con otro ref, quítalo antes (`claude plugin marketplace remove hrsh`) y vuelve a añadirlo.

## 4. Plugins

```powershell
claude plugin install hrsh-core@hrsh --scope user
claude plugin install hrsh-protocol@hrsh --scope user
claude plugin install hrsh-methods@hrsh --scope user
claude plugin list
```

Comprobación: `hrsh-core`, `hrsh-protocol` y `hrsh-methods` aparecen habilitados con versión 0.4.7. `hrsh-methods`
trae `/factibilidad`, diseño causal, encuestas complejas y tamaño de muestra.

## 4b. Catálogo de la ENDES (para `/factibilidad`)

`/factibilidad` lee el catálogo `pe-inei-endes` (repo privado `psotob91/pe-inei-endes`). Hoy no es un plugin (no trae
`.claude-plugin`): se clona en una ruta fija de la persona, que la skill busca sola.

```powershell
gh repo view psotob91/pe-inei-endes --json name
$cat = "$env:USERPROFILE\.hrsh\pe-inei-endes"
if (Test-Path "$cat\.git") { git -C $cat pull --ff-only } else { gh repo clone psotob91/pe-inei-endes $cat }
Test-Path "$cat\catalog\availability.csv"
```

Comprobación: la última línea dice `True`. Si `gh repo view` responde que no encuentra el repo, la cuenta no tiene
acceso: **no es un fallo de la instalación**; di a la persona «pide a Percy acceso de lectura al repo
`psotob91/pe-inei-endes` y luego repetimos este paso». El resto del arnés funciona sin el catálogo; `/factibilidad`
sin él tendrá que trabajar con las fichas oficiales del INEI y pedirá permisos para respaldarlas.
Si en el futuro el repo trae `.claude-plugin/marketplace.json`, instálalo como plugin en vez de clonarlo.

### 4c. Qué puede y qué no puede hacer `/factibilidad` según lo que tenga la persona (v0.4.2, S5b N1/N2)

El clon del catálogo trae las **tablas derivadas** (`catalog/availability.csv`, `catalog/variables/`,
`knowledge/facts/`) y el **manifiesto** `manifests/sources.yaml` (cada fuente con su sha256 y su `vault_path`), pero
**no los PDF originales** (cuestionarios, fichas técnicas, informes): son del INEI, no se redistribuyen y viven en la
bóveda privada de Percy. Díselo a la persona tal cual; no es un fallo de la instalación.

| Situación | Puede | No puede (queda como supuesto [C]) |
|---|---|---|
| Con acceso al catálogo (este paso en `True`) | n por variable y año (`availability.csv`), etiquetas, diseño y pesos con su página tomada de `knowledge/facts/` (se cita como «según el catálogo pe-inei-endes, versión X») | Verificar el sha256 de los originales ni citar una página que solo esté en el PDF: esas páginas van [C] hasta tener el original |
| Sin acceso al catálogo (`gh repo view` no lo encuentra) | Todo lo demás del arnés; `/factibilidad` trabaja con las fichas y cuestionarios oficiales que baje (caso 3 de la skill) | Los n por año de `availability.csv` (los cuenta de los microdatos si los tiene, o quedan [C]); tardará más |

**Cómo consigue los originales** (para pasar páginas de [C] a [V]): Claude los baja del sitio del INEI
(`proyectos.inei.gob.pe`, `www.inei.gob.pe`) con `hrsh-fetch get <url> --dest fuentes/endes --vault <bóveda del estudio> --motivo "<para qué>"`,
que los deja en la bóveda **del estudio** con sha256 y manifiesto. Pasa `--vault` con el valor de `vault:` de
`paths.local.yaml` del estudio (hrsh-fetch no lee ese archivo). `inei.gob.pe` y `gob.pe` ya vienen
aprobados en la base de dominios que trae hrsh-core (`assets/fetch/dominios-base.json`, F1-111), así que el colega no
tiene que aprobarlos; un dominio que no esté en la base da exit 4 y la persona lo aprueba con un botón (`/decisiones`;
ver la skill `source-ingest`). Si el sitio rechaza a hrsh-fetch (403 o 418), Claude usa el
navegador integrado para llegar al enlace y respalda el PDF en la bóveda. `curl`, `wget` e `Invoke-WebRequest` están
bloqueados a propósito. Con el original ya en la bóveda, si figura en `manifests/sources.yaml`, compara su sha256 con
el del manifiesto: si coincide, es la misma edición que usó el catálogo; si no, es otra edición y se dice.
*No probado todavía*: la ruta completa de una cuenta sin acceso al repo del catálogo (S5b N2).

### Si `claude plugin ...` falla desde tu shell

Prueba primero `claude --version`. Si el comando no existe o falla, la vía nativa más simple es la de Claude Code mismo:
pide a la persona que escriba en el chat, una línea cada vez, `/plugin marketplace add psotob91/health-research-study-harness#v0.4.7-beta`
y luego `/plugin install hrsh-core@hrsh`, `/plugin install hrsh-protocol@hrsh` y `/plugin install hrsh-methods@hrsh`
(alcance de usuario). Es lo único que
debe escribir. *Verificado* en la [documentación de Claude Code](https://code.claude.com/docs/en/discover-plugins):
`/plugin marketplace add` e `/plugin install <plugin>@<marketplace>` existen en la sesión. *Supuesto, sin probar:* que
el repo privado se clone con la sesión de `gh` ya iniciada (si pide credenciales, repite el paso 2).

## 5. Prueba final

```powershell
git --version; uv --version; gh --version | Select-Object -First 1; python --version; gh auth status
claude plugin marketplace list --json; claude plugin list
Test-Path "$env:USERPROFILE\.hrsh\pe-inei-endes\catalog\availability.csv"
```

Responde con una tabla de una línea por elemento (git, uv, gh, Python 3.10 o más, sesión gh, acceso al repo del arnés, marketplace hrsh
con ref v0.4.7-beta, hrsh-core, hrsh-protocol, hrsh-methods, catálogo ENDES) y ✔ o ✘ con el mensaje de error; el
catálogo sin acceso va como «pendiente: pedir acceso a Percy», no como ✘. Si todo está en ✔, termina con **«listo»**, y recuerda que los plugins se cargan
al abrir una sesión nueva de Claude: dile «abre una sesión nueva, elige **Opus 5.5 · esfuerzo high** en la fila bajo
el cuadro de mensaje y escribe *nuevo estudio* (o *hrsh* para el menú)». Si algo
falló, di exactamente qué y qué sigue; no digas «listo».

## 6. Zotero (opcional, para citas vivas)

Zotero guarda las referencias y su complemento Better BibTeX las exporta solas a `refs.bib` de cada estudio (citas
vivas: `[@clave]` en el texto). Sin Zotero el arnés funciona igual, pero las referencias se mantienen a mano. Pregunta
con botones: «Quiero citas vivas con Zotero (Recomendado)» / «Seguir sin Zotero». Con la primera:

```powershell
winget list --id DigitalScholar.Zotero -e
```

Si no está instalado, pide el sí y corre `winget install --id DigitalScholar.Zotero -e --source winget`. Lo demás (que
Zotero esté abierto, Better BibTeX, Word) lo revisa `hrsh` → «Revisar mi instalación» en la sesión nueva con
`hrsh-zotero-link --check`, que guía paso a paso. Con «Seguir sin Zotero», no instales nada: `nuevo estudio` lo anota
en `ESTADO.md` del estudio.
