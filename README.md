# 💬 Chat Básico Cliente-Servidor con Sockets y Base de Datos

## 📋 Descripción

Este proyecto implementa un sistema de chat básico en **Python** utilizando sockets TCP/IP. Múltiples clientes pueden conectarse a un servidor central que recibe los mensajes, los almacena en una base de datos **SQLite** y envía confirmaciones de recepción.

El objetivo es comprender la programación sobre redes y aplicar buenas prácticas de modularización y manejo de errores.

---

## 🚀 Características

- **Servidor multi-cliente:** Manejo de conexiones simultáneas usando `threading`.
- **Base de datos SQLite:** Almacena los mensajes con fecha, hora e IP del cliente.
- **Confirmación de recepción:** El servidor responde a cada cliente con un mensaje del tipo `Mensaje recibido: <timestamp>`.
- **Interfaz en consola:** Cliente simple y fácil de usar.
- **Manejo de errores:** Desconexiones, base de datos inaccesible, puerto ocupado.
- **Código comentado:** Explicación de configuraciones y funciones clave.

---

## 📁 Estructura del Proyecto

```
chat-cliente-servidor/
├── servidor.py        # Servidor de chat con sockets y base de datos
├── cliente.py         # Cliente de chat en consola
├── chat_mensajes.db   # Base de datos SQLite (se crea automáticamente)
└── README.md          # Documentación del proyecto
```

---

## 📊 Esquema de Base de Datos

La base de datos SQLite contiene una tabla llamada `mensajes` con los siguientes campos:

| Campo        | Tipo     | Descripción                           |
|--------------|----------|---------------------------------------|
| id           | INTEGER  | Identificador único autoincremental   |
| contenido    | TEXT     | Contenido del mensaje enviado         |
| fecha_envio  | DATETIME | Fecha y hora en que se envió el mensaje |
| ip_cliente   | TEXT     | Dirección IP del cliente              |

---

## 🔧 Requisitos

- Python 3.6 o superior
- Librerías estándar de Python:
  - `socket`
  - `sqlite3`
  - `threading`
  - `datetime`

---

## ⚡ Instalación y Uso

1. **Clonar o descargar el proyecto**
   ```bash
   git clone https://github.com/tuusuario/chat-cliente-servidor.git
   cd chat-cliente-servidor
   ```

2. **Ejecutar el servidor**

   En una terminal:
   ```bash
   python servidor.py
   ```

   Salida esperada:
   ```
   ==================================================
   🚀 INICIANDO SERVIDOR DE CHAT
   ==================================================
   ✅ Base de datos 'chat_mensajes.db' inicializada correctamente
   🌐 Socket inicializado en localhost:5000
   🔊 Servidor escuchando en localhost:5000
   ⏳ Esperando conexiones de clientes...
   📋 Presiona Ctrl+C para detener el servidor
   ```

3. **Ejecutar el cliente**

   En otra terminal:
   ```bash
   python cliente.py
   ```

   Salida esperada:
   ```
   🔄 Iniciando cliente de chat...
   ✅ Conectado exitosamente al servidor localhost:5000

   ==================================================
   💬 CLIENTE DE CHAT INICIADO
   ==================================================
   📝 Escribe tus mensajes (escribe 'salir' para terminar)
   --------------------------------------------------
   Tú:
   ```

4. **Enviar mensajes**

   - Escribe un mensaje en el cliente y presiona Enter.
   - El servidor recibe el mensaje, lo guarda en la base de datos y responde con un timestamp.
   - El cliente muestra la confirmación recibida.
   - Escribe `salir` para cerrar la conexión.

---

## 🔨 Funcionalidades Implementadas

### Servidor (`servidor.py`)
- ✅ Inicialización del socket: configuración TCP/IP en `localhost:5000`.
- ✅ Gestión de múltiples clientes: uso de `threading` para concurrencia.
- ✅ Persistencia en base de datos: inserción en `chat_mensajes.db`.
- ✅ Confirmación al cliente: `"Mensaje recibido: <timestamp>"`.
- ✅ Manejo de errores: puerto ocupado, base inaccesible, desconexiones.

### Cliente (`cliente.py`)
- ✅ Conexión al servidor.
- ✅ Envío de mensajes múltiples en un loop interactivo.
- ✅ Recepción de respuestas del servidor.
- ✅ Condición de salida al escribir `"salir"`.
- ✅ Manejo de errores: servidor no disponible, conexión perdida.

---

## 🛠️ Manejo de Errores

El proyecto contempla los siguientes casos:

- **Puerto ocupado:** el servidor informa si `localhost:5000` ya está en uso.
- **Base de datos inaccesible:** manejo de excepciones de SQLite.
- **Desconexión de clientes:** cierra la conexión limpiamente.
- **Mensajes vacíos:** evita almacenar entradas inválidas.
- **Interrupción manual (Ctrl+C):** detención segura del servidor.

---

## 👨‍💻 Autor

**Nicolás Lautaro Lanselota**  
📧 Email: nicolaslautaro22@gmail.com  
📅 Entrega: 07/09/2025