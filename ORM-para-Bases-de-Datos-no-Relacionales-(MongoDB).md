## ORM:
Permite convertir los datos de tus objectos en un formato correcto para poder guardar la información en una base de datos
(mapeo) creándose una base de datos virtual donde los datos que se encuentran en nuestra aplicación, quedan vinculados a la base de datos (persistencia).

Actualmente el uso de ORM ha implicado un avance muy importante dentro de la ingeniería de software. Evitar la escritura directa de SQL dentro de nuestro código y utilizar una capa intermedia entre los datos y nuestra aplicación, nos permite enfocar nuestro tiempo y esfuerzo en aspectos más importantes como la optimización y seguridad del software.

Dentro del desarrollo de nuestra aplicación hemos utilizada una Bases de Datos no relacional, el cual se enfoca en que no es necesario aplicar un ORM dentro de esta, pero como en los últimos años se ha puesto de moda aplicar un ORM, nos hemos enfoca en buscar y investigar que ORM han sido desarrollados para la base de datos MongoDB. Dentro de las principales herramientas tenemos:

* **Mongoengine**: Este ORM esta desarrolo en lenguaje Python y esta pensado y diseñado al estilo del ORM de Django.
* **Spring Data MongoDB:** La forma más fácil de encontrar compatibles es confiar en la lista de materiales de Spring Data, en un proyecto de Maven, se declara las dependencias en el <dependencyManagement />sección de su pomXML, de la siguiente manera:

![Dependencias](https://github.com/JoseGuarnizo/Proyecto-Aplicaciones/blob/master/imagenes/6.PNG)

![Dependencias](https://github.com/JoseGuarnizo/Proyecto-Aplicaciones/blob/master/imagenes/7.PNG)

* **Hibernate OGM:** Permite integrar de una manera bastante transparente JPA con el mundo NoSQL, para entender un poco mas de como es la comunicación con el MongoDB se demuestra en la siguiente figura:

![Comunicación](https://github.com/JoseGuarnizo/Proyecto-Aplicaciones/blob/master/imagenes/8.PNG)

**Integrar hibernate ogm a mongodb**:
En un proyecto Maven incorporar las siguientes dependecias en el pomXML, de la siguiente manera:

![Dependencias](https://github.com/JoseGuarnizo/Proyecto-Aplicaciones/blob/master/imagenes/9.PNG)

**Crear un archivo XML llamado persistence.XML**
Dentro de este archivo se debe agregar lo siguiente:

![Persistence](https://github.com/JoseGuarnizo/Proyecto-Aplicaciones/blob/master/imagenes/10.PNG)

Una vez incorporado y modificados los archivos mencianados ya podremos utilizar el Hibernate OGM para MongoDB




