# Creación rápida de API.
<br>
La manara mas rapida es usando el comando **./apidbgen** con la siguiente salida en pantalla<br>
<b>Nombre de projecto</b>:test10<br>
<b>Directorio de projecto</b>:testdir10<br>
<b>Tipo de Servidor de DB</b>:mysql<br>
<b>Servidor</b>:192.168.0.101<br>
<b>Puerto de servidor</b>:3306<br>
<b>Nombre de Base de Datos</b>:business.alpha<br>
<b>Usuario</b>:develop<br>
<b>Conatraseña</b>:123456<br>
Generando atributos para...<br>
Generando codigo...<br>

La actual version solo es capz de generar codigo a parter de una base de datos MySQL y como resultado genera codigo C++ por lo que estos parametros estan implicitos.<br>

`test10` es el nombre del projecto y tambie será el nombre del namespace para el api generado, el nombre de archivo y ostros identificadores internos asi que procure utilizar e solo letras y numero.<br>

`testdir10` el directorio en donde se generará los archivos.<br>

Los restantes parametros son los correspondientes a la base de datos, la cual como antes mencionamos deven ser los paramatros para la conexion al servidor MySQL.<br>