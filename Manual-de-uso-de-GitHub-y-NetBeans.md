# MANUAL DE USO DE GITHUB Y NETBEANS
NetBeans desde su versión 7.01 incorpora un plugin para tratar con los repositorios "git" sin ningún tipo de problema en este caso usaremos "Github". Esto nos permite tener una copia de nuestro proyecto tanto en nuestro repositorio en la Internet como en nuestra computadora.

## CREAR UN REPOSITORIO EN GITHUB
1. Nos creamos una cuenta en Github. [Clic Aquí](https://github.com/join?source=header-home)
* Si ya tenemos una cuenta en Github. [Clic Aquí](https://github.com/login)
* Procedemos a crear un Nuevo Repositorio como se muestra en la imagen.
![Repositorio1](https://lh5.googleusercontent.com/gUzeO0A092T1vl6RgTZdn5vSS2XPTfT886FJfUyJAaitQmsU_bYvaa2H_9CahdO0K_KrfBK19_GGyB8=w908-h628)

### A continuación te saldra una pantalla como la siguiente:
![Repositorio2](https://lh3.googleusercontent.com/ytWHCcg5JzzxDEIXM6WzTRdDHqmRyogvjupNdZxxIo0TKGpzazPsp4pvit_wJQ5i8fkhxHBOJX-Qkkg=w926-h628)

1. Nombre del Repositorio.
* Descripción del Repositorio. Es opcional.
* Si marcas la casilla se crea un archivo para dar una descripción mas profunda de lo que trata el proyecto.
* Nos permite elegir el lenguaje de programación del proyecto.
* Nos permite elegir un tipo de licencia.
* Crea el repositorio.

**NOTA:** Recomiendo solo poner un nombre, dar una descripción y crear el repositorio. Tal como esta esta en la imagen.

### Después de crear el repositorio te saldrá una pantalla como esta, aquí puedes copiar el link del repositorio para su uso mas adelante:
![Repositorio3](https://lh3.googleusercontent.com/tXcwWux985S14FLi0YjmnIHBp2M0sUNUE0upULjB4C5aapR7-mL0hLN47hLSvrjm5KEg1Vwedzjc_e0=w926-h628)

***
## INICIALIZAR UN REPOSITORIO GIT
***

## VISUALIZACIÓN DE CAMBIOS EN EL EDITOR DE CÓDIGO FUENTE
* **Azul** Indica que las líneas han sido modificados desde la revisión anterior.
* **Verde** Indica que las líneas se han agregado desde la revisión anterior.
* **Red** Indica que las líneas han sido eliminados desde la revisión anterior.

Comandos a usar para aplicar cambios

Existen 4 comandos fundamentales que son los que usaremos mas a menudo:
Commit: Guarda una nueva versión de nuestra copia local la cual podemos etiquetar con el cambio realizado
Push: Nos permite subir nuestra copia local tras un commit a nuestro repositorio. Si quisiéramos subir al repositorio de Quesada, bastaría con cambiar al repositorio donde subimos por el suyo.
Pull: Nos permite obtener cambios de los repositorios del resto de desarrolladores. Para ello basta con decir de que repositorio queremos obtener los datos. Es posible que usando el pull, si tenemos cambios que no aparecen en la versión de la que descargamos, al realizar el merge de ambos repositorios surgan conflictos, los cuales deberemos resolver a mano.
Add: Cuando creemos un fichero nuevo y queramos subirlo al repositorio, bastara con usar add sobre el archivo que queramos subir.
Existen muchos mas comandos que permiten observar cambios en los archivos, nomenclaturas, etc. Si queremos ver la relación con NetBeans podemos visitar esta web: http://netbeans.org/kb/docs/ide/git.html Por ultimo, aquí podemos ver los comandos mas usados:

Git Cheat Sheet