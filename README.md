# Módulo 1 · Registro de tutores y animales

Sistema municipal de tenencia responsable de mascotas · TI3043.

## Cómo ejecutar (Windows, PowerShell)

URL: https://modulo-1-registro-de-tutores-y-animales.onrender.com

Stack: Python 3.12, Flask, MongoDB Atlas e interfaz HTML con Bootstrap.

1.	Abre tu terminal (Powershell)
2.	Instala Git en caso de no tenerlo instalado, copia y pega esto en tu terminal:  “winget install --id Git.Git -e --source winget”. Una vez terminada la instalación reinicia la powershell.
3.	Ya abierta, cambia a la carpeta donde quieres probar el proyecto, ejemplo: cd onedrive\escritorio
4.	Una vez dentro de la carpeta deseada clona el repositorio en tu maquina con: “git clone https://github.com/pabloRojasT/Modulo_1_registro_de_tutores_y_animales.git” y entra a la carpeta del repositorio: “cd Modulo_1_registro_de_tutores_y_animales”
5.	Antes de seguir abre la carpeta: 
Modulo_1_registro_de_tutores_y_animales que acabamos de crear, y crea 1 archivo de texto llamado “.env” dentro de este archivo pega: “NUCLEO_URL=https://nucleo-tr.onrender.com” y “MONGO_URI=<cadena de conexión de MongoDB Atlas>” (se necesita obtener el MONGO_URI con algun integrante debido a que contiene las claves privadas de mongodb) en otra línea, guarda los cambios y borra el .txt del archivo: env.txt = “.env” y acepta las condiciones.
6.	Vuelve a la terminal y levanta el entorno virtual con el comando “Python.exe -m venv .venv”
7.	Activa el entorno virtual con:  “.venv/Scripts/activate” ,
En caso de error copiar y pegar esta línea de texto: “Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser” y volver a activar el scripts para el entorno virtual: “.venv/Scripts/activate”
8.	Ya dentro del entorno virtual (‘.venv’ al lado izquierdo de color verde) procedemos a instalar las dependencias con: “pip install -r requirements.txt”
9.	Ya con las dependencias instaladas procedemos a levantar nuestra instancia con:  “flask run”
10. Finalmente, en la parte Running on, aparecerá una HTTP con terminación en 5000, presiona Ctrl y dale click para ingresar a la página del repositorio.
11. La clave común de los usuarios de prueba está publicada en la página del núcleo (https://nucleo-tr.onrender.com). 

## usuarios de prueba por perfil

| Perfil | RUT de prueba | Para qué se usa en el módulo |
| --- | --- | --- |
| `vecino` | `11111111-1` (Carolina Rojas Pizarro) | HU-01: Registrar datos del tutor legal. |
| `comunitario` | `13333333-9` (Patricia Muñoz Lagos) | HU-05 / RN-03: Inscribir un animal bajo la categoría "comunitario" vinculándolo a un responsable adulto sin tutor particular. |
| `veterinario` | `15555555-6` (Dra. Valentina Herrera Díaz) | HU-04: Registrar el código de microchip de 15 dígitos en la ficha de la mascota, transitando el estado a `con_microchip`. |
| `funcionario` | `17777777-3` (Claudia Vega Morales) | HU-05: Gestión de inscripción de animales comunitarios asignando el RUT del vecino responsable. |
| `jefatura` | `19999999-0` (María José Salinas Ruiz) | Consultar cualquier ficha de animal registrada en la comuna (`GET /api/registro/animales/{animalId}`). |
| `admin` | `21222222-4` (Admin Sistema) | Pruebas de administración general y ejecución de todos los verbos HTTP (`POST`, `GET`, `PATCH`, `PUT`) sobre las rutas `/api/registro/`. |
| `vecino` (con prohibición) | `9876543-3` | Comprobar el bloqueo por prohibición de tenencia (RN-04, error `409`). |

## SHA del commit

SHA completo del commit: 1ef07a5e4bb5452b69bd8dfa5150d0a951763d78

## enlace video y presentacion

link del video: https://youtu.be/gwff7f2LhJ8

link de presentacion: https://inacapmailcl-my.sharepoint.com/:p:/g/personal/pablo_rojas123_inacapmail_cl/IQASatL7EyXXRIg0WSgK9Rf6AaFn2_B6VUvkcMiI16uY6_c?e=o9n1ZT


## tabla de las historias de usuario

| ID | Historia | Responsable | Estado |
| --- | --- | --- | --- |
| HU-01 | Como tutor, quiero registrar mis datos, para ser el tutor legal de mi mascota. | pabloRojasT | Funciona |
| HU-02 | Como tutor, quiero crear la ficha de mi mascota con sus datos, para formalizar su existencia en el municipio. | DavidAndradeRodriguez | Funciona |
| HU-03 | Como módulo vecino, quiero consultar la API del Módulo 1 mediante un animalId, para obtener los datos de la mascota. | Jhojan1231231 | Funciona |
| HU-04 | Como veterinario municipal, quiero registrar el código de microchip en la ficha del animal, para identificarlo permanentemente. | Yamir-Rojo | Funciona |
| HU-05 | Como funcionario, quiero inscribir un animal bajo la categoría "comunitario", para llevar control de la población sin tutor. | Bastianjvr6 | Funciona |
| HU-06 | Como veterinario municipal, quiero actualizar el estado de un animal a "Fallecido", para mantener el registro comunal al día. | MatiasCortesXD | Funciona |





