# CEA Bot API 🤖

**CEA Bot** es un asistente de ventas impulsado por inteligencia artificial para **CEA: Control y Elementos de Automatización**, una empresa dedicada a la venta de componentes para automatización industrial (sensores, relevadores, PLCs, fuentes de poder, cables y equipos de redes industriales).

El sistema expone una **API REST construida con Django** que conversa con el cliente, consulta el catálogo de productos en tiempo real desde **Odoo** (vía XML-RPC), detecta oportunidades de venta, captura los datos del cliente y envía automáticamente un correo con el *lead* a un agente de ventas.

---

## 📋 Tabla de contenidos

- [Características](#-características)
- [Arquitectura y flujo](#-arquitectura-y-flujo)
- [Stack tecnológico](#-stack-tecnológico)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Requisitos previos](#-requisitos-previos)
- [Variables de entorno](#-variables-de-entorno)
- [Instalación local](#-instalación-local)
- [Ejecución](#-ejecución)
- [Referencia de la API](#-referencia-de-la-api)
- [Integración con Odoo](#-integración-con-odoo)
- [Envío de correos (leads)](#-envío-de-correos-leads)
- [Catálogo de productos (`pxc_data.json`)](#-catálogo-de-productos-pxc_datajson)
- [Despliegue](#-despliegue)
- [Solución de problemas](#-solución-de-problemas)
- [Notas y limitaciones conocidas](#-notas-y-limitaciones-conocidas)
- [Autor](#-autor)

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

### Tareas definidas en el *system prompt*

El comportamiento del modelo se define mediante mensajes de sistema que describen tres tareas:

1. **TAREA #1 — Búsqueda de productos.** Cuando el cliente menciona uno o más SKU, el bot debe responder **únicamente** con el formato:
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

El backend detecta estos bloques con `re.search(...)`:

| Patrón detectado en la salida del LLM | Acción del backend |
|---|---|
| `BUSCAR_PRODUCTO:` / `Producto:` / `producto:` | `buscarByOdoo()` → consulta Odoo y devuelve fichas de producto |
| `REGISTRO_CLIENTE:` | `registrarCliente()` → redacta y envía el correo del lead |
| Cualquier otra respuesta | Se devuelve tal cual al cliente |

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
│   ├── asgi.py              # Punto de entrada ASGI
│   └── .gitignore
├── chat/                    # App principal (lógica del chatbot)
│   ├── views.py             # ⭐ CeaBot_API: toda la lógica del bot
│   ├── urls.py              # Ruta /chatbot/
│   ├── models.py            # (vacío) modelos de datos
│   ├── admin.py             # (vacío) registro en el admin
│   ├── apps.py              # Configuración de la app
│   ├── tests.py             # (vacío) pruebas
│   ├── migrations/          # Migraciones de Django
│   └── pxc_data.json        # Catálogo de productos (~294 SKUs con descripción)
├── manage.py                # Utilidad de administración de Django
├── db.sqlite3               # Base de datos SQLite
├── requirements.txt         # Dependencias (principal)
├── requeriments.txt         # Dependencias (variante/legacy)
└── Procfile                 # Comando de arranque para despliegue
```

---

## ✅ Requisitos previos

- **Python 3.10+** (el proyecto se ha desarrollado con Python 3.12).
- Acceso a una instancia de **Odoo** con API XML-RPC habilitada.
- Una o varias **API keys de OpenRouter**.
- Una cuenta de **Gmail** con *contraseña de aplicación* (App Password) para el envío de correos.
- `pip` y (recomendado) `virtualenv` / `venv`.

---

## 🔑 Variables de entorno

El proyecto lee credenciales con `python-decouple`. Crea un archivo **`.env`** en la raíz del proyecto (está excluido en `.gitignore`) con las siguientes variables:

```env
# --- API keys de OpenRouter (rotación) ---
API_KEY1=sk-or-v1-xxxxxxxxxxxxxxxxxxxx
API_KEY2=sk-or-v1-xxxxxxxxxxxxxxxxxxxx
API_KEY3=sk-or-v1-xxxxxxxxxxxxxxxxxxxx
API_KEY4=sk-or-v1-xxxxxxxxxxxxxxxxxxxx

# --- Conexión con Odoo ---
ODOO_URL=https://tu-instancia.odoo.com
ODOO_DB=nombre_de_la_base_de_datos
ODOO_USER=usuario_odoo
ODOO_PASSWORD=contraseña_odoo

# --- Correo (Gmail) ---
CEA_MAIL=ceabot@tudominio.com      # Remitente
CEA_PASS=contraseña_de_aplicacion  # App Password de Gmail
DEST_MAIL=agente.ventas@cea.com    # Destino por defecto
DEST_MAILMTY=agente.mty@cea.com    # Destino para Monterrey (MTY)
```

> ⚠️ **Importante:** nunca subas el archivo `.env` al repositorio. Verifica que esté listado en `.gitignore`.

| Variable | Descripción |
|---|---|
| `API_KEY1`…`API_KEY4` | Llaves de OpenRouter; se elige una al azar por petición para distribuir la carga. |
| `ODOO_URL` | URL base de la instancia de Odoo. |
| `ODOO_DB` | Nombre de la base de datos de Odoo. |
| `ODOO_USER` / `ODOO_PASSWORD` | Credenciales de Odoo para autenticación XML-RPC. |
| `CEA_MAIL` | Cuenta remitente de los correos. |
| `CEA_PASS` | Contraseña de aplicación de la cuenta remitente. |
| `DEST_MAIL` | Correo del agente de ventas por defecto. |
| `DEST_MAILMTY` | Correo del agente para la zona de Monterrey. |

---

## ⚙️ Instalación local

```bash
# 1. Clonar el repositorio
git clone https://github.com/Terr0514/CEAbot-API.git
cd CEAbot-API

# 2. Crear y activar un entorno virtual
python3 -m venv .venv
source .venv/bin/activate        # En Windows: .venv\Scripts\activate

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Crear el archivo .env con las variables (ver sección anterior)

# 5. Aplicar migraciones
python manage.py migrate

# 6. (Opcional) Crear un superusuario para el admin
python manage.py createsuperuser
```

---

## ▶️ Ejecución

### Servidor de desarrollo

```bash
python manage.py runserver
```

La API quedará disponible en `http://127.0.0.1:8000/`.

### Servidor de producción (Gunicorn)

```bash
gunicorn CeaBot.wsgi
```

El `Procfile` ya define el comando de arranque:

```
web: gunicorn CeaBot.wsgi
```

---

## 📡 Referencia de la API

### `POST /api/chatbot/`

Endpoint principal del chatbot. Recibe el mensaje del usuario y, opcionalmente, el historial de conversación.

**Encabezados**

```
Content-Type: application/json
```

**Cuerpo de la petición**

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `message` | `string` | Sí | Mensaje actual del usuario. |
| `messages` | `array` | No | Historial previo de la conversación (formato compatible con OpenAI). |

```json
{
  "message": "Busco el producto 1883390",
  "messages": [
    { "role": "user", "content": "Hola" },
    { "role": "assistant", "content": "¡Hola! Soy CEA bot..." }
  ]
}
```

**Respuesta exitosa — `200 OK`**

```json
{
  "response": "Estos son los productos que podrias estar buscando:\n\nNumero de Parte: ...\nPrecio por Unidad: ...\n..."
}
```

**Errores**

| Código | Descripción |
|---|---|
| `400 Bad Request` | No se recibió el campo `message`. Cuerpo: `{ "error": "No se recivio un mensaje de parte del usuario" }` |
| `500 Internal Server Error` | Error al procesar la respuesta. Cuerpo: `{ "error": "<detalle>" }` |

**Ejemplo con `curl`**

```bash
curl -X POST http://127.0.0.1:8000/api/chatbot/ \
  -H "Content-Type: application/json" \
  -d '{"message": "Busco el producto 1883390", "messages": []}'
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

## 🚀 Despliegue

El proyecto está preparado para desplegarse en **Render** (o cualquier plataforma que respete un `Procfile`):

- **Build command:** `pip install -r requirements.txt && python manage.py migrate`
- **Start command:** `gunicorn CeaBot.wsgi` (definido en el `Procfile`).
- Configura **todas las variables de entorno** en el panel de la plataforma.
- El dominio de producción debe estar incluido en `ALLOWED_HOSTS` (actualmente: `ceabot-api.onrender.com`).

---

## 🛠 Solución de problemas

| Síntoma | Causa probable | Solución |
|---|---|---|
| `decouple.UndefinedValueError` al arrancar | Falta una variable en `.env` | Verifica que todas las variables de la sección anterior estén definidas. |
| `Error de conexion: ...` en consola | Credenciales/URL de Odoo incorrectas | Revisa `ODOO_URL`, `ODOO_DB`, `ODOO_USER` y `ODOO_PASSWORD`. |
| No se envían correos | Contraseña de Gmail inválida | Usa una **App Password**, no la contraseña normal de la cuenta. |
| `NameError: name 'json' is not defined` | El método `loadData()` usa `json` sin importarlo | Añade `import json` en `chat/views.py` si usas esa función. |
| Productos no encontrados | El SKU no existe en Odoo o no coincide con `name` | Verifica el número de parte en Odoo. |
| Error 400 en la API | Falta el campo `message` en el cuerpo | Envía siempre el campo `message`. |

---

## ⚠️ Notas y limitaciones conocidas

Estas observaciones son relevantes para quien mantenga el proyecto:

- **`SECRET_KEY` y `DEBUG` están en el código** (`settings.py`). Para producción, muévelos a variables de entorno y establece `DEBUG = False`.
- **`CORS_ALLOW_ALL_ORIGINS = True`** permite peticiones desde cualquier origen; en producción conviene restringir a dominios conocidos.
- **Existen dos archivos de dependencias** (`requirements.txt` y `requeriments.txt`) con contenidos ligeramente distintos. Se recomienda unificarlos y conservar `requirements.txt`.
- El **historial de mensajes** se mantiene en el objeto de la vista (`self.messages`), por lo que el estado depende del ciclo de vida de la instancia y se completa con el `messages` enviado por el front-end.
- La carpeta `.venv` y archivos `__pycache__` aparecen versionados en el repositorio; idealmente deberían excluirse con `.gitignore`.

---

## 👤 Autor

**Terr0514** — Repositorio: [github.com/Terr0514/CEAbot-API](https://github.com/Terr0514/CEAbot-API)

Proyecto desarrollado para **CEA: Control y Elementos de Automatización**.
