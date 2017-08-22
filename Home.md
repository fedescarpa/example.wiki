# Yet Another GIT Tutorial

## Un poco de cultura general

### ¿Qué es GIT?

Es un software de control de versiones diseñado por Linus Torvalds.

### ¿Para qué me sirve?

* Compartir el código con otras personas.
* Tener un historial de los cambios realizados en el código.

## Mucha teoría ¡vamos a usarlo!

### ¿Cómo lo instalo?

* En Linux

  ```bash
  sudo apt-get install git
  ```

* En Mac

  ```bash
  brew install git
  ```

* En Windows

  * Si tenés Windows 10 con el plugin de la consola de Ubuntu integrada, podes abrirla y correr el mismo comando que la consola de Linux

    ```bash
    sudo apt-get install git
    ```

  * Si no tenés Windows 10 o no tenés ganas de hacer lo que dice el punto anterior, podes instalar [git bajándolo desde la página web](https://git-scm.com). Esto instalará una consola llamada **Git Bash**.

> Cualquiera de las formas usadas para instalar **Git** hace que ya puedan usarlo desde la consola. Dicha consola corre comandos `bash`, si no estas canchero con los comandos básico, podes mirarlos [acá](https://github.com/fedescarpa/example/wiki/Bash-101). ¿Cómo saber si esta todo bien instalado? Abrimos la consola y corremos el comando `git --version`.

### ¿Y esto como funciona?

1. Creas/borras/modificas archivos en una carpeta asociada a un repositorio.
1. Seleccionas los archivos que van a ser parte de un commit.
1. Confirmas el commit para agregarlo al repositorio.
1. Subis los commits de tu repositorio local al repositorio remoto.

![repository-states](https://user-images.githubusercontent.com/1039278/29548039-36c6959c-86d4-11e7-805c-3b4edad838ea.png)

### Despacio cerebrito, vas muy rápido 

#### ¿Commit? 

Un commit es un conjunto de cambios en tus archivos que decidiste que tenían que ser versionados **_juntos_**, además le ~~podes~~ tenes que poner una descripción para que sepas qué cambiaste.

#### ¿Repositorio?

Un Repositorio es el lugar donde van a estar todos los commits que forman parte de tu historial.

##### Pero dijiste repositorio local y remoto ¿cuál es la diferencia?

Git trabaja con un repositorio **local** que está en tu equipo, donde vas a ir agregando tus commits y uno **remoto** del cual podes subir tus commits o bajarte commits que haya subido otra persona.

### La verdad no te entendí ¿ahora qué hago?

1. Ya tenes instalado Git y, la primera vez que lo usas, vas a tener que configurar tu nombre completo y tu email con los siguientes comandos:

  ```bash
  git config --global user.name  "TU NOMBRE"
  git config --global user.email "TU DIRECCION DE EMAIL"
  ```

1. Si vas a trabajar en grupo necesitás un repositorio remoto al cual todos los integrantes tengan acceso. Hay varios servicios para esto, tres de los más conocidos son:

    * [Github](https://github.com) - Personalmente el que más me gusta
      * Cómo crear un [repositorio](https://help.github.com/articles/create-a-repo).
      * Si sos alumno de una entidad educativa, podes pedir [repositorios privados](https://education.github.com).
    * [Bitbucket](https://bitbucket.com)
      * Repositorios privados con límite de 5 usuarios.
    * [Gitlab](https://gitlab.com/)
      * Repositorios privados sin restricciones.

1. Una vez creada la cuenta y un repositorio en alguno de estos servicios, tenés que bajarte la información del repositorio remoto a tu computadora. Para eso vamos a utilizar el comando `git clone «url_repositorio_remoto»`

  ```bash
  federico@DESKTOP-538S3NF:~$ git clone https://github.com/fedescarpa/example.git
  Cloning into 'example'...
  remote: Counting objects: 3, done.
  remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
  Unpacking objects: 100% (3/3), done.
  Checking connectivity... done.
  https://github.com/fedescarpa/example.git
  ```
  > _Nota_: Una vez realizado esto, habrá una carpeta con el mismo nombre que el repositorio remoto, allí se encontrará nuestro repositorio local y es donde podrás crear/modificar/eliminar archivos para versionarlos.

#### ¿Y ahora qué hacemos dentro de esa carpeta?

* Agregar, modificar o eliminar tus archivos.

  > Nota: Una carpeta vacía no se puede comitear. Debe tener al menos un archivo

* Saber si hay cambios que aún no commiteaste: `git status`

  ```bash
  federico@DESKTOP-538S3NF:~/example$ git status
  On branch master
  Your branch is up-to-date with 'origin/master'.

  Changes not staged for commit:
    (use "git add <file>..." to update what will be committed)
    (use "git checkout -- <file>..." to discard changes in working directory)

          modified:   README.md

  Untracked files:
    (use "git add <file>..." to include in what will be committed)

          foo.txt

  no changes added to commit (use "git add" and/or "git commit -a")
  ```

  > _Nota_: Prestá atención a las ayudas que da git cuando ejecutas un comando.

* Decirle qué cambios hechos hasta el momento sobre un archivo deberían ser commiteados: `git add «archivo»`

  ```bash
  federico@DESKTOP-538S3NF:~/example$ git add foo.txt
  federico@DESKTOP-538S3NF:~/example$ git status
  On branch master
  Your branch is up-to-date with 'origin/master'.

  Changes to be committed:
    (use "git reset HEAD <file>..." to unstage)

          new file:   foo.txt

  Changes not staged for commit:
    (use "git add <file>..." to update what will be committed)
    (use "git checkout -- <file>..." to discard changes in working directory)

          modified:   README.md
  ```

* Realizar el commit de los archivos a los que previamente le hiciste _git add_, haces: `git commit -m "MENSAJE"`

  ```bash
  federico@DESKTOP-538S3NF:~/example$ git commit -m "Agregando el archivo foo.txt"
  [master 2fbe591] Agregando el archivo foo.txt
  1 file changed, 1 insertion(+)
  create mode 100644 foo.txt
  ```

* Ver el historial de commits hechos hasta ahora, para esto tenes el comando: `git log`

  ```bash
  federico@DESKTOP-538S3NF:~/example$ git log
  commit 2fbe59175f2c0b038a2cd38d8568240e528fa022
  Author: Federico Scarpa <fedescarpa@gmail.com>
  Date:   Tue Aug 22 00:20:11 2017 -0300

      Agregando el archivo foo.txt

  commit 11980301cdc31eb4589c24734170678b55e74f8f
  Author: Federico Scarpa <fedescarpa@users.noreply.github.com>
  Date:   Mon Aug 21 23:13:12 2017 -0300

      Initial commit
  ```

* Hasta ahora sólo hicimos cambios manipulando nuestro repositorio local pero, en algún momento tengo que llevar mis cambios al repositorio remoto para que mis compañeros puedan ver lo que hice. Para hacer eso, solo debemos correr el siguiente comando: `git push origin HEAD`

  ```bash
  federico@DESKTOP-538S3NF:~/example$ git push origin HEAD
  Username for 'https://github.com': fedescarpa
  Password for 'https://fedescarpa@github.com':
  Counting objects: 4, done.
  Delta compression using up to 8 threads.
  Compressing objects: 100% (2/2), done.
  Writing objects: 100% (3/3), 321 bytes | 0 bytes/s, done.
  Total 3 (delta 0), reused 0 (delta 0)
  To https://github.com/fedescarpa/example.git
    1198030..2fbe591  HEAD -> master
  ```

  > _Nota 1_: Hay formas de evitar poner el usuario y la contraseña cada vez que corramos el comando `push`. Esa forma queda fuera del alcance de este apunte. Pero el que quiera configurarlo puede leerlo desde [este link](https://help.github.com/articles/connecting-to-github-with-ssh/).
  >
  > _Nota 2_: Hay veces que este comando puede fallar, eso se debe a que algún compañero subió cambios antes que vos, por lo que antes de re-ejecutar este comando tenés que ejecutar el comando que sigue en el próximo item.

* ¿Y si quiero bajarme cambios que hayan hecho mis compañeros? Fácil, sólo tenes que correr el comando `git pull`

  ```bash
  federico@DESKTOP-538S3NF:~/example$ git pull
  remote: Counting objects: 3, done.
  remote: Compressing objects: 100% (3/3), done.
  remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
  Unpacking objects: 100% (3/3), done.
  From https://github.com/fedescarpa/example
    2fbe591..cf91a5d  master     -> origin/master
  Updating 2fbe591..cf91a5d
  Fast-forward
  foo.txt | 2 +-
  1 file changed, 1 insertion(+), 1 deletion(-)
  ```

  > _Nota_: Al hacer `pull` puede ser que se generen conflictos. Ese tema tampoco será aboradado por este apunte.

#### ¿Y ahora si terminamos con GIT?

Mmmm, no. Tiene muchas más herramientas, pero con esto te va a alcanzar para trabajar.

> Nota: Nunca hacer:
>
> * `git «comando de git cualquiera» -f`.
> * `git «comando de git cualquiera» --force`.
> * Borrar la carpeta `.git` que se autogenera.
> * Borrar el repositorio y clonarlo de nuevo si no te salen las cosas.

