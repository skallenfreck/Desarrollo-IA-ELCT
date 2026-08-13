# Configuración del Proyecto

Sigue estos pasos para preparar el entorno de desarrollo y ejecutar el proyecto.

## 1. Crear los archivos del proyecto

Dentro de la carpeta del proyecto crea los siguientes archivos:

- `app_gemini.py`
- `prueba_entorno.py`

La estructura inicial debe quedar así:

```
Desarrollo-IA-ELCT/
│
├── app_gemini.py
├── prueba_entorno.py
├── requirements.txt
└── README.md
```

---

## 2. Crear el archivo `requirements.txt`

Crea un archivo llamado `requirements.txt` y agrega las librerías necesarias para el proyecto.

Ejemplo:

```txt
google-genai
python-dotenv
```

> Si el proyecto requiere versiones específicas, inclúyelas en este archivo.

---

## 3. Crear el entorno virtual

Desde la terminal, ubicado en la carpeta del proyecto, ejecuta:

```bash
python -m venv venv
```

Este comando creará una carpeta llamada `venv`, donde se instalarán todas las dependencias del proyecto de forma aislada.

---

## 4. Activar el entorno virtual

### En Windows (PowerShell)

```powershell
.\venv\Scripts\Activate.ps1
```

Si PowerShell muestra un error indicando que la ejecución de scripts está deshabilitada, ejecuta una sola vez:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

Confirma con **Y** y vuelve a ejecutar:

```powershell
.\venv\Scripts\Activate.ps1
```

Cuando el entorno esté activo, la terminal mostrará algo similar a:

```text
(venv) PS C:\Ruta\Del\Proyecto>
```

---

## 5. Instalar las dependencias

Con el entorno virtual activo, instala todas las librerías definidas en el archivo `requirements.txt`:

```bash
pip install -r requirements.txt
```

Una vez finalice la instalación, el proyecto estará listo para ejecutarse.

---

## 6. Ejecutar la aplicación principal

Con el entorno virtual aún activo, ejecuta el archivo principal del proyecto:

```bash
python app_gemini.py
```

Si deseas probar únicamente que el entorno y las librerías fueron instalados correctamente, puedes ejecutar:

```bash
python prueba_entorno.py
```

---

## Verificar la instalación (Opcional)

Puedes comprobar que todas las librerías quedaron instaladas ejecutando:

```bash
pip list
```

También puedes verificar la versión de Python que está utilizando el entorno virtual:

```bash
python --version
```

Si ambos comandos funcionan correctamente y los archivos se ejecutan sin errores, la configuración del proyecto se realizó exitosamente.