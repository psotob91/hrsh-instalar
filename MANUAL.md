<!-- Copia generada por tools/sync_instalar_publico.py del arnés hrsh; no la edites aquí. -->
# Manual de arranque de hrsh

hrsh se usa **conversando con Claude Code**. Hay dos maneras equivalentes de hacer cada paso:

- **Con prompts**: escribes una frase corta en el chat (por ejemplo, *nuevo estudio*) y respondes con botones. Claude
  corre todo por ti. **Si no sabes cuál usar, usa esta.**
- **Con comandos**: escribes tú el comando. Los que empiezan con `/` van en el chat de Claude Code; los demás, en
  PowerShell.

Abajo hay tres flujogramas: **A** (instalar por primera vez), **B** (empezar un estudio) y **C** (el ciclo de un
estudio). Cada uno aparece dos veces, lado a lado: a la izquierda con prompts y a la derecha con comandos. Los pasos
son los mismos y están en el mismo lugar; solo cambia lo que escribes.

Pasos detallados para Claude: [`INSTALAR.md`](INSTALAR.md). Qué trae el arnés: [`README.md`](https://github.com/psotob91/health-research-study-harness/blob/main/README.md).

## Qué modelo y esfuerzo uso

Se eligen en la app de escritorio, en la fila bajo el cuadro de mensaje: **modelo** (Alt+Shift+I) y **esfuerzo**
(Alt+Shift+E, o dentro del selector de modelo). Elígelos **antes** de escribir el primer mensaje.

| Momento | Modelo · esfuerzo | Por qué |
|---|---|---|
| A. Instalar | **Sonnet 5.5 · medium** | Pasos mecánicos: comprobar y correr comandos |
| B. Empezar un estudio nuevo | **Opus 5.5 · high** | Se decide el diseño del estudio: tipo de pregunta, estimando y marco |
| C. Continuar un estudio | **Lo que diga `ESTADO.md`** (`next.model` y `next.effort`) | Cada etapa pide algo distinto; `/cerrar` lo deja escrito para la sesión siguiente |
| Revisar la instalación (`hrsh`) | **Sonnet 5.5 · medium** | Comprobaciones por script |

Por qué importa: con `/nuevo-estudio` (con barra) la skill pone Opus · high **solo en ese turno**; con el prompt corto
«nuevo estudio» (sin barra) se usa el modelo de la sesión. Por eso conviene elegirlo antes. Si el modelo no es el
recomendado, `/nuevo-estudio` y `hrsh` te lo dicen y te dejan elegir **Ya lo cambié** o **Seguir así**.

## Cómo leer los flujogramas (símbolos ISO 5807)

| Símbolo | Forma | Qué significa aquí |
|---|---|---|
| Terminal | óvalo alargado | Inicio o fin |
| Proceso | rectángulo | Algo que haces tú o hace Claude |
| Decisión | rombo | Una pregunta con dos salidas (**Sí** / **No**) |
| Entrada/salida de datos | paralelogramo | Lo que escribes o respondes |
| Documento | rectángulo con base ondulada | Un resultado que queda guardado |
| Conector | círculo con una letra | El flujo sigue en otro flujograma (A → **B** → **C**) |
| Flecha | línea con punta | El sentido del flujo. Las flechas que **vuelven hacia arriba** son las iteraciones: se repite hasta que la respuesta cambia |

## A. Primera vez: instalar hrsh

| Con prompts | Con comandos |
|---|---|
| ![A con prompts](img/a-instalar-prompts.png) | ![A con comandos](img/a-instalar-comandos.png) |

| Paso | Con prompts (chat de Claude Code) | Con comandos (PowerShell) |
|---|---|---|
| 1 | Abre Claude Code, pestaña **Code**, en cualquier carpeta | Abre PowerShell |
| 2 | Escribe **Instala hrsh desde github.com/psotob91/hrsh-instalar** | `winget install --id Git.Git -e --source winget` · `winget install --id astral-sh.uv -e --source winget` · `winget install --id GitHub.cli -e --source winget` (cierra y abre PowerShell) |
| 3 | Pulsa **Instalar** en cada botón (uno por cada cosa) | — (cada `winget install` ya es tu sí) |
| 4 | En la página de GitHub que se abre, pega el código que te da Claude y pulsa **Authorize** | `gh auth login --hostname github.com --git-protocol https --web` |
| 4b | Si Claude dice que no tienes acceso: pide acceso a Percy y luego escribe **sigue con la instalación de hrsh** | `gh repo view psotob91/health-research-study-harness` (si falla, pide acceso a Percy) |
| 5 | Plugins: pulsa **Instalar** | `claude plugin marketplace add "psotob91/health-research-study-harness#v0.4.5-beta" --scope user`, luego `claude plugin install hrsh-core@hrsh --scope user` (y `hrsh-protocol@hrsh`, `hrsh-methods@hrsh`) |
| 6 | ¿Citas vivas? Pulsa **Quiero citas vivas con Zotero** o **Seguir sin Zotero** | `winget install --id DigitalScholar.Zotero -e --source winget` (opcional) |
| 7 | Claude responde con una tabla y **«listo»**. Abre una sesión nueva | `claude plugin list` (deben salir los tres plugins) y abre una sesión nueva de Claude Code |

La versión del marketplace (`#v0.4.5-beta`) la fija `INSTALAR.md`. Con prompts no necesitas saberla.

## B. Ya instalado: empezar un estudio nuevo

| Con prompts | Con comandos |
|---|---|
| ![B con prompts](img/b-nuevo-estudio-prompts.png) | ![B con comandos](img/b-nuevo-estudio-comandos.png) |

| Paso | Con prompts (chat) | Con comandos (chat) |
|---|---|---|
| 1 | Abre Claude Code en cualquier carpeta | Igual |
| 2 | Escribe **nuevo estudio** (o **hrsh** y elige *Nuevo estudio*) | `/nuevo-estudio` (o `/hrsh`) |
| 3 | Claude revisa git, uv, los plugins y Zotero. Si falta algo, pulsa **Reparar ahora**. Si Zotero está cerrado, ábrelo y pulsa **Ya lo abrí** | `/hrsh` → *Revisar mi instalación* (dentro de un estudio también `/setup-check`) |
| 4 | Cuenta tu idea como te salga, en el chat (texto libre). Claude la guarda tal cual | Igual |
| 4b | Claude propone cada campo (población, exposición, desenlace, tipo de pregunta, fuentes…) sacado de tus palabras; responde con botones: el valor, **No aplica** o **Aún no estoy seguro**. No sigue hasta que todos tengan respuesta; lo que quede «no estoy seguro» se decide antes de la primera puerta | Igual |
| 4c | Responde con botones: formato, datos sensibles, capas y carpeta | Igual (mismas preguntas) |
| 5 | Revisa el resumen y pulsa **Crear el estudio** | Igual |
| 6 | Abre la carpeta del estudio en Claude Code (un clic: *confiar en la carpeta*) | Igual |
| 7 | Escribe **continuar** (o **hrsh** → *Continuar un estudio*) | `/hrsh` → *Continuar un estudio* |

## C. El ciclo de un estudio

Cada etapa deja su trabajo en una carpeta del estudio (`00_brief` … `06_export`). No necesitas recordar el orden:
escribe **continuar** y Claude te dice en qué etapa estás y qué sigue (`/protocol estado`).

| Con prompts | Con comandos |
|---|---|
| ![C con prompts](img/c-ciclo-prompts.png) | ![C con comandos](img/c-ciclo-comandos.png) |

| Etapa (carpeta) | Con prompts (chat) | Con comandos (chat) |
|---|---|---|
| Brief y factibilidad (`00_brief`) | **¿es factible mi pregunta con la ENDES?** | `/factibilidad` |
| Pregunta y estimando (`01_question`) · **puerta** | **define la pregunta y el estimando**; luego **revisa mis decisiones** y, para aprobar, escribe tú **/aprobar G-question** | `/causal-design`; luego `/decisiones sync` y escribe tú `/aprobar G-question` |
| Evidencia (`02_evidence`) | **ingresa estas fuentes** | `/source-ingest` |
| Diseño y SAP (`03_design`) · **puerta** | **arma el diseño, el SAP y la muestra**; luego **revisa mis decisiones** y, para aprobar, escribe tú **/aprobar G-design** | `/causal-design`, `/sample-size`, `/complex-surveys`; luego `/decisiones sync` y escribe tú `/aprobar G-design` |
| Protocolo (`04_protocol`) | **redacta el protocolo** | `/protocol`, `/writing`, `/methods-writing` |
| Evaluación (`05_evaluation`) | **evalúa el protocolo** | `/protocol siguiente` (usa el agente `methods-evaluator`) |
| Cierre y exportación (`06_export`) | **haz el cierre de redacción**; luego **exporta el protocolo a Word** | `/cierre-redaccion`; luego `/protocol exportar` (`hrsh-export-ensap`) |

## Dónde se itera (las flechas que vuelven)

| Si… | Haces… | Y vuelves a… |
|---|---|---|
| falta una herramienta o un plugin | **Reparar ahora** (un sí por cada cosa) | comprobar de nuevo (A y B) |
| tu cuenta no ve el repo del arnés | pedir acceso a Percy y escribir **sigue con la instalación de hrsh** | la comprobación de acceso (A) |
| Zotero no está abierto | abrirlo y pulsar **Ya lo abrí** | comprobar Zotero (B) |
| algún campo de tu idea quedó sin respuesta | responder con un valor, **No aplica** o **Aún no estoy seguro** | afinar los campos (B); los «no estoy seguro» se deciden antes de la puerta de pregunta y estimando |
| una puerta humana (pregunta y estimando; diseño y SAP) no está aprobada | decidir en la página de `/decisiones` y aprobar escribiendo en el chat `/aprobar G-question` o `/aprobar G-design` | la etapa de la puerta; si **reabres** una decisión ya aprobada, a la etapa que afecta (C) |
| cambia algo del protocolo ya aprobado | `/deviate` (o **registra este cambio del protocolo**) | el protocolo (C) |
| el auditor del cierre de redacción bloquea | corregir lo que señala | otra ronda de `/cierre-redaccion` (C) |
| hay citas sin verificar al exportar | el agente `citation-verifier` (**verifica las citas**) | exportar de nuevo (C) |

## Prompts cortos que entiende el arnés

| Escribe (sin barra) | Equivale a | Qué hace |
|---|---|---|
| **hrsh** | `/hrsh` | Menú: Nuevo estudio / Continuar un estudio / Revisar mi instalación |
| **nuevo estudio** | `/nuevo-estudio` | Crea un estudio conversando |
| **revisa mi instalación** | `/hrsh` → *Revisar mi instalación* | Revisa todo (también Zotero) y ofrece instalar lo que falte |
| **continuar** / **sigo con mi estudio** | `/hrsh` → *Continuar un estudio* | Lee `ESTADO.md` y te dice el siguiente paso |
| **revisa mis decisiones** / **ya decidí** | `/decisiones sync` | Lee lo que decidiste en la página de decisiones |

*Cómo se comprueba que un prompt sin barra activa la skill* (evals de activación, `claude plugin eval`): casos
`hrsh-1-trigger` («hrsh»), `hrsh-2-revisar-instalacion` («revisa mi instalación») y `nuevo-estudio-4-sin-barra`
(«nuevo estudio») en `plugins/hrsh-core/evals/`; pasaron el 2026-12-13 (sonnet, 1 corrida cada uno). `/decisiones`
es solo con barra (alias); sin barra activa la skill canónica `decisions`, que entiende «revisa mis decisiones» y «ya
decidí».

## Cuándo usar /compact, /clear, /resume y /rewind

Regla simple: **al cambiar de etapa, sesión nueva o `/clear`, no `/compact`** (cada etapa usa otro modelo). Dentro de
una etapa, la línea de estado del estudio (abajo en Claude Code) muestra la etapa, el siguiente paso y el % de contexto,
y te sugiere `/compact` con su foco cuando pasa de ~70 %. Al abrir un estudio, y cada vez que cierra una etapa, Claude
muestra «Dónde estás» y «Siguiente paso»: el prompt para copiar, la carpeta, el modelo y el esfuerzo.

| Si… | Usa | Por qué |
|---|---|---|
| Cambias de etapa (el bloque «Siguiente paso» dice «sesión nueva») | `/clear o una sesión nueva` | Cada etapa usa otro modelo y arranca leyendo solo ESTADO.md; un resumen de la etapa anterior estorba. |
| Dentro de una etapa, la línea de estado pasa de ~70 % de contexto | `/compact <foco> (la línea te dice el foco)` | Resume la conversación y conserva lo de esta etapa; sigues con el mismo modelo. |
| Quieres volver a una conversación anterior de la misma etapa | `/resume` | Retoma esa conversación tal como quedó. |
| Claude tomó un camino equivocado en esta sesión | `/rewind (o Esc dos veces)` | Vuelve a un punto anterior de la conversación y, si quieres, deshace los cambios de archivos de Claude. |

El mismo manual, con los flujogramas en dos columnas, está como artefacto «Manual hrsh» (uno por versión del arnés;
su enlace sale al abrir un estudio). Se arma con `uv run --python 3.12 --script tools/build_manual_artifact.py`.

## Reglas que siempre se cumplen
- Nada se instala sin que pulses un **sí** por cada cosa.
- Nunca te pedirán contraseñas ni tokens: GitHub se autoriza en su propia página.
- Si algo falla, Claude dice qué falló y qué sigue; no dice «listo» hasta que todo está en ✔.

---
*Las figuras se generan desde [`manual/flujos.yaml`](https://github.com/psotob91/health-research-study-harness/blob/main/docs/manual/flujos.yaml) con el motor ISO 5807 del arnés
(`hrsh-flowchart`): `uv run --python 3.12 --script tools/build_manual_flowcharts.py`. Una prueba comprueba que las
figuras corresponden al YAML y que cada comando y skill que nombra este manual existe en el arnés.*
