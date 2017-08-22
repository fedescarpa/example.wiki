Comandos básicos de Bash
========================

Antes de arrancar, podemos notar que al abrir la consola, aparece algo parecido a esto: `federico@DESKTOP-538S3NF:~$`.
Eso raro, que tiene la forma `usuario@maquina:ruta$` es lo que vamos a llamar [prompt](https://es.wikipedia.org/wiki/Prompt).
Por defecto, inicia en la ruta `~`.

Ahora sí, veamos los comandos más usados de `bash`:

* `ls -la`: Lista los archivos y carpetas que se encuentran en el directorio en el que estás parado.

  ```bash
  federico@DESKTOP-538S3NF:~$ ls -la
  total 12
  drwxr-xr-x 2 federico federico    0 jul  2 04:28 .
  drwxr-xr-x 2 root     root        0 dic 31  1969 ..
  -rw------- 1 federico federico  404 ago 14 00:24 .bash_history
  -rw-r--r-- 1 federico federico  220 mar 20 18:42 .bash_logout
  -rw-r--r-- 1 federico federico 3636 jun 19 17:06 .bashrc
  -rw-r--r-- 1 federico federico  675 mar 20 18:42 .profile
  drwx------ 2 federico federico    0 ago 21 18:36 .w3m
  ```

* `mkdir «nombre» -v`: Crea una carpeta llamada «nombre» en el directorio en el que estás parado.

  ```bash
  federico@DESKTOP-538S3NF:~$ mkdir trabajo-practico -v
  mkdir: se ha creado el directorio «trabajo-practico»
  ```
  > _Nota_: el parámetro `-v` se puede omitir, pero si lo sacamos no veremos el mensaje que el directorio fue creado. Si no creés que fue creado, podés hacer un `ls -la` y corroborarlo.

* `cd «nombre»`: Crea una carpeta llamada «nombre» en el directorio en el que estas parado.

  ```bash
  federico@DESKTOP-538S3NF:~$ cd trabajo-practico
  federico@DESKTOP-538S3NF:~/trabajo-practico$
  ```
  > _Nota_: Fijarse como cambia el prompt, ahora nos encontramos parados en la ruta `~/trabajo-practico`

* `echo "«texto»" >> «nombre»`: Crea o agrega la línea «texto» al archivo «nombre».

  ```bash
  federico@DESKTOP-538S3NF:~/trabajo-practico$ echo "esta es la primera línea" >> README.txt
  federico@DESKTOP-538S3NF:~/trabajo-practico$
  ```
  > _Nota_: Este comando no muestra ninguna salida por pantalla. Para ver que el archivo fue creado podés hacer `ls -la`.

* `cat «archivo»`: muestra por pantalla el contenido del archivo «archivo».

  ```bash
  federico@DESKTOP-538S3NF:~/trabajo-practico$ cat README.txt
  esta es la primera línea
  federico@DESKTOP-538S3NF:~/trabajo-practico$
  ```

* `rm «archivo» -v`: borra el archivo llamado «archivo».

  ```bash
  federico@DESKTOP-538S3NF:~/trabajo-practico$ rm README.txt -v
  «README.txt» borrado
  federico@DESKTOP-538S3NF:~/trabajo-practico$
  ```
  > _Nota_: el parámetro `-v` se puede omitir, pero si lo sacamos no veremos el mensaje que el archivo fue borrado. Si no creés que fue borrado, podés hacer un `ls -la` y corroborarlo.
  > Para borrar un directorio puede hacerce `rm -rf «directorio»`, pero ojo, esto borra la carpeta y todos los archivos dentro de la misma.

Estos son los principales comandos a usar en bash. Hay _muchos mucho más_, pero los vas a ir descubriendo de a poco.

Ante la duda, podés hace `man «comando»` y esto te muestra el manual para que veas como usar dicho comando. Para salir del manual apretá la letra `q`.