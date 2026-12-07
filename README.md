# Puente de Latiddo para Claude Code

Lleva tu uso de Claude y el estado de Claude Code a tus Latiddo (hasta 4) y a tu Latiddo Pulse por la red de tu casa. Versión 1.4.1, la misma que se descarga desde releases.latiddo.com.

## Qué hace

- Cada 2 minutos (tarea programada) ejecuta tu propio `claude -p /usage` y lee de su texto el uso de la sesión (5 h) y el semanal, y cuándo se reinician.
- Lo envía a hasta 4 Latiddo a la vez, además del Pulse.
- Si lo eliges al instalar, añade hooks a Claude Code: Latiddo se entera de cuándo Claude trabaja, te necesita o ha terminado.
- Los turnos que empieza Claude Code solo, por ejemplo con el aviso de una tarea en segundo plano, no cuentan como «trabajando» en Latiddo 0.6.15 o posterior.
- Opcional, apagado de serie y para cada Latiddo por separado: el nombre del proyecto mientras Claude Code trabaja («● latiddo-web · trabajando»).
- También puede hacer de barra de estado de Claude Code (`--with-statusline`), opcional.
- Busca tus Latiddo al instalarlo, en tu red local (mDNS y el puerto 80 de tu red /24), y guarda su dirección. Después solo vuelve a buscar su nombre si «Latiddo · Portal» no lo encuentra en la IP que guarda.
- Página de ajustes (`latiddo_usage_poll.py --settings`): se abre en tu navegador en `http://127.0.0.1:8737`, solo en tu ordenador y con una clave de un solo uso. Tiene una tarjeta por Latiddo: añadir otro, buscar en la red, quitar y el interruptor del proyecto.
- Al instalarlo añade accesos directos en el menú Inicio (Windows), en `~/Applications` (macOS) o en el menú de aplicaciones (Linux):
  - «Latiddo · Ajustes del puente», que abre esa página;
  - «Latiddo · Portal», uno por cada Latiddo: su portal en su propia ventana, como una app (Edge en Windows). Desde la 1.4.1 abre por la IP que el puente ya conoce de ese Latiddo, si su `/api/status` contesta y es ese Latiddo: así funciona también cuando va con batería, que a veces no responde a su nombre `latiddo-xxxx.local`. Si esa IP no contesta, busca otra vez su nombre (como mucho 3 s) y, si tampoco, lo abre por el nombre. Un Latiddo que añadiste solo por su IP abre siempre por esa IP.

## Qué lee

- La salida de texto de `claude -p /usage`: porcentajes y horas de reinicio.
- De cada hook de Claude Code: el nombre del evento y el id de la sesión. El id lo convierte en un resumen corto y nunca lo envía tal cual.
- De `UserPromptSubmit`, solo si el mensaje empieza por `<task-notification>`. Así sabe si el turno lo empezó Claude Code solo. El mensaje nunca se guarda, se apunta ni se envía.
- Solo si enciendes el proyecto para un Latiddo: el nombre de la carpeta en la que trabaja Claude Code (la última parte de la ruta, como mucho 24 caracteres). Nunca la ruta.
- Si usas la barra de estado: los límites de uso que Claude Code le pasa.
- Su configuración: `~/.claude/latiddo.json`.

## A dónde lo envía

- Solo a las direcciones de tus Latiddo y de tu Pulse que eliges al instalar, en tu red local, por HTTP. Siempre directo, sin pasar por un proxy.
- A cada Latiddo le llegan:
  - los porcentajes y las horas de reinicio;
  - el nombre del evento, el estado, el resumen de la sesión y la hora;
  - en los turnos que empieza Claude Code solo, `"auto": true`;
  - en el «Listo» de un turno que no empezaste tú, `"quiet": true`. Es solo información (y para el registro): Latiddo muestra «Listo» y pita como siempre;
  - el nombre de la carpeta del proyecto, solo si lo has encendido para ese Latiddo;
  - la versión del puente;
  - un resumen de 8 caracteres de tu ordenador, nunca su nombre.
- El Pulse nunca recibe `auto`, `quiet` ni el proyecto.
- Nunca tus prompts, tus archivos, las rutas ni lo que hacen las herramientas.

## Registro

`~/.claude/latiddo.log` apunta cada aviso de Claude Code: el resumen de la sesión, el evento, el estado y si el turno lo empezaste tú. Por ejemplo:

```
aviso sesión=77cb47b8 Stop -> done, turno: automático (quiet: solo informa; el «Listo» de Latiddo pita igual)
```

En los demás avisos de un turno automático añade «(no cuenta como «trabajando» en Latiddo)». En la 1.3.3 ponía «Listo» sin pitido, y no era cierto: Latiddo pita siempre.

Los `PostToolUse` repetidos de una sesión que ya está trabajando no se apuntan. Nunca apunta tus mensajes.

## Qué no hace

- No envía nada a internet. Solo habla con tus Latiddo y tu Pulse.
- No guarda contraseñas: el instalador nunca escribe ninguna.
- Si tu Pulse tiene contraseña, puedes escribirla tú a mano en `latiddo.json` (`"password"`). Viaja sin cifrar por tu red local, solo al Pulse, nunca a Latiddo.
- No lee tus credenciales ni tus tokens de Claude, y no llama a ninguna API de Anthropic.
- Solo usa la biblioteca estándar de Python. Sin telemetría.

Ten en cuenta:

- `claude -p /usage` es tu Claude Code de siempre: él sí habla con Anthropic, con tu cuenta, como cuando lo usas tú.
- El instalador de una línea descarga los dos scripts de releases.latiddo.com y comprueba su SHA-256.
- Si te falta Python o Claude Code, el instalador ofrece instalarlos (Python con winget en Windows, Claude Code con su instalador oficial) y solo lo hace si respondes que sí.

## Instalar

Necesitas Python 3 y Claude Code con tu sesión iniciada. Pon la dirección de tu Latiddo, la que sale en su portal.

- Windows (PowerShell):
  ```powershell
  & ([scriptblock]::Create((irm https://releases.latiddo.com/pulse/bridge/install.ps1))) --robot latiddo-xxxx.local
  ```
- macOS y Linux:
  ```sh
  curl -fsSL https://releases.latiddo.com/pulse/bridge/install.sh | sh -s -- --robot latiddo-xxxx.local
  ```
- Desde esta copia, sin descargar nada:
  - Windows: `.\install.ps1 -LocalPath . --robot latiddo-xxxx.local`
  - macOS y Linux: `sh install.sh --local . --robot latiddo-xxxx.local`
- Para varios Latiddo, repite `--robot` (hasta 4 veces). Sin `--robot`, el instalador busca uno en tu red y pregunta «¿Añadir otro Latiddo? [s/N]». También puedes añadirlos después en la página de ajustes.
- Sin argumentos, el instalador pregunta qué aparatos quieres: el Pulse, Latiddo o los dos.
- Con los hooks, pregunta «¿Mostrar el nombre del proyecto en Latiddo? [s/N]» (`--with-project` lo enciende sin preguntar).
- Si tu ordenador no encuentra el nombre `latiddo-xxxx.local`, el instalador busca en tu red el Latiddo con ese nombre y guarda su IP.
- Copia los scripts en `%LOCALAPPDATA%\Latiddo` (Windows) o `~/.local/share/latiddo` (macOS y Linux), crea la tarea que se ejecuta cada 2 minutos y añade los accesos directos.
- `--dry-run` te enseña el plan sin instalar nada: comprueba los scripts, pero no los copia, no toca `latiddo.json` ni `settings.json`, no crea la tarea ni los accesos directos y no envía la prueba. Hasta la 1.4.0, la simulación sí copiaba los scripts.

## Desinstalar

- Windows: `python "$env:LOCALAPPDATA\Latiddo\latiddo_usage_poll.py" --remove`
- macOS y Linux: `python3 ~/.local/share/latiddo/latiddo_usage_poll.py --remove`
- Te enseña lo que va a quitar y te pide confirmación (`--yes` no pregunta):
  - la tarea programada;
  - los hooks y la barra de estado del puente en `~/.claude/settings.json`, con una copia con fecha del archivo antes (tus otros ajustes y hooks no se tocan);
  - los accesos directos «Latiddo · Ajustes del puente» y «Latiddo · Portal»;
  - los scripts y su carpeta;
  - `latiddo.json`, `latiddo_hosts.json` y `latiddo.log` de `~/.claude`;
  - sus archivos temporales, también los restos de escrituras que no terminaron.
- Al terminar dice «No queda nada del puente en este ordenador». Solo quedan las copias de `settings.json`.

## Licencia

[PolyForm Noncommercial 1.0.0](LICENSE): puedes usarlo y modificarlo sin fines comerciales.
