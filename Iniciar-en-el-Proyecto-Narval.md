# Uso de GitHub
Para llevar el control de versiones del **Proyecto Narval** se va a utilizar la herramienta [GitHub](github.com).
Para usar el proyecto y poder hacer modificaciones por favor siga los siguientes pasos:

## Crear una copia del proyecto
En este paso vamos a hacer una copia del repositorio padre en nuestro propio repositorio de GitHub.
- Ingrese al proyecto [padre](https://github.com/sys-narval/Narval).
- Dale click al botón _Fork_.
- Copia el proyecto en tu repositorio.

## Clonar el proyecto en el ordenador
En este paso vamos a descargar la copia del proyecto que hicimos para poder trabajar en ella y hacerle cambios.
- Abrimos la copia del proyecto que acabamos de crear.
- Damos click al botón _Clone/Download_ y elegimos la opción _Clone_.
- Seleccionamos el metodo SSH y copiamos la URL que nos muestra.
- Abrimos [Git Bash](https://gitforwindows.org/) en nuestro ordenador y navegamos a la carpeta donde deseamos copiar el proyecto.
- Una vez en la carpeta ingresamos el siguiente comando: ```git clone <URL> ```

## Configurar la sincronía con el repositorio padre
En este paso vamos a agregar el repositorio padre a la copia local para poder estar en sincronía.
-Ingresamos a la carpeta local que contiene nuestro proyecto y abrimos la terminal de Git Bash desde ahi (click derecho y "Abrir Git Bash Aqui")
- Con el comando ``` git remote -v ``` podemos ver todos los repositorios que tiene el git configurado.
- Añadimos el repositorio remoto ``` git remote add upstream <URL_PADRE> ```

