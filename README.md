<picture>
  <source media="(max-width: 768px) and (prefers-color-scheme: dark)" srcset="assets/cabecera-movil-dark.svg">
  <source media="(max-width: 768px)" srcset="assets/cabecera-movil-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/cabecera-dark.svg">
  <img src="assets/cabecera-light.svg" width="100%" alt="Ivo Hagemann. Automatizaciones y agentes de IA que quitan trabajo manual. Estudia Ingeniería de Software en la URJC y es cofundador de LogicLoops.">
</picture>

Me siento con quien tiene el problema, busco dónde se le va el tiempo y diseño el sistema que lo resuelve. A veces es un flujo de n8n, a veces un agente de IA y a veces una aplicación web.

**[Escríbeme por LinkedIn](https://www.linkedin.com/in/ivo-hagemann-martinez/)** · [LogicLoops](https://www.linkedin.com/company/logicloops-automatizaciones/) · [Mis insignias de Google Cloud](https://www.skills.google/public_profiles/53e17e92-93da-4c59-aeb2-074ef9d6a6f4)

## Lo que he construido

<table>
<tr>
<td width="50%" valign="top">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/inventario-dark.svg"><img src="assets/inventario-light.svg" width="100%" alt="Animación: las existencias de un producto bajan del límite y llega un aviso por Telegram"></picture>

### Inventario para UPM MotoStudent

Cada producto tiene su **código QR**, que abre un formulario para actualizarlo. Si queda poco, el sistema **avisa al equipo**, y el bot lleva la lista de la compra. Hecho con LogicLoops.

<img src="assets/tec-n8n.svg" height="26" alt="n8n">
<img src="assets/tec-telegram.svg" height="26" alt="Telegram">

</td>
<td width="50%" valign="top">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/organizacion-dark.svg"><img src="assets/organizacion-light.svg" width="100%" alt="Animación: una orden escrita se convierte en una tarea en Notion y Google Calendar"></picture>

### [Mi sistema de organización](#cómo-funciona-mi-sistema-de-organización)

Sincroniza la universidad con Notion y Google Calendar, y entiende **órdenes en lenguaje natural** por unos 0,0000162 € cada una.

<img src="assets/tec-n8n.svg" height="26" alt="n8n">
<img src="assets/tec-notion.svg" height="26" alt="Notion">
<img src="assets/tec-google-calendar.svg" height="26" alt="Google Calendar">
<img src="assets/tec-telegram.svg" height="26" alt="Telegram">

</td>
</tr>
<tr>
<td width="50%" valign="top">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/agente-dark.svg"><img src="assets/agente-light.svg" width="100%" alt="Animación del bucle del agente: pensar, actuar, observar"></picture>

### [Agente de IA con MCP](https://github.com/IvoDev14/personal-agent)

Programado **sin frameworks de alto nivel**, para entender qué pasa por debajo. Añadir una herramienta es añadir un archivo de configuración.

<img src="assets/tec-python.svg" height="26" alt="Python">
<img src="assets/tec-mcp.svg" height="26" alt="MCP">
<img src="assets/tec-gemma.svg" height="26" alt="Gemma">

</td>
<td width="50%" valign="top">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/wrap-dark.svg"><img src="assets/wrap-light.svg" width="100%" alt="Animación: barras con los mensajes, la racha y los emojis de un chat"></picture>

### [Wrap Your Life](https://wrapyourlife.com)

Convertirá un chat de WhatsApp en un resumen visual, **sin que el chat salga del navegador**. Primera versión en desarrollo.

<img src="assets/tec-react.svg" height="26" alt="React">
<img src="assets/tec-typescript.svg" height="26" alt="TypeScript">
<img src="assets/tec-vite.svg" height="26" alt="Vite">
<img src="assets/tec-tailwind.svg" height="26" alt="Tailwind CSS">
<img src="assets/tec-cloudflare.svg" height="26" alt="Cloudflare">

</td>
</tr>
</table>

Con LogicLoops desarrollamos además un producto de gestión para autoescuelas, con panel web y bot de WhatsApp.

## Con qué trabajo

**IA y agentes**

<img src="assets/tec-mcp.svg" height="34" alt="MCP">
<img src="assets/tec-google-adk.svg" height="34" alt="Google ADK">
<img src="assets/tec-gemma.svg" height="34" alt="Gemma">
<img src="assets/tec-claude-code.svg" height="34" alt="Claude Code">

**Automatización**

<img src="assets/tec-n8n.svg" height="34" alt="n8n">
<img src="assets/tec-notion.svg" height="34" alt="Notion">
<img src="assets/tec-telegram.svg" height="34" alt="Telegram">
<img src="assets/tec-gmail.svg" height="34" alt="Gmail">
<img src="assets/tec-google-calendar.svg" height="34" alt="Google Calendar">

**Desarrollo**

<img src="assets/tec-python.svg" height="34" alt="Python">
<img src="assets/tec-typescript.svg" height="34" alt="TypeScript">
<img src="assets/tec-java.svg" height="34" alt="Java">
<img src="assets/tec-c.svg" height="34" alt="C">
<img src="assets/tec-react.svg" height="34" alt="React">
<img src="assets/tec-tailwind.svg" height="34" alt="Tailwind CSS">
<img src="assets/tec-postgresql.svg" height="34" alt="PostgreSQL">
<img src="assets/tec-sqlite.svg" height="34" alt="SQLite">
<img src="assets/tec-cloudflare.svg" height="34" alt="Cloudflare">

## Cómo funciona mi sistema de organización

Copiaba a mano las fechas de la universidad en mi calendario, así que lo automaticé. Un modelo ligero detecta qué quiero hacer y n8n se encarga del resto.

<details>
<summary><b>Ver el diagrama</b></summary>

```mermaid
flowchart LR
    M["Calendario de la universidad"] --> N["n8n"]
    N --> NO["Notion"]
    N --> GC["Google Calendar"]
    N -->|"avisos"| T["Bot de Telegram"]
    T -->|"lenguaje natural"| J["Detección de intención con Jev"]
    J --> N
```

</details>

## Formación y retos

| Cuándo | Qué |
| :-- | :-- |
| Marzo 2026 | [Seis insignias de Google Cloud](https://www.skills.google/public_profiles/53e17e92-93da-4c59-aeb2-074ef9d6a6f4) sobre creación de agentes con ADK |
| Marzo 2026 | Human Up, programa de innovación con 20 participantes |
| Octubre 2025 | DATAthon del DATAfórum Justicia, en León |
| Marzo 2025 | Ganador del reto de Macas en el II Hackathon URJC |

También hago un [visualizador de algoritmos de búsqueda](https://github.com/IvoDev14/guia_IC_ingenieria_software_2026) para estudiar Ingeniería del Conocimiento paso a paso.
