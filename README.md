# myRockomix SHOW

Sistema local de control audiovisual para eventos: SHOW ROOM, SHOW PAD FX y SHOW SCORE.

## Arquitectura MIDI

- `electron-main.js` contiene el SHOW ENGINE y recibe los eventos MIDI por IPC.
- `pc-midi-manager.js` mantiene el inventario canónico, identifica perfiles y valida qué dispositivo está activo antes de procesar notas.
- `js/show-room.js` es la interfaz de selección y detección de dispositivos. Publica a ENGINE un único registro por dispositivo físico.
- `modules/show-pad/index.html` en modo compacto no inicializa Web MIDI ni Bluetooth: recibe los eventos PAD de ENGINE y reproduce los FX asignados.
- El modo independiente de SHOW PAD conserva su propio funcionamiento fuera de la ventana compacta de Electron.

## Detección de dispositivos

- Los puertos Web MIDI se actualizan mediante `MIDIAccess.onstatechange` cuando se conecta o desconecta un dispositivo.
- Los dispositivos BLE previamente autorizados se recuperan mediante `navigator.bluetooth.getDevices()` al iniciar y al actualizar el inventario.
- Si el MIDI está habilitado, ENGINE intenta conectar el dispositivo preferido al aparecer; si no hay preferencia, solo conecta automáticamente cuando existe un único dispositivo compatible.
- Un mismo Pocket/Mixer expuesto por BLE y Web MIDI se presenta una sola vez. Se conserva el transporte que ya esté activo; si ninguno está activo, BLE tiene prioridad cuando ya está autorizado.
- El botón/acción «ESCANEAR DISPOSITIVOS» se conserva para autorizar por primera vez un dispositivo BLE o actualizar manualmente el inventario.

## Límite de permisos Bluetooth

Web Bluetooth no permite descubrir ni autorizar silenciosamente un dispositivo nuevo por primera vez. El usuario debe seleccionarlo una vez desde el selector del sistema. Después, `getDevices()` permite recuperar la autorización sin volver a escanear manualmente.

## Comprobaciones

- `npm run check`: validación sintáctica de los módulos JavaScript.
- `npm test`: pruebas unitarias del contrato de comandos, perfiles, MIDI y detección de pulsaciones.
