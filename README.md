# Cherry Nails — Gestor de turnos

Web y sistema de turnos online para un estudio de uñas. Lo hice para una manicura que manejaba los turnos a mano por WhatsApp, y también porque quería aprender a armar un sistema de reservas de punta a punta. Al final no lo empezó a usar, así que quedó como proyecto personal.

## Qué hace

**Para las clientas** (pensado primero para celular, porque la mayoría llega desde Instagram o WhatsApp):

- Ven los servicios con precio y duración, fotos de trabajos y la ubicación.
- Reservan en pocos pasos: servicio → día → horario libre → nombre y WhatsApp.
- Al confirmar se abre WhatsApp con el mensaje del turno armado para mandarle al negocio.

**Para la dueña** (panel privado en `/admin/`):

- Ve los turnos del día, los próximos y los que faltan confirmar.
- Confirma, reprograma, cancela o marca como realizado cada turno.
- Manda la confirmación y el recordatorio por WhatsApp con un toque.
- Carga turnos a mano para las clientas que escriben por Instagram o llaman.
- Edita servicios, precios, horarios y días sin atención (feriados, vacaciones).

## Cómo funciona por dentro

- **Horarios libres** (`src/slots.js`): cada día de la semana tiene horarios fijos de inicio. Un horario se ofrece solo si el día no está bloqueado, si respeta la anticipación mínima y si no se superpone con otro turno, teniendo en cuenta cuánto dura cada servicio. Todo se calcula en hora de Argentina, esté donde esté el servidor.
- **El turno se guarda antes de abrir WhatsApp.** Antes de guardarlo, el servidor vuelve a verificar que el horario siga libre, por si otra clienta lo tomó mientras tanto. WhatsApp es solo el aviso: si la clienta no manda el mensaje, el turno igual queda registrado.
- **Estados:** pendiente → confirmado → realizado, o cancelado. Los cancelados liberan el horario.
- **Precio guardado en el turno:** cada turno guarda el precio y la duración del servicio al momento de reservar. Si después cambia un precio, los turnos viejos no se modifican.
- **Panel protegido:** la contraseña se guarda con hash, la sesión va en una cookie y hay un límite de intentos de login.

## Tecnologías

Node.js · Express · SQLite · HTML · CSS · JavaScript

Usé el módulo `node:sqlite` que ya viene con Node, así que no hace falta instalar una base de datos aparte. El frontend es HTML, CSS y JavaScript sin frameworks.

## Cómo correrlo

Necesitás **Node.js 22.13 o superior**.

```bash
npm install
cp .env.example .env      # y poné una ADMIN_PASSWORD
npm start
```

- Web: http://localhost:3000
- Panel: http://localhost:3000/admin/ (usuario `admin` y la contraseña que pusiste en `ADMIN_PASSWORD`)

La primera vez se cargan servicios y horarios de ejemplo, que se pueden editar desde el panel.

## Lo que le falta

- Los WhatsApp no se mandan solos: se abre el chat con el mensaje listo y hay que tocar enviar. Para mandarlos automáticamente haría falta la API de WhatsApp Business, que es paga.
- Los recordatorios se mandan a mano desde cada turno.
- No tiene pagos ni señas.
