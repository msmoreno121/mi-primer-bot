# Bot de Seguimiento de Gastos Hormiga 🐜💸

Asistente automatizado en **Telegram** diseñado para registrar, clasificar y centralizar los gastos cotidianos ("gastos hormiga") de forma compartida entre dos personas. El proyecto resuelve la pérdida de visibilidad sobre los pequeños consumos diarios, eliminando la carga manual en planillas.

## ✨ Funcionalidades principales
* **Registro inmediato por chat:** Carga rápida de gastos desde el celular mediante mensajes en Telegram.
* **Uso compartido:** Pensado para que dos usuarios alimenten una misma base de datos de forma simultánea.
* **Clasificación automática:** Categorización de cada movimiento según el tipo de consumo.
* **Reporte centralizado:** Sincronización directa con Google Drive para visualizar y analizar el total de gastos.

## 🛠️ Tecnologías utilizadas
* **Lenguaje:** Python
* **Entorno de ejecución:** Thonny IDE
* **Interfaz:** API de Telegram (`pyTelegramBotAPI` / `python-telegram-bot`)
* **Almacenamiento y reportes:** Google Drive API / Google Sheets

## 🚀 Paso a paso: Cómo armarlo y replicarlo

### 1. Crear el bot en Telegram
1. Abrir Telegram y buscar a **@BotFather**.
2. Enviar el comando `/newbot` y seguir las instrucciones para elegir nombre y usuario.
3. Guardar el **Token de acceso** generado (nunca debe hacerse público).

### 2. Configurar Google Drive
1. Crear un proyecto en **Google Cloud Console** y habilitar la API de Google Drive (y Google Sheets, si corresponde).
2. Generar las credenciales de acceso y descargar el archivo JSON (por ejemplo, `credentials.json`).
3. Compartir la carpeta o planilla de destino en Drive con el correo de la cuenta de servicio o autorizar el acceso local en la primera ejecución.

### 3. Preparar el entorno en Thonny
1. Abrir **Thonny** en la computadora.
2. Ir al menú **Herramientas > Gestionar paquetes** e instalar las librerías necesarias para conectar con Telegram y Google Drive.
3. Guardar el código del bot y el archivo de credenciales en la misma carpeta local.

### 4. Ejecución
1. Abrir el script principal en Thonny.
2. Configurar el Token de Telegram (idealmente mediante un archivo `.env` o variable local fuera del código público).
3. Presionar **Ejecutar (F5)** para dejar el bot escuchando mensajes y enviando los reportes a Drive.

## 🔒 Nota de seguridad
Por seguridad, este repositorio no incluye el Token de Telegram ni los archivos de credenciales de Google (`credentials.json` / `token.json`). Para ejecutarlo, cada usuario debe generar sus propias claves.
