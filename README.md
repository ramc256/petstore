# Petstore API Testing con Postman
Este repositorio contiene un conjunto de pruebas automatizadas para la Petstore API, diseñada para validar los flujos principales de gestión de mascotas, usuarios y pedidos.

# Requisitos Previos
Antes de comenzar, asegúrate de tener instalado:

# Postman Desktop App o cuenta en Postman Web.
Instalación y Configuración
Clona el repositorio:

# Bash
git clone https://github.com/ramc256/petstore.git
cd petstore
Importar a Postman:

# Abre Postman y haz clic en Import.
Arrastra los archivos .json que se encuentran en este repositorio (la Colección y el Environment).

# Seleccionar el Entorno:

En la esquina superior derecha de Postman, asegúrate de seleccionar el entorno cargado QA API - Petstore -Rosa Medina para que las variables como {{baseUrl}} funcionen correctamente.

# Ejecución de las Pruebas
Desde la Interfaz de Postman (Runner)
Haz clic derecho sobre la colección " QA API - Petstore -Rosa Medina"

# Datos de Prueba
En el proyecto se incluye un archivo "data.json" con datos externos, puedes cargarlo en el Postman Runner seleccionando Select File en la sección "Data".


# Prueba tecnica

Ejercicio técnico para QA Auto API
En caso de no tener conocimientos de APIs, no hace falta que rellenes esta parte, pero si quieres intentarlo, ¡adelante! Si tienes experiencia, esta prueba es toda para ti.

Dado el swagger ubicado en https://petstore.swagger.io/ y la colección que incluimos adjunta, completa con la información que consideres necesaria para realizar los siguientes ejercicios:



Caso de prueba 1: 
Crea el usuario 1047 maricarmen_perez con el resto de datos con variables dinámicas (pre-request script).



Caso de prueba 2: 
Consulta el usuario creado a través de variable global.



Caso de prueba 3: 
Guarda ejemplos de todas las posibles respuestas de pet/findbystatus.



Caso de prueba 4: 
Actualiza el usuario 1047 con la contraseña 654321 y el teléfono 600000000.



Caso de prueba 5: 
Incluye en el GET de usuario, los tests que consideres necesarios.



Deberás enviarnos la colección de Postman y el entorno, te recomendamos subirlos a un repositorio y enlazar aquí la URL.



¡Mucha suerte!
