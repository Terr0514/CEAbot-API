# CEA Bot API 🤖

**CEA Bot** es un asistente de ventas impulsado por inteligencia artificial para **CEA: Control y Elementos de Automatización**, una empresa dedicada a la venta de componentes para automatización industrial (sensores, relevadores, PLCs, fuentes de poder, cables y equipos de redes industriales).

El sistema expone una **API REST construida con Django** que conversa con el cliente, consulta el catálogo de productos en tiempo real desde **Odoo** (vía XML-RPC), detecta oportunidades de venta, captura los datos del cliente y envía automáticamente un correo con el *lead* a un agente de ventas.

> 📌 Proyecto de portafolio: este repositorio documenta el **funcionamiento** del sistema.

---

## 📋 Tabla de contenidos

- [Características](#-características)
- [Arquitectura y flujo](#-arquitectura-y-flujo)
- [Tareas del bot](#-tareas-del-bot)
- [Stack tecnológico](#-stack-tecnológico)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Integración con Odoo](#-integración-con-odoo)
- [Envío de correos (leads)](#-envío-de-correos-leads)
- [Catálogo de productos (`pxc_data.json`)](#-catálogo-de-productos-pxc_datajson)
- [Autor](#-autor)
- [Derechos reservados](#-derechos-reservados)

---

## ✨ Características

- 💬 **Chatbot conversacional** con personalidad de asesor de ventas (*CEA bot*).
- 🔎 **Búsqueda de productos** por nombre o número de parte (SKU), consultando el catálogo real en Odoo.
- 🧠 **Orquestación mediante LLM** (OpenRouter / OpenAI) con instrucciones de sistema que definen el comportamiento del bot.
- 📝 **Captura de datos del cliente**: nombre, correo, teléfono, ciudad de residencia y productos/cantidades.
- 📧 **Envío automático de leads por correo** (Gmail SMTP), con enrutamiento por ciudad (por ejemplo, Monterrey → correo específico).
- 🛠️ **Resolución de dudas técnicas** limitadas al ámbito de automatización industrial y redes industriales.
- 🔐 **Rotación de API keys** (4 llaves de OpenRouter) para balancear el uso.
- 🌐 **CORS habilitado** para consumo desde aplicaciones front-end.

---

## 🏗 Arquitectura y flujo

El bot se apoya en un modelo de lenguaje que devuelve **bloques de texto con un formato exacto**. El backend inspecciona la respuesta del modelo con expresiones regulares y decide qué acción ejecutar.

```
Cliente (front-end)
      │  POST /api/chatbot/  { message, messages[] }
      ▼
┌───────────────────────────┐
│      CeaBot_API (Django)  │
│  ┌─────────────────────┐  │
│  │ 1. Arma el historial │  │
│  │    + prompt sistema  │  │
│  └─────────┬───────────┘  │
│            ▼              │
│   2. LLM (OpenRouter)     │
│            │              │
│            ▼              │
│   3. Regex sobre salida   │
│      ├── BUSCAR_PRODUCTO → Odoo XML-RPC → ficha de producto
│      ├── REGISTRO_CLIENTE → SMTP Gmail  → correo de lead
│      └── (otro)           → respuesta directa del modelo
└───────────────────────────┘
      │  { response }
      ▼
Cliente
```

El backend detecta estos bloques en la salida del modelo con `re.search(...)`:

| Patrón detectado en la salida del LLM | Acción del backend |
|---|---|
| `BUSCAR_PRODUCTO:` / `Producto:` / `producto:` | `buscarByOdoo()` → consulta Odoo y devuelve fichas de producto |
| `REGISTRO_CLIENTE:` | `registrarCliente()` → redacta y envía el correo del lead |
| Cualquier otra respuesta | Se devuelve tal cual al cliente |

---

## 🎯 Tareas del bot

El comportamiento del modelo se define mediante mensajes de sistema que describen tres tareas:

1. **TAREA #1 — Búsqueda de productos.** Cuando el cliente menciona uno o más SKU, el bot responde **únicamente** con el formato:
   ```
   BUSCAR_PRODUCTO: sku1, sku2, sku3
   ```
2. **TAREA #2 — Formato de datos para cotización.** Cuando el cliente proporciona sus datos, el bot responde **únicamente** con el bloque:
   ```
   REGISTRO_CLIENTE:
   Nombre: nombre_del_cliente
   Correo Electronico: correo_del_cliente
   Numero de telefono: numero_de_telefono
   Ciudad de residencia: ciudad
   Productos: [
   SKU1: cantidad
   SKU2: cantidad
   ]
   ```
3. **TAREA #3 — Resolución de dudas técnicas.** Solo responde preguntas de automatización industrial y redes industriales; en caso contrario, declina educadamente.

---

## 🧰 Stack tecnológico

| Componente | Tecnología |
|---|---|
| Framework web | Django 5.2.4 + Django REST Framework 3.16 |
| LLM / Gateway | OpenRouter API (compatible con el SDK de OpenAI) |
| Modelo por defecto | `meta-llama/llama-3.3-70b-instruct:free` |
| ERP | Odoo (integración vía `xmlrpc.client`) |
| Correo | `smtplib` (Gmail SMTP SSL, puerto 465) |
| Base de datos | SQLite (`db.sqlite3`) |
| Configuración | `python-decouple` (variables de entorno) |
| CORS | `django-cors-headers` |
| Servidor de producción | Gunicorn (WSGI) |
| Archivos estáticos | WhiteNoise |

---

## 📁 Estructura del proyecto

```
CEAbot-API/
├── CeaBot/                  # Configuración del proyecto Django
│   ├── settings.py          # Ajustes, apps, middleware, variables de entorno
│   ├── urls.py              # Rutas raíz (admin + /api/)
│   ├── wsgi.py              # Punto de entrada WSGI
│   └── asgi.py              # Punto de entrada ASGI
├── chat/                    # App principal (lógica del chatbot)
│   ├── views.py             # ⭐ CeaBot_API: toda la lógica del bot
│   ├── urls.py              # Ruta /chatbot/
│   ├── models.py            # (vacío) modelos de datos
│   ├── admin.py             # (vacío) registro en el admin
│   ├── apps.py              # Configuración de la app
│   ├── migrations/          # Migraciones de Django
│   └── pxc_data.json        # Catálogo de productos (~294 SKUs con descripción)
├── manage.py                # Utilidad de administración de Django
├── db.sqlite3               # Base de datos SQLite
├── requirements.txt         # Dependencias
└── Procfile                 # Comando de arranque para despliegue
```

---

## 🔌 Integración con Odoo

La clase `CeaBot_API` se autentica contra Odoo usando **XML-RPC** al inicializarse:

```python
self.common = xmlrpc.client.ServerProxy(f'{self.odooURL}/xmlrpc/2/common')
self.uid    = self.common.authenticate(self.odooDB, self.odooUser, self.odooPass, {})
self.models = xmlrpc.client.ServerProxy(f'{self.odooURL}/xmlrpc/object')
```

Al detectar el bloque `BUSCAR_PRODUCTO`, el método `buscarByOdoo()`:

1. Extrae los SKU con una expresión regular.
2. Valida cada SKU contra el patrón `^[.-]?[A-Z0-9]+([./-][A-Z0-9]+)*$`.
3. Ejecuta `search_read` sobre el modelo `product.product` buscando por `name`, y obtiene los campos `name`, `default_code` y `list_price`.
4. Construye una respuesta en texto con los productos encontrados (o el listado de los no encontrados) y solicita los datos del cliente para la cotización.

> 💡 La búsqueda se realiza por el campo `name` del producto en Odoo, que en este contexto corresponde al número de parte (SKU).

---

## 📧 Envío de correos (leads)

Cuando el modelo devuelve el bloque `REGISTRO_CLIENTE:`, el método `registrarCliente()`:

1. Extrae los datos del cliente del bloque.
2. Detecta la ciudad de residencia con una expresión regular.
3. Si la ciudad es **Monterrey / MTY**, redirige el correo a `DEST_MAILMTY`; de lo contrario usa `DEST_MAIL`.
4. Compone el correo (asunto: *"NUEVO LEAD DE VENTA CAPTURADO"*) y lo envía vía **Gmail SMTP SSL** (`smtp.gmail.com:465`).
5. Devuelve al cliente un mensaje de confirmación o de error según el resultado.

---

## 🗂 Catálogo de productos (`pxc_data.json`)

El archivo `chat/pxc_data.json` contiene un catálogo local de aproximadamente **294 productos** con el número de parte como clave y su descripción:

```json
{
  "2866268": {
    "descripcion": "Fuente TRIO-PS/ 1AC/24DC/ 2.5 Fuente trio de 24 VDC a 2.5 Amp de 120/220Vac"
  },
  "2866310": {
    "descripcion": "Fuente TRIO-PS/ 1AC/24DC/ 5 Fuente trio de 24 VDC a 5 Amp de 120/220Vac"
  }
}
```

Este archivo puede usarse como catálogo de respaldo o para búsquedas locales (método `loadData()`), aunque la fuente de datos en producción es Odoo.

---

## 👤 Autor

**Terr0514** — Repositorio: [github.com/Terr0514/CEAbot-API](https://github.com/Terr0514/CEAbot-API)

Proyecto desarrollado para **CEA: Control y Elementos de Automatización**.

---

## ©️ Derechos reservados

© 2026 **CEA: Control y Elementos de Automatización**. Todos los derechos reservados.

El código, la documentación y los recursos de este repositorio son propiedad de CEA y se comparten únicamente con fines de portafolio y demostración. Queda prohibida su reproducción, distribución, modificación o uso total o parcial sin autorización previa y por escrito del titular.
