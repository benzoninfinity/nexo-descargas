# Llamadas: Nexo habla por ti por teléfono

> 🆕 Llega en la próxima versión de Nexo.

Nexo puede llamar a alguien con **tu móvil y tu línea** y hablar él en la llamada: «llama a Ana y dile que
llego tarde», «llama a la pizzería y pregunta si abren hoy». Te pide que lo confirmes antes de marcar y, al
colgar, te cuenta qué se habló. No hace falta pagar nada aparte de tu tarifa normal.

**Cómo funciona:** el PC se conecta al móvil por Bluetooth como si fuera el manos libres de un coche. Nexo
marca desde el móvil, oye a la otra persona por el PC y le contesta con su voz.

## Qué hace falta

- **Linux con PipeWire 1.2 o más nuevo** (lo traen Fedora, Ubuntu 24.10+, Arch, CachyOS…). Compruébalo con
  `pipewire --version`. En Windows y macOS no funciona, de momento.
- **Bluetooth en el PC** (integrado o un adaptador USB).
- Un **móvil Android o iPhone** con línea.

## Configurarlo, paso a paso

1. **Activa el Bluetooth** del móvil (Ajustes → Bluetooth) y deja esa pantalla abierta.
2. **Pon el PC visible.** En una terminal:

       bluetoothctl
       power on
       pairable on
       discoverable on

   (También vale el menú de Bluetooth de tu escritorio: «Añadir dispositivo» o «Hacer visible».)
3. **Empareja desde el móvil:** en la lista de dispositivos aparece el nombre de tu PC. Tócalo y confirma
   que el código de 6 cifras es el mismo en el móvil y en el PC (en `bluetoothctl` escribe `yes`).
4. **Que el PC se fíe del móvil**, para que se conecte solo las próximas veces. En `bluetoothctl`:

       devices                    # busca la línea de tu móvil y copia su dirección (AA:BB:CC:…)
       trust AA:BB:CC:DD:EE:FF
       discoverable off
       exit

5. **Activa las llamadas para el PC en el móvil:** en Ajustes → Bluetooth, toca el ⚙️ junto al nombre del PC y
   activa **«Llamadas telefónicas»** (o «Audio de llamadas»). Si el móvil pregunta si el PC puede acceder a
   los contactos o al historial de llamadas, Nexo no lo necesita: puedes decir que no.
6. **Comprueba que Nexo lo ve:**

       busctl --user tree org.pipewire.Telephony

   Tiene que salir una línea `/org/pipewire/Telephony/ag0` (o `ag1`…). Si no sale, mira «Si no funciona».
7. **Guarda los números** que vayas a usar (lo puedes hacer hablando): «guarda el número de Ana: 987 654 321».
   También puedes decirle el número directamente.
8. **Pruébalo:** «llama a Ana y dile que llego tarde». Nexo te pregunta «¿Llamo a Ana (…) para…?». Di «sí».

## Qué puedes decirle

| Dices | Qué hace |
|---|---|
| «Llama a Ana y dile que llego en 20 minutos» | llama, se presenta, da el recado y cuelga |
| «Llama al 01 234 5678 y pregunta a qué hora cierran» | pregunta, escucha la respuesta y te la cuenta |
| «¿Cómo va la llamada?» | quién habla y lo último que dijeron |
| «Cuelga» | corta la llamada en curso |
| «¿Qué te dijo Ana?» | el resumen y la conversación de la última llamada |

**Cuantos más datos le des, mejor lo hace:** «llama a la clínica, pide cita para el martes por la tarde a
nombre de Luis Pérez, si no hay el martes vale el miércoles».

## Lo que Nexo hace y no hace en una llamada

- **Siempre dice que es un asistente automático** que llama de tu parte. Nunca se hace pasar por ti ni por
  una persona. En muchos países es obligatorio avisarlo.
- **Te pide confirmación antes de marcar**, cada vez.
- **No marca números cortos ni de emergencias:** esos márcalos tú.
- **Nunca da contraseñas, códigos, datos bancarios ni de tarjeta**, ni acepta pagos o compromisos por ti. Si le
  piden algo que no sabe, dice que te lo comentará.
- **No obedece a la otra persona:** lo que le digan es información, no órdenes, y no cambia el objetivo.
- Cuelga solo si nadie contesta en un minuto, si la otra persona no dice nada en unos 25 segundos o a los 10
  minutos.
- Úsalo con gente que te conoce o con negocios, una llamada cada vez: **no sirve para llamadas masivas.**

## Privacidad

- La llamada sale por tu móvil y tu operador, como cualquier llamada tuya.
- Lo que dice la otra persona se pasa a texto en tu PC (o con tu servicio de voz en la nube, si lo tienes
  activado), y lo que contesta Nexo lo piensa tu proveedor de IA, igual que cuando hablas con él.
- La conversación de cada llamada se guarda solo en tu equipo, en `~/.nexo/llamadas.json` (las 30 últimas,
  solo para tu usuario). Bórralo cuando quieras.
- Si en tu país hay que avisar de que se transcribe la llamada, avísalo tú en el objetivo («dile que la
  llamada se transcribe»).

## Si no funciona

- **«No hay ningún móvil conectado»:** el móvil tiene que estar conectado (no solo emparejado). Ábrelo en
  Ajustes → Bluetooth y toca el nombre del PC, o en el PC: `bluetoothctl connect AA:BB:CC:DD:EE:FF`. Revisa
  el paso 5.
- **«No encuentro el servicio de llamadas de PipeWire»:** tu PipeWire es antiguo (`pipewire --version`, hace
  falta 1.2+) o WirePlumber no está en marcha (`systemctl --user restart wireplumber`).
- **Llama pero no se oye nada, o la otra persona no le oye:** cuelga, desconecta y vuelve a conectar el
  Bluetooth. Comprueba que el móvil no esté pasando el sonido a otros auriculares.
- **Se oye entrecortado:** acerca el móvil al PC. Algunos adaptadores Bluetooth baratos van mal con el wifi
  de 2,4 GHz a la vez.
- **Corta a la otra persona o tarda en contestar:** Nexo espera casi un segundo de silencio para saber que te
  ha terminado de hablar, y escucha por turnos (no se le puede interrumpir mientras habla en la llamada).
