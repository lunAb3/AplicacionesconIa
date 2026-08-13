# Conexión con la API de Gemini

Script en Python que se conecta al modelo gemini-3-flash-preview a través del SDK google-genai, envía una consulta y muestra la respuesta generada por el modelo.

Este proyecto fue desarrollado como parte del curso *"Desarrollo de aplicaciones con IA"*.

## 📋 Requisitos previos

- Python 3.9 o superior instalado
- Una API Key de Gemini, obtenida en [Google AI Studio](https://aistudio.google.com/apikey)
- Conexión a internet

## ⚙️ Creación del entorno virtual

Se recomienda trabajar dentro de un entorno virtual para aislar las dependencias del proyecto.

*Crear el entorno virtual:*

bash
python -m venv venv


*Activar el entorno virtual:*

- En Windows (CMD o PowerShell):
  bash
  venv\Scripts\activate
  

- En macOS / Linux:
  bash
  source venv/bin/activate
  

Cuando el entorno esté activo, verás el prefijo (venv) al inicio de la línea de comandos.

## 📦 Instalación de dependencias

Este proyecto utiliza las siguientes librerías:

- google-genai — SDK oficial de Google para interactuar con los modelos Gemini
- python-dotenv — Carga de variables de entorno desde un archivo .env

Crea un archivo requirements.txt con el siguiente contenido:


google-genai
python-dotenv


Luego instala las dependencias con:

bash
pip install -r requirements.txt


## 🔑 Configuración del archivo .env

El script obtiene la API Key desde una variable de entorno, por lo que es necesario crear un archivo .env en la raíz del proyecto con el siguiente contenido:


GEMINI_API_KEY=tu_clave_api_aqui


Reemplaza tu_clave_api_aqui por la clave generada en Google AI Studio.

> ⚠️ *Importante:* nunca subas el archivo .env a un repositorio público. Agrégalo a tu archivo .gitignore:
>
> 
> venv/
> .env
> __pycache__/
> 

## ▶️ Ejecución del script

Con el entorno virtual activado y las dependencias instaladas, ejecuta:

bash
python nombre_del_script.py


Reemplaza nombre_del_script.py por el nombre real del archivo (por ejemplo, main.py o conexion_gemini.py).

### Salida esperada

El script imprimirá en consola:

1. Un mensaje indicando que se está conectando con el motor de Gemini.
2. La respuesta generada por el modelo, en la que este se presenta brevemente como asistente de IA del curso.
3. En caso de error (por ejemplo, clave API inválida o ausente), se mostrará un mensaje descriptivo del problema.

## 🖼️ Evidencia de ejecución

A continuación se muestra una captura de pantalla de la ejecución exitosa del script, incluyendo la respuesta recibida desde la API:

![Evidencia de ejecución del script](./evidencia_ejecucion.png)

> Reemplaza evidencia_ejecucion.png por el nombre real del archivo de imagen que subas a la carpeta del proyecto, o ajusta la ruta según donde la guardes (por ejemplo, dentro de una carpeta img/ o assets/).

## 📁 Estructura del proyecto


proyecto/
├── venv/                     # Entorno virtual (no se sube al repositorio)
├── .env                       # Variables de entorno (no se sube al repositorio)
├── .gitignore
├── requirements.txt
├── nombre_del_script.py
├── evidencia_ejecucion.png    # Captura de la ejecución
└── README.md


## 📝 Notas

- El modelo utilizado en este ejemplo es gemini-3-flash-preview. Puedes cambiarlo por otro modelo disponible según tus necesidades.
- Si obtienes un error de autenticación, verifica que la variable GEMINI_API_KEY esté correctamente definida en el archivo .env y que la clave sea válida.

## evidencia
![Evidencia de ejecución](image.png)