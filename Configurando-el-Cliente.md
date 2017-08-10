# Descargar el cliente

Puedes obtener el ejecutable del cliente en: https://github.com/molguin92/MoulinetteClient/releases/latest

Para ejecutarlo en Windows basta con tener configurado el entorno Java y hacerle doble click al archivo .jar. En Linux se puede ejecutar desde la consola mediante 

```bash
java -jar moulinette.jar
```

# Instalando Java en Windows
1. Diríjase al siguiente URL: http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
2. Descargue la versión 8u102 del Java SE Development Kit (es la segunda opción en la página),
3. Instale la versión apropiada para su procesador (si su computador tiene menos de 5 años, lo más probable es que sea de 64 bits). Anote la dirección de instalación del Kit (e.g. ```C:\Archivos de Programa\Java\jdk1.8.065```).
4. Diríjase a Panel de Control→Sistema→Opciones Avanzadas del Sistema →Variables de entorno...→Nueva (Variables del sistema).
5. Como nombre, ingrese JAVA HOME, y en valor ingrese la dirección del Kit. Reemplace “Archivos de Programa” por “Progra\~1”, “Archivos de Programa(x86)” por “Progra\~2”.
6. A continuación, puede instalar su entorno de desarrollo integrado (IDE) de preferencia. Eclipse e IntelliJ IDEA son los recomendados, pero puede utilizar el que usted desee.

![Configurando Variables de Entorno en Windows](http://i.imgur.com/8ImF9Vu.png)

# Instalando Java en Linux
1. Instale la versión 8 del JDK (Java SE Development Kit) a través del gestor de paquetes de su distribución. Por ejemplo, en Ubuntu:
```bash
$ sudo add−apt−repository ppa:webupd8team/java
$ sudo apt−get update
$ sudo apt−get install oracle−java8−installer
$ sudo apt−get install oracle−java8−set−default
```
2. Abra su archivo de configuración de shell (```/home/<nombredeusuario>/.bashrc``` en la mayoría de los casos) y agregue la variable de entorno JAVA HOME de tal manera que apunte a ```/usr/lib/jvm/java-8-jdk```:
```bash
export JAVA HOME='/usr/lib/jvm/java−8−jdk'
```
3. Cierre sesión y vuelva a entrar para refrescar las variables de entorno.

# Utilizando el verificador automático: Moulinette

![Moulinette](http://i.imgur.com/Z8FNz7M.png)

Moulinette es un software creado para el curso de Algoritmos y Estructuras de Datos de la Universidad de Chile, el cual utilizará a lo largo del semestre para verificar la correctitud de sus tareas. 

Funciona de la siguiente manera:
1. Al abrir Moulinette, el programa descargará la lista de tareas activas desde el servidor.
2. Usted deberá primero seleccionar la clase principal de su programa (es decir, la clase que contiene el método main() utilizando el botón "Browse..."
3. Luego, deberá elegir la tarea y el ítem de tarea (P1, P2, etc) que desea probar.
4. Finalmente, presionando Run el evaluador ejecutará una serie de tests automatizados sobre su programa y le retornará los resultados.

## Consideraciones al utilizar el evaluador automático

Moulinette se comunica con su programa a través de la entrada y la salida estándar. En material docente del curso se le proporcionará una clase de Java que lee desde la entrada estándar y que ustede podrá copiar y utilizar en sus programas. Para escribir en la salida estándar basta con utilizar System.out.println(). 

Puesto que Moulinette compara uno por uno los carácteres en la salida estándar de su programa con el resultado correcto, **CUALQUIER COMENTARIO ADICIONAL QUE USTED IMPRIMA SE TRADUCIRÁ EN UN RESULTADO INCORRECTO EN MOULINETTE, Y POR ENDE UNA NOTA INFERIOR**. Si desea agregar comentarios propios en su salida, utilice System.err.println(), ya que esto será ignorado por el evaluador. Adicionalmente, Moulinette requiere que todas sus clases estén en una misma carpeta en el sistema de archivos.