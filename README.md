# GAPATA: pedidos online para un emprendimiento de comida

Página para tomar pedidos de un emprendimiento gastronómico familiar. El cliente arma su pedido, lo envía por WhatsApp y, al confirmarse, queda registrado en una planilla de Google Sheets.

**Estado:** proyecto personal, todavía sin uso comercial.

## Qué hace

- Formulario de pedido con productos y salsas leídos desde Google Sheets
- Mensaje de WhatsApp armado con un link de confirmación
- Registro del pedido confirmado en la planilla
- Panel de administración para editar productos y salsas

## Stack

Node.js · Express · Google Sheets API · HTML, CSS y JavaScript · Railway

## Decisiones técnicas

- **Google Sheets como base:** el negocio puede ver y editar todo sin aprender una herramienta nueva.
- **Límite de intentos por IP** en el login y en los pedidos.
- **Cabeceras de seguridad** con Helmet y sesión de administrador que vence a las 24 horas.
- **Limitación conocida:** las sesiones y los pedidos sin confirmar viven en memoria y se pierden si se reinicia el servidor.

## Correrlo en local

```bash
cd proy
npm install
npm start
```

Necesita un archivo `proy/.env`:

| Variable | Para qué sirve |
|---|---|
| `SPREADSHEET_ID` | ID de la planilla |
| `SHEET_NAME` | Hoja de pedidos (por defecto, `Pedidos`) |
| `GOOGLE_CREDENTIALS_PATH` o `GOOGLE_CREDENTIALS_JSON` | Credenciales de la cuenta de servicio de Google |
| `ADMIN_PASSWORD` | Contraseña del panel |
| `NUMERO_DUENO` | WhatsApp que recibe los pedidos |
| `BASE_URL` | URL pública del sitio |

---

Desarrollado por [Ramiro Pogulanik](https://github.com/ramiropogulanik2).
