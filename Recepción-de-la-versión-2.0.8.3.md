
Este documento describe la secuencia de pasos realizados para subir los fuentes de la versión 2.0.8.3 de Inside, de acuerdo al [protocolo de recepción de proyectos del estado](https://github.com/carm-es/csvstorage/wiki/Recepci%C3%B3n-de-proyectos-del-Estado), y basándonos en la [recepción de la versión 2.0.7](Recepción-de-la-versión-2.0.7).

El proceso comenzará descargando los fuentes de la versión 2.0.8.3 de Inside desde [la web de CTT](https://administracionelectronica.gob.es/ctt/inside/descargas), a nuestro equipo: ```~/Descargas/inside-src-2-0-8-3-rev2.zip```

El segundo paso, consistirá en crear un fork a nuestra cuenta de GitHub del proyecto [https://github.com/carm-es/inside](https://github.com/carm-es/inside). Una vez creado, trabajaremos sobre él, y las entregas a ```carm-es/inside``` se harán mediante *pull-request* desde nuestro fork.


## Clone inicial y creación de la nueva rama

El proyecto ```carm-es/inside``` no se inicializó siguiendo el *protocolo de recepción*, pero ya dispone de una rama sobre la que se hizo la recepción de la versión 2.0.7, y partiremos de ella para aplicar el protocolo:

* Realizar el clone inicial, desde nuestro fork:

```
cd checkout
git clone https://github.com/carm-es/inside.git
cd inside

git status 
```

* Por defecto estaremos situados en la rama ```master```, por lo que nos cambiaremos a la ```original-2.0.7```, y desde ella, crearemos una nueva rama llamada ```original-2.0.8``` *(como sugiere el protocolo)*. Se supone que esta nueva versión será similar a la que vamos a recibir, por ello eliminaremos casi todo:

```
git checkout original-2.0.7
git checkout -b original-2.0.8

rm fuentes LICENSE_EUPL_1.1.pdf licenses README_src.txt resources Web-Services-Externos whatsNew_2.0.7.txt -fr
```


* Ahora, descomprimir el fuente ```inside-src-2-0-8-3-rev2.zip```:

```
unzip ~/Descargas/inside-src-2-0-8-3-rev2.zip
mv inside-src_2.0.8.3_rev2/* . 
rmdir inside-src_2.0.8.3_rev2/
```


## Estilo del código fuente

Una vez preparada la rama en la que tendremos la nueva versión del código fuente, empezaremos el proceso de formateo y limpieza del código fuente, tal y como describe el protocolo.

```
cp /etc/maven/pom.xml .
``` 

Como inside incluye todo tipo de ficheros, limitaremos el parseador para que no procese los siguientes tipos, añadiendo el siguiente bloque al fichero ```pom.xml```:

```
<exclude>**/*.*css</exclude> 
<exclude>**/*.wsdl</exclude> 
<exclude>**/*.xml</exclude> 
```

Y después de ello, lanzar el formateo del código:

```
mvn net.revelc.code.formatter:formatter-maven-plugin:format
```

Para revisar qué cambios a aplicado, podemos realizar diferentes comandos:

```
 # Listar todo...
 diff -Nru ../original ../modificado 

 # Resumen de lo cambia
 diff -Nru ../original ../modificado  | grep '^diff '

 # Resumen de lo que no es .JAVA...
 diff -Nru ../original ../modificado  | grep '^diff ' | grep -v '.java' 

 # Resumen de lo que no es ni .java, ni .js, ni .json , ni todo lo que hay en el directorio target/ de maven... 
 diff -Nru ../original ../modificado  | grep '^diff ' | grep -v '.java'  | grep -v '.js'  | grep -v '.json' | grep -v '/target/' 

 # Listar todas las extensiones del proyecto...
 find -type f -exec basename {} \; | perl -ne 'print "$1" if($_=~m/.+(\.[^\.]+)\s*$/);' | sort -u

```


Formatear los ```pom.xml``` *(y en general todos los xml)* para quitar los retornos de carro de Windows

```
find . -type f -name "*.xml" -exec dos2unix {} \; 
```



Revisar si aún quedan ficheros en formato NO-UTF8...

```
find * -type f -exec file --mime-encoding {} \; \
| grep -v ': utf-8' \
| grep -v ': binary' \## Estilo del código fuente
| grep -v ': us-ascii'
```

Después de evaluar el resultado de esta ejecución y la misma sobre el fuente original, se detecta de que no hay ficheros .java en formato NO-UTF8, por lo que se decide no modificar ninguno ni aplicar ningún Workarround sobre los fuentes originales: Todos los ficheros que quedan en formato NO-UTF8 son .properties que dejaremos tal cual.

Acabada esta fase, y según el protocolo se puede eliminar el ```pom.xml``` que nos sirvió para formatear el código.


## Compilación del proyecto original

Una vez formateado el código, a partir del ```pom.xml``` que desarrollamos para la versión 2.0.7, incrementaremos la versión **a 2.0.8.3** y procederemos a intentar compilar el proyecto.

```
  <groupId>es.mpt.dsic</groupId>
  <artifactId>wrapper-inside-mvn-base</artifactId>
  <version>2.0.8.3</version>
```

Para esta versión, será necesario añadir nuevas dependencias a la rama ```mvn-repo```, que encontraremos en el WAR distribuible del ministerio, al descomprimirlo. Para añadirla, nos situaremos en el directorio donde clonamos el proyecto ```carm-es/inside``` y ejecutaremos:


```
# Cambiar de rama
git checkout mvn-repo

# Retroceder un directorio...
cd ..

# Instalar dependencia
mvn install:install-file -DgroupId=es.mpt.dsic -DartifactId=remision-nube-client -Dversion=1.1 -Dpackaging=jar -DlocalRepositoryPath=inside -Dfile=DIR_WAR_DESCOMPRIMIDO/WEB-INF/lib/remision-nube-client-1.1-SNAPSHOT.jar

# Volver al directorio del clone...
cd inside
git status

git add es/mpt/dsic/remision-nube-client

git commit -m "Añadida dependencia remision-nube-client-1.1
Se añade dependencia que se necesita para poder compilar la versión 2.0.8.3"

# Ahora enviar esto a GitHub (a la rama: mvn-repo)
git push origin mvn-repo

# ...y volver a la rama en la que estábamos trabajando...
git checkout original-2.0.8
```


Luego, simplemente ejecutar las veces que sean necesarias el comando:

```
mvn clean package
```

...hasta que funcione y se genere el fichero ```fuentes/inside-web/target/inside.war```.



## Entrega de cambios GIT

Llegado este punto, se asume que se tiene el proyecto preparado, formateado según el protocolo, y compilable, listo para ser entregado:

```
 # Añadir todos los ficheros que hemos cambiado,
 git add *

 # Commitear los cambios
 git commit -m "Recepción de la versión 2.0.8.3
Código fuente de la versión2.0.8.3, tal y como se liberó el código fuente en el CTT, y después de haber aplicado el [Protocolo de recepción de proyectos del Estado](https://github.com/carm-es/csvstorage/wiki/Recepci%C3%B3n-de-proyectos-del-Estado)"

 # Publicar la rama en el Fork remoto 
 git push --set-upstream origin original-2.0.8

```

[[imagenes/Pantallazo002.png]]
