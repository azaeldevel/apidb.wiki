Creación rápida de API.

La manara mas rapida es usando el comando **./apidbgen** con la siguiente salida en pantalla
**Nombre de projecto**:test10
**Directorio de projecto**:testdir10
**Tipo de Servidor de DB**:mysql
**Servidor**:192.168.0.101
**Puerto de servidor**:3306
**Nombre de Base de Datos**:business.alpha
**Usuario**:develop
**Conatraseña**:123456
Generando atributos para...
Generando codigo...

La actual version solo es capz de generar codigo a parter de una base de datos MySQL y como resultado genera codigo C++ por lo que estos parametros estan implicitos.

`test10` es el nombre del projecto y tambie será el nombre del namespace para el api generado, el nombre de archivo y ostros identificadores internos asi que procure utilizar e solo letras y numero.

`testdir10` el directorio en donde se generará los archivos.

Los restantes parametros son los correspondientes a la base de datos, la cual como antes mencionamos deven ser los paramatros para la conexion al servidor MySQL.