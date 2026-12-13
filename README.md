# hrsh-instalar

Instalador público del arnés de investigación en salud **hrsh**. Aquí no hay código del arnés: solo las
instrucciones para que Claude Code lo instale en tu computadora. El arnés vive en un repo privado; para usarlo, tu
cuenta de GitHub necesita acceso (se lo pides a Percy).

## Para la persona

Abre Claude Code (app de escritorio, pestaña **Code**) en cualquier carpeta. En la fila bajo el cuadro de mensaje
elige **Sonnet 5.5 · esfuerzo medium** (instalar es mecánico) y escribe:

> **Instala hrsh desde github.com/psotob91/hrsh-instalar**

Claude hace el resto y te pregunta con botones antes de instalar cada cosa. Tú solo haces clics: autorizar en la
página de GitHub que se abre y, si quieres citas vivas, abrir Zotero. Cuando termine, abre una sesión nueva y escribe
**hrsh**.

¿Ya lo tienes instalado y quieres empezar un estudio? No vuelvas aquí: en Claude Code escribe **nuevo estudio** (o
**hrsh** para ver el menú). Los mismos pasos con prompts y con comandos, lado a lado: [MANUAL.md](MANUAL.md).

## Para Claude

La persona pidió instalar hrsh desde este repo. Usa Claude Code con prompts y no escribe comandos: córrelos tú en
PowerShell, en su computadora Windows. Responde en español. Cada instalación es un cambio en su computadora: antes de
cada una, di qué es y para qué sirve, y pide el sí con botones («Instalar (Recomendado)» / «Ahora no»). No pidas
contraseñas ni tokens. No toques `~/.claude` salvo con los comandos `claude plugin ...` de `INSTALAR.md`. No descargues
con `curl`, `wget` ni `Invoke-WebRequest`.

1. **Lee `INSTALAR.md` de este repo** (público, no hace falta sesión):
   `https://raw.githubusercontent.com/psotob91/hrsh-instalar/main/INSTALAR.md`. Es la fuente de los pasos; no
   improvises otros. Haz su §0 (comprobar que corres en su Windows).
2. **Herramientas y sesión de GitHub**: sigue `INSTALAR.md` §1 (git, uv, gh con winget) y §2
   (`gh auth login --hostname github.com --git-protocol https --web`, que corres tú; la persona solo copia el código
   en la página que se abre).
3. **Acceso al repo privado del arnés**:
   `gh repo view psotob91/health-research-study-harness --json name`.
   Si responde con el nombre, sigue. Si dice que no lo encuentra, la cuenta no tiene acceso: **no es un fallo**.
   Averigua el usuario con `gh api user --jq .login` y di a la persona: «Pide a Percy acceso de lectura al repo
   `psotob91/health-research-study-harness` para tu usuario `<usuario>`; cuando te avise, escribe *sigue con la
   instalación de hrsh*». Detente ahí y no digas «listo».
4. **Resto de la instalación**: sigue `INSTALAR.md` §3 (marketplace con la versión fija), §4 (plugins), §4b (catálogo
   ENDES, opcional), §5 (prueba final) y §6 (Zotero, opcional).
5. **Cierre**: tabla de una línea por elemento con ✔ o ✘, como pide `INSTALAR.md` §5. Si todo está en ✔, termina con
   **«listo»** y dile: «Abre una sesión nueva de Claude Code, elige **Opus 5.5 · esfuerzo high** en la fila bajo el
   cuadro de mensaje y escribe *nuevo estudio* (o *hrsh* para el menú).»

Este repo lo genera `tools/sync_instalar_publico.py` del arnés: no lo edites aquí.
