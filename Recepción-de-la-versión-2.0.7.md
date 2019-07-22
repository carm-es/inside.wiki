
# Rama para la versión 2.0.7

Este documento describe la secuencia de pasos realizados para subir los fuentes de la versión 2.0.7 de Inside, de acuerdo al [protocolo de recepción de proyectos del estado](https://github.com/carm-es/csvstorage/wiki/Recepci%C3%B3n-de-proyectos-del-Estado).

El primer paso, consistirá en descargar los fuentes de la versión 2.0.7 de Inside desde [la web de CTT](https://administracionelectronica.gob.es/ctt/inside/descargas), a nuestro equipo: ```~/Descargas/inside-src-2-0-7.zip```

El segundo paso, consistirá en crear un fork a nuestra cuenta de GitHub del proyecto [https://github.com/carm-es/inside](https://github.com/carm-es/inside). Una vez creado, trabajaremos sobre él, y las entregas a ```carm-es/inside``` se harán mediante *pull-request* desde nuestro fork.


## Clone inicial y creación de la nueva rama

Como resulta que el proyecto ```carm-es/inside```, ya estaba inicializado sin seguir el *protocolo de recepción*, procederemos de la siguiente forma:

* Realizar el clone inicial, desde nuestro fork:

```
cd checkout
git clone https://github.com/carm-es/inside.git
cd inside

git status 
```

* Por defecto estaremos situados en la rama ```master```, por lo que crearemos una nueva rama llamada ```original-2.0.7``` *(como nos indica el protocolo)*. Como tendrá el mismo contenido que el master, lo borramos todo...

```
git checkout -b original-2.0.7
rm -fr * 

git add resources_2-0-7-x
git add load-tables 
git add inside-web 
git add inside-util-web
git add inside-services
git add inside-remision-nube
git add inside-mvn-base 
git add inside-model 
git add inside-integration-cmis
git add inside-cliente-firma
git add infofirma-service
git add eeutil-client
git add README.md 

git status
```


* Ahora, descomprimir el fuente ```inside-src-2-0-7.zip```:

```
unzip ~/Descargas/inside-src-2-0-7.zip
mv inside-src_2.0.7/* . 
rmdir inside-src_2.0.7/
```


* Siguiendo el protocolo, añadiremos al licencia EUPL, similar a la del proyecto ```carm-es/csvstorage```

```
wget https://raw.githubusercontent.com/carm-es/csvstorage/master/LICENSE
git add LICENSE
```


* Y hacer lo propio con los ficheros .gitignore y .gitattributes
```
wget https://raw.githubusercontent.com/carm-es/csvstorage/master/.gitignore
git add .gitignore

wget https://raw.githubusercontent.com/carm-es/csvstorage/master/.gitattributes
git add .gitattributes -f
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

Una vez formateado el código, deberemos ser capaces de construir un ```pom.xml``` capaz de compilar todo el proyecto. Para ello, deberemos bucear en el código fuente de la aplicación y de la documentación técnica del proyecto, con el objetivo de descubrir como compilar el código fuente, con los mínimos cambios posibles. 

Para el caso de *Inside*, como ya se había hecho ese trabajo previo, y se habían publicado las dependencias estáticas en la rama ```mvn-repo```, bastará con crear un fichero ```pom.xml``` con el siguiente contenido, que lo único que hace es fijar el repositorio donde poder encontrar las dependencias no públicas *(la rama ```mvn-repo```)* y llamar al ```pom.xml``` real del proyecto.

```
<?xml version="1.0" encoding="UTF-8" ?>

<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	 xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
 <modelVersion>4.0.0</modelVersion>
   <groupId>es.mpt.dsic</groupId>
   <artifactId>wrapper-inside-mvn-base</artifactId>
   <version>2.0.7</version>
   <packaging>pom</packaging>

   <description>Wrapper en la raíz para compilar el proyecto</description>

   <repositories>
     <repository>
       <releases>
         <enabled>true</enabled>
         <updatePolicy>never</updatePolicy>
       </releases>
       <snapshots>
         <enabled>true</enabled>
         <updatePolicy>never</updatePolicy>
       </snapshots>
       <id>maven-carm-es-inside-remote-repos</id>
       <name>repo-carm-es-inside-remote-repos</name>
       <url>https://raw.githubusercontent.com/carm-es/inside/mvn-repo</url>
     </repository>	    
     <repository>
       <snapshots>
         <enabled>false</enabled>
       </snapshots>
       <id>central</id>
       <name>Central Repository</name>
       <url>http://repo.maven.apache.org/maven2</url>
     </repository>
   </repositories>

   <modules>
     <module>fuentes/inside-mvn-base</module>
   </modules>     
</project>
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
 git commit -m "Recepción de la versión 2.0.7
Código fuente de la versión 2.0.7, tal y como se liberó el código fuente en el CTT, y después de haber aplicado el [Protocolo de recepción de proyectos del Estado](https://github.com/carm-es/csvstorage/wiki/Recepci%C3%B3n-de-proyectos-del-Estado)"

 # Publicar la rama en el Fork remoto 
 git push --set-upstream origin original-2.0.7

```

[[imagenes/Pantallazo001.png]]
