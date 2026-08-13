# Conexión con la API de Gemini

Proyecto desarrollado para realizar una conexión con la API de Google Gemini mediante Python y realizar una petición al modelo de inteligencia artificial.

## Descripción

Este proyecto permite establecer una conexión con la API de Gemini utilizando la librería oficial `google-genai`. La API Key se almacena mediante variables de entorno para evitar exponer información sensible dentro del código fuente.

Al ejecutar el programa, se realiza una petición a Gemini y se muestra en la terminal la respuesta generada por el modelo.

## Requisitos

Antes de ejecutar el proyecto se necesita tener instalado:

* Python 3
* Visual Studio Code
* Una cuenta de Google
* Una API Key de Gemini
* Conexión a Internet

## 1. Clonar el repositorio

Clonar este repositorio desde GitHub:

```bash
git clone URL_DEL_REPOSITORIO
```

Después, ingresar a la carpeta del proyecto:

```bash
cd gemini-api
```

## 2. Crear el entorno virtual

En Windows ejecutar:

```bash
python -m venv venv
```

En macOS o Linux:

```bash
python3 -m venv venv
```

Esto creará un entorno virtual llamado `venv`.

## 3. Activar el entorno virtual

En Windows:

```bash
.\venv\Scripts\Activate
```

En macOS o Linux:

```bash
source venv/bin/activate
```

Cuando el entorno esté activo, debería aparecer `(venv)` al inicio de la línea de comandos.

## 4. Seleccionar el intérprete de Python en VS Code

En Visual Studio Code:

1. Presionar `Ctrl + Shift + P`.
2. Buscar **Python: Select Interpreter**.
3. Seleccionar el intérprete correspondiente al entorno virtual.

En Windows normalmente será similar a:

```text
./venv/Scripts/python.exe
```

## 5. Instalar las dependencias

Con el entorno virtual activado, ejecutar:

```bash
pip install google-genai python-dotenv
```

También se pueden instalar las dependencias utilizando el archivo `requirements.txt`:

```bash
pip install -r requirements.txt
```

## 6. Configurar la API Key de Gemini

Crear un archivo llamado `.env` en la raíz del proyecto:

```text
GEMINI_API_KEY=Tu_Clave_Aqui
```

Reemplazar `Tu_Clave_Aqui` por la API Key obtenida desde Google AI Studio.

**Importante:** no publicar ni compartir la API Key. El archivo `.env` debe estar incluido en `.gitignore` para evitar subir la clave al repositorio de GitHub.

## 7. Ejecutar el programa

Con el entorno virtual activado, ejecutar:

```bash
python app_gemini.py
```

El programa realizará la conexión con la API de Gemini y mostrará en la terminal la respuesta generada por el modelo.

## 8. Resultado esperado

Al ejecutar el programa se debe mostrar un mensaje indicando que se está realizando la conexión y posteriormente la respuesta recibida desde Gemini.

Ejemplo:

![alt text](image.png)

## 9. Evidencia de ejecución

A continuación se debe agregar una captura de pantalla donde se evidencie la ejecución correcta del programa y la respuesta recibida desde la API de Gemini.

![Evidencia de ejecución](evidencia-gemini.png)

> Reemplazar `evidencia-gemini.png` por el nombre de la imagen que se agregue al repositorio.

## Tecnologías utilizadas

* Python
* Google Gemini API
* Google GenAI SDK
* python-dotenv
* Visual Studio Code
* Git y GitHub

## Seguridad

La API Key es información privada. Por seguridad:

* No incluir la API Key directamente en `app_gemini.py`.
* No subir el archivo `.env` a GitHub.
* Utilizar variables de entorno para almacenar las credenciales.
* No compartir públicamente la API Key.

## Autor

Proyecto académico — Desarrollo de aplicaciones con IA.
