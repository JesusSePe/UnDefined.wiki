# Crear un repositorio

Por lo general vamos a necesitar crear un repositorio para nuestro código cuando empezamos un nuevo proyecto. Por eso este es el primer paso en esta guía para saber utilizar git correctamente.

1. Vamos a inicializar git en local. Es decir, vamos a hacer que git se instale en nuestro proyecto y empiece a registrar todos los cambios que hacemos.

```
git init
```

2. Git por lo general, controlará TODOS los cambios que hagamos. Esto no siempre es bueno. Por ejemplo, no queremos que se publiquen ciertos datos confidenciales como podrían ser el acceso a la base de datos, o cierta información de la estructura del proyecto. Para solventar este problema, existen los archivos .gitignore. Estos informan a git de qué archivos NO debe controlar. Ahora bien, cada proyecto necesitará un archivo diferente, por ello mi recomendación es buscar en internet una estructura adecuada. Pero esto es una guía muy útil, así que adjuntaremos un repositorio dónde ya nos han hecho el trabajo de crear nuestros .gitignore

[.gitignore repository](https://github.com/github/gitignore/tree/master/Global)

3. Ahora git ya está instalado. Vamos a "guardar" los cambios. Este paso se podría comparar con introducir todo dentro de una caja, pero aún no cerramos dicha caja.

`git add .`

4. Una vez hemos finalizado todos los cambios que queremos (por lo general esto será una vez hayamos acabado una especificación o hayamos solventado algún problema), podemos decirle a git que estos cambios que hemos hecho ya están acabados. Siguiendo nuestro ejemplo anterior de la caja, en este paso cerramos y sellamos la caja.

`git commit -m "nuestro mensaje de commit"`

5. Si acabamos de crear el repositorio en local, aún no existirá cómo tal en nuestro GitHub, por tanto, antes de subir nuestro código vamos a crear un repositorio para nuestro proyecto. Para ello, vamos a [crear un repositorio](https://github.com/new). Una vez creado, ejecutamos este comando para vincular nuestro proyecto en local con el repositorio en GitHub.

`git remote add origin https://github.com/username/new_repo`

6. Ahora podemos hacer dos cosas. O bien hacemos más commits, o subimos los que tengamos ya hechos a nuestra rama en remoto.

`git push origin nombre_rama`

`git push -u origin main` (Si es la primera vez que hacemos push al repositorio y aún no existen ramas)

> Para poder hacer push, primero necesitamos un token. Para ello, vamos a [crear un nuevo token](https://github.com/settings/tokens) sólo para nosotros. Es importante guardar este token, pues es el que nos permite poder subir nuestro código a los diferentes repositorios. Este paso no es necesario en caso de utilizar GitHub Desktop. Mi recomendación personal, es guardar el token en un lugar accesible para nosotros pero que a su vez esté protegido. Una recomendación personal es utilizar KeePass. Se nos pedirá este token cada vez que vayamos a hacer push. En caso de que lo perdamos, siempre podemos regenerarlo sin problemas desde la misma página.

> Si esta es la primera vez que trabajamos con git en nuestro ordenador, nos va a pedir identificarnos. Para ello, tendremos que ejecutar los siguientes comandos: <br>
> `git config --global user.name username` <br>
> `git config --global user.email email` 

Con todo esto, ya tenemos nuestro repositorio creado y funcionando al 100%.

# Estructura de ramas.
Git nos permite crear ramas en nuestros repositorios. Las ramas permiten separar el código de manera que toda la parte funcional esté en un sitio, y toda la parte funcional + en desarrollo se encuentre en otro sitio alejado de producción. Aquí está la estructura recomendada para que nuestro repositorio funcione correctamente cuando trabajamos en equipo.

* main -> Esta será la rama de producción. En esta rama **SÓLO HAY CÓDIGO QUE FUNCIONA AL 100%**. Es decir, no se admite código que en desarrollo o que no funcione cómo debiera. 

* prepro -> Esta rama es parecida a producción. Aquí también hay código que funciona al 100%, pero este aún no se encuentra en producción. Es decir, el código funcional se va acumulando en esta rama hasta el momento de la subida a producción.

* integracion -> Esta rama sirve de puente con preproducción (prepro). Aquí se encuentra todo el código en desarrollo. Cada vez que se acaba una funcionalidad, se sube a esta rama para poder comprobar que funciona correctamente. Se llama integración porque de esta rama sale una rama por cada desarrollador, o por cada especificación/funcionalidad en desarrollo. Antes de subir a esta rama, se debe avisar al resto de personas para que no suban nada, pues podría causar conflictos durante la subida. Una vez la especificación actualmente en pruebas sea funcional, se subirá a prepro.

* dev-[nombre] -> Estas serán las ramas de desarrollo. Aquí es dónde se crea todo el código nuevo y se implementan las nuevas funcionalidadaes. Cada vez que se acaba algo, se subirá a integración y posteriormente subir a prepro.

* incidencias -> Esta rama siempre estará al día con main. Se utiliza para en caso de que aparezca un error en producción, trabajar directamente sobre este código (sin tocar producción). Una vez solventada la incidencia, el código se subirá directamente a main (producción), prepro e integracion. 

# Clonar un repositorio
No siempre vamos a empezar nosotros un repositorio desde cero, la mayoría de veces vamos a empezar a trabajar sobre uno ya existente. Por ello, vamos a explicar cómo clonar un repositorio.
1. Vamos a la carpeta dónde queremos guardar el nuevo repositorio. (En el caso de GitHub Desktop tendremos que poner la dirección en el popup que nos aparece)

2. Realizamos el comando `git clone [url-repositorio]` (En el caso de GitHub desktop sólo hay que introducir la url en el popup)

3. git creará dentro de la carpeta actual una nueva carpeta con el nombre del repositorio. Dentro de esta estará todo el proyecto.

> Friendly reminder: Por defecto git clona la rama de master. Si queremos cambiar de rama, tendremos que hacer `git checkout [nombre_rama]`.

# Subiendo contenido a nuestra rama
git por defecto utiliza la rama main para trabajar, pero nosotros no vamos a trabajar directamente sobre esta rama, si no sobre la nuestra de desarrollo. Por ello, el primer comando que vamos a ejecutar antes de empezar a trabajar es `git checkout dev-[nombre]` para así poder asegurarnos de que vamos a trabajar en la rama adecuada.

Una vez hayamos acabado, vamos a subir nuestro código a nuestra rama:

| Comando                                 | Acción                                                  | Motivo      |
| --------------------------------------- |---------------------------------------------------------|-------------|
| git pull                                | Traer el código de nuestra rama                         | Traemos el código de nuestra rama por si alguien hubiese publicado algún cambio en ella. En principio no hace falta, pero no está de más tener precaución.|
| git add .                               | Guardar los cambios en git                              | Le decimos a git que registre los nuevos cambios|
| git commit -m "commit message"          | Almacena los cambios en un "paquete"                    | Git almacena todos los grupos de cambios en commits|
| git push origin dev-[nombre]            | Publicamos y hacemos oficiales nuestros cambios         | Con esto subimos los cambios a GitHub |

> No siempre se tiene que hacer push después de un commit. Se pueden hacer primero varios commits y por ejemplo, al final del día hacer el push. Esto dependerá de la especificación, si alguien del equipo necesita ese código, etc.

# Las subidas a integración
Hemos acabado una nueva especificación. Ahora queremos subirla a integración. ¿Qué hay que hacer?

1. Vamos a bajarnos primero de todo el código que tenemos en integración, y avisaremos a nuestros compañeros para que no suban nada nuevo. Para bajar el código a nuestra rama, tendremos que hacer un merge, pero primero vamos a actualizar todo.
`git pull`

`git merge integracion`

2. Una vez tenemos el código de integración en nuestra rama y funciona correctamente, podremos subir todo a integración. Para ello:

`git checkout integracion` (Nos movemos de rama y vamos a integracion)
`git pull` (Traemos todos los cambios que hay en remoto)
`git merge dev-[nombre]` (Traemos todo el código de nuestra rama)

> La razón por la que primero hacemos merge de integración a nuestra rama y después al revés, es porque si hay algún problema, dejaríamos la rama de integración en un estado en el cual nuestros compañeros no podrán trabajar ni subir código. Siempre es preferible echar atrás el código de una persona a hacerlo con el trabajo de todos. A demás, de esta forma no machacamos los cambios de nuestros compañeros.


# Merge errors.
Si estás leyendo esto, puede ser por dos cosas. O simplemente estás leyendo todo, o te ha surgido algo muy malo. Un error de merge. Esto ocurre cuando nuestro código entra en conflicto con el de nuestros compañeros. Podemos arreglarlo de varias maneras:
## Opción 1:
* Utilizar GitHub Desktop (Sólo Windows)
Si dispones de un ordenador con Windows, puedes utilizar esta herramienta. Resulta muy útil en general para trabajar con git, y simplifica mucho el tratar con los errores de merge.

## Opción 2:
* Utilizar Visual Studio Code
Si utilizamos Visual Studio, nos mostrará dónde se encuentran todos los conflictos del merge, y nos dará la opción de quedarnos con nuestro código, el que traemos, o ambos (o modificar en caso de ser necesario). Visual Studio nos muestra los conflictos de una forma muy visual, por lo que se hace también mucho más cómodo.

## Opción 3:
* Arreglar "a mano"
Si no tenemos GitHub Desktop ni Visual Studio, nos tocará solucionar arreglar los conflictos mediante un editor de texto. Para ello, abriremos los archivos que git nos marque en el conflicto, y buscaremos las marcas en los conflictos que encuentre:

| Marca            | Significado           | ¿Qué hay a continuación?                 |
| ---------------- |:---------------------:| :----------------------------------------|
| <<<<<<< HEAD     | Inicio de conflicto   | El código de nuestra rama.               |
| =======          | Fin de nuestro código | Código que intentamos traer con el merge.|
| >>>>>>> branch-a | Fin del conflicto     | Código que no entra en conflicto.        |


Una vez resuelto el merge, habrá que ejecutar:
* `git add .`
* `git commit -m "mensaje de commit"`

> Dejo aquí una guía de GitHub con más información sobre [cómo solventar merge errors](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/resolving-a-merge-conflict-using-the-command-line).


# Git Submodules
Los submódulos de Git nos permiten añadir un repositorio dentro de otro. Esto nos permite poder modificar un repositorio, y que al actualizar, recuperar los cambios en el resto de repositorios dónde se encuentre. A demás, los submódulos se pueden tratar cómo repositorios independientes, aunque a la hora de añadirlos, actualizar el contenido y realizar ciertas acciones tendremos que utilizar comandos específicos.


| Comando                                 | Acción                                                  |
| --------------------------------------- |:-------------------------------------------------------:|
| git submodule add url path_to_submodule | Crear un submódulo en el path indicado                  |
| git submodule init                      | Iniciar el submódulo y traer el código                  |
| git submodule update                    | Hace pull del submódulo                                 |
| git clone --recurse-submodules          | Hace clone de un proyecto, y init de los submódulos     |
| git pull --recurse-submodules           | Hace pull del repositorio actual y los submódulos       |
| git submodule update --recursive        | Hace pull de todos los submódulos (pero no del proyecto)|

* [Más información sobre submódulos en git (English)](https://gist.github.com/gitaarik/8735255)

# Otras funciones interesantes de git
## Git Stash
Git te permite guardar tus cambios de forma temporal en una rama. Por ejemplo, si estás trabajando en una rama, y repentinamente tienes que cambiar de rama. Tendrías dos opciones, o hacer un commit, o deshacer los cambios. Con stash, guardas los cambios **sin hacer commit**. Por lo que puedes cambiar tranquilamente de rama, trabajar en ella, y recuperar tus cambios al volver. 
* `git stash`: Guarda tus cambios en una rama sin hacer commit
* `git stash pop`: Recupera tus cambios de un stash

[Más información sobre git stash](https://www.atlassian.com/es/git/tutorials/saving-changes/git-stash#re-applying-your-stashed-changes)

## git status
Git status te informa del estado actual del repositorio. Especialmente útil cuando no recuerdas bien si has realizado un commit, o si has hecho `git add .` pero no `git commit`, o si tienes varios commits pero aún no has hecho push, etc. 

Git status también nos informa sobre en qué rama estamos trabajando, lo cuál es muy útil para no subir código a la rama equivocada.

