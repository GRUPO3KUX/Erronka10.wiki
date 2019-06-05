# **ERRONKA 10**
# ![Electronica Digital](http://3.bp.blogspot.com/-MakB_XbOh2g/U5T73uHovdI/AAAAAAAAABg/HJkvj2-1rvw/s1600/6067.jpg)

Xabier Ibarguren. 

Unai Aierbe. 

Khelihena Dedah.

# Elektronika Digitala:

**○ Que es una señal digital?**

La señal digital es una señal discreta que recoge tan solo unos o ceros, es decir apagado o encendido.
![Señal Digital](https://upload.wikimedia.org/wikipedia/commons/8/8d/Bmc.png)

**○ Que diferencias hay entre una señal digital en una señal analogica.**

Señal Digital. No puede tomar infinitos valores toma solo dos valores ,

 1=  ON , SI,    V,  3,3V,  ENCENDIDO.                                                                                               
 0= OFF, NO,  F,  0V , APAGADO.    
                          
Señal Analogica.Pasa por todos los valores, pueden ser, valores de temperatura,sonido, luz, presión, tiempo, valores analogicos tomando todos los valores.

**○ Que es una puerta lógica? Que puertas lógicas hay, cual es la tabla de la verdad?**

Una puerta lógica, es un dispositivo electrónico con una función booleana u otras funciones como sumar o restar.

La multiplicación lógica (AND), suma lógica (OR), la negación lógica (NOT) y la comparación lógica (XOR).

Una tabla de verdad representa todos los estados y combinaciones posibles que puede tener en sus entradas y el valor que toma la salida en cada caso.

**○ Como pasar la tabla de la verdad a las funciones lógicas de Boole algebra.**

![tabla de la verdad y  funciones lógicas de Boole algebra](https://www.monografias.com/trabajos104/algebra-boole-i/img7.png)

**○ Para qué sirve el método Karnaugh? Prueba hacerlo.**

Sirve para simplificar las funciones.

![Karnaugh](https://i.ytimg.com/vi/BCAOXUnPvUE/hqdefault.jpg)

**○ Como hacer un circuito de  puertas lógicas?**

![Circuito de Puertas Logicas](https://upload.wikimedia.org/wikipedia/commons/6/69/A_mayor_que_B_grande.png)

**○ Como puedes crear puertas lógicas AND OR NOT utilizando puertas NAND? Para que es útil ?**

Si en un mismo chip tenemos varios circuitos de AND OR NOT, podemos simplificarlo en un mismo circuito utilizando NAND.

Es útil para la simplificación de los circuitos integrados en un mismo chip. 
 


**○ Cuales son las características  de las puertas lógicas integradas** 

Se realiza  mediante circuitos electrónicos en los cuales se sustituyen los valores lógicos, 0 y 1 por niveles de tensión (voltaje) o corriente (intensidad).

**○En qué se diferencian TTL Y CMOS?**
 
• Los componentes CMOS son usualmente más caros que los equivalentes en TTL. Sin embargo, la tecnología CMOS es más barata a nivel de sistema, esto debido a los chips que poseen un menor tamaño además que requieren menos regulación.

• Los circuitos CMOS no drenan tanta potencia como los TTL en los períodos de inactividad. Sin embargo, el consumo de potencia de los CMOS se incrementa más rápidamente que los TTL al aumentar la velocidad del reloj. Un menor consumo de corriente requiere menor distribución de la fuente de alimentación, teniendo como producto un diseño más sencillo y barato.

• Debido a que los tiempos de subida y bajada son mayores, la transmisión de las señales digitales resulta más sencilla y barata con los chips CMOS.

• Los componentes CMOS son más susceptibles a daños por descargas electrostáticas con respecto a los componentes TTL. 

**○Sistema bitarra eta hamaseitarra eta BCD kodigoa**

El sistema binario, es un sistema numérico que solo usa dos dígitos: el 0 y el 1. En este sistema, los componentes se relacionan entre ellos y sirven para representar, textos o datos.

El sistema hexadecimal,es un método que utiliza como base el número 16, es decir existen 16 símbolos dígitos. Este sistema se emplea generalmente, en computadoras y sistemas digitales, al final, su función es reducir las cadenas de números binarios.

El BCD, es un código para representar números decimales en el sistema binario,cada dígito decimal tiene una secuencia de 4 bits.


**○Zer da ALU bat?**

ALU, (Unidad Aritmética Lógica) es un contador digital que realiza operaciones lógicas y aritméticas entre los datos de circuito, además establece comparaciones lógicas con los condicionales lógicos, “si”, “no”, y, “o”.











**○Zertan desberdintzen dira zirkuitu konbinazional eta sekuentzial bat?**

En los circuitos convencionales, no tienen memoria, en cambio, la secuencial tiene memoria.

![Circuito comb y secuencial](https://sistemasomargarcia.files.wordpress.com/2015/08/foto1.jpg)



**○Nola lortu memoria efektua?** 

Para conseguir el efecto de la memoria, utilizamos un circuito combinacional, que sirve para almacenar las salidas.

**○ Zein dira biestable mota ezagunenak?**

Tipos de biestables:



Biestable R-S: Tiene dos entradas de set y reset, y una salia Q capaz de almacenar un bit de información.

Biestable D: Son biestables de datos, tienen solo una entrada, la entrada D.

Biestable J-K: La entrada K actúa para la puesta 0(reset) en cambio la J actúa para la puesta 1(set). Cuando se activan las entradas los biestables cambian de estado, son biestables síncronos.

Biestable T: Es igual que el biestable J-K, si T tiene el valor 0, la salida no cambia de estado en  cambio si es 1 la salida cambia de estado.


**○ Nola lortu frekuentzia zatitzaile bat?**

Se dice divisor de frecuencia un circuito que recibe en entrada una señal de una frecuencia determinada f y da una señal de salida de frecuencia f/n donde n es un número entero.


# FPGA:
**○ Zer da FPGA bat?** 

Los FPGA, son dispositivos digitales que son capaces de configurarse para cualquier aplicación, son rápidos y pueden trabajar en muchos procesos en paralelo.



**○ Ze abantaila ditu?**
Rendimiento
Tiempo en llegar al mercado
Precio
Fiabilidad
Mantenimiento a largo plazo  
 
**○Zer da Alhambra II-a? Ze ezaugarri ditu?**
 
**Alhambra II:**
     
Esta placa trata sobre explorar el lado de código abierto de los FPGA. Sabemos que son herramientas de software muy sorprendentes que pueden hacer muchas cosas ... pero no son de código abierto. Entonces, si te gusta la libertad.

Alhambra II es la nueva versión de IceZum Alhambra (o Alhambra I). La principal diferencia es que el FPGA es 4K (el uso de la cadena de herramientas Open Source le da 8K).
Características:
* Placa de desarrollo FPGA iCE40HX4K (Lattice) (8K utilizando el conjunto de herramientas de código abierto)
* Hardware abierto
* Compatible con opensource [icestorm toolchain] (Compatible con opensource icestorm toolchain) e Icestudio
* Arduino como tablero: pinout similar a Arduino uno
* Puedes reutilizar la mayoría de los escudos disponibles
* Controla tus robots / printbots desde un FPGA
* El dispositivo USB FTDI 2232H permite la programación FPGA y la interfaz UART a una PC
* Interruptor electrónico de ENCENDIDO / APAGADO (apague su robot móvil fácilmente, encenderlo no sobrecarga su puerto USB)
* 8 LED de uso general (LED de usuario)
* 2 pulsadores de uso general
* Memoria flash de 32Mb para hasta 30 flujos de bits o datos de usuario
* 20 pines de entrada / salida 3.3V (5V tolerante)
* Todos los pines de E / S incluyen resistencias en serie de 200 ohmios para activación directa de LED
* Convertidor A / D de 4 canales, 12 bits
* Pines de arranque en frío accesibles desde GPIO
* Reguladores de conmutación para procesamiento de alta frecuencia a entrada de baja potencia
* Oscilador MEMS de 12 MHZ
* Botón de reinicio
* Fuente de alimentación USB, dos conectores (hasta 4.8A)
* Los pines de alimentación y los pines de E / S permiten un cortocircuito permanente

![AL II](https://lh3.googleusercontent.com/-SlXc0aV7WqI/WG19EEsAi8I/AAAAAAAAEhM/HdasB8nbcfQaE62kgG_8Y3XVixT8NKPcwCLcB/s1600/20170104_233714.jpg)

**○ Nola konfiguratzen da?**
   
https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-2:-%C2%A1Poniendo-en-marcha-Icestudio!



   
# Motor DC baten kontrola:
 **○Ze ezaugarri ditu DC motor batek?** 

https://www.monografias.com/trabajos61/motores-corriente-continua/motores-corriente-continua.shtml
 
**○Zer da H zubi bat?** 
   
El puente H  es un circuito electrónico que permite a un motor eléctrico DC girar en ambos sentidos, avanzar y retrocerder.
Los puentes H ya vienen hechos en algunos circuitos integrados, pero también se pueden construir a partir de componentes eléctricos y/o electrónicos.
Un puente H se construye con 4 interruptores (mecánicos o mediante transistores). Cuandos los interruptores S1 y S4 están cerrados ( S2 y S3 abiertos ) se aplica una tensión haciendo girar el motor en un sentido. Abriendo los interruptores S1 y S4 ( cerrando S2 y S3 ), el voltaje se invierte, permitiendo el giro en sentido inverso del motor.
 
 
 
 
**○Zer da PWM-a?** 
  
PWM son siglas en inglés que significan Pulse Width Modulation y que lo podemos traducir a español como Modulación de ancho de pulso. Puede ser que esto no te diga nada de momento, pero al terminar el artículo tomará todo el sentido del mundo.
La función PWM requiere de un circuito en el cual hay distintas partes bien diferenciadas entre sí. El comparador es lo que se convierte en el nexo, contando con una salida y un total de dos entradas distintas.
 A la hora de configurarlo tenemos que tener en cuenta que una de las dos entradas se centra en dar espacio a la señal del modulador. Por su lado, la segunda entrada tiene que estar vinculada con un oscilador de tipo de dientes de sierra para que la función se pueda llevar a cabo con éxito.
La señal que proporciona el oscilador con dientes es lo que determina la salida de la frecuencia. Es un sistema que ha dado buenas demostraciones de funcionar, convirtiéndose en un recurso muy utilizado en cuanto a la disponibilidad de recursos energéticos.
# GitHub:

**○ Zer da?**
   
GitHub es una compañía sin fines de lucro que ofrece un servicio de hosting de repositorios almacenados en la nube. Esencialmente, hace que sea más fácil para individuos y equipos usar Git como la versión de control y colaboración.
La interfaz de GitHub es bastante fácil de usar para el desarrollador novato que quiera aprovechar las ventajas del Git. Sin GitHub, usar un Git generalmente requiere de un poco más de conocimientos de tecnología y uso de una línea de comando.

**○ Zer da repositorio bat?**
    
Los proyectos en Github se guardan en carpetas llamadas Repositorios o Repo. En ellas se almacenan todos los archivos, el código y la documentación.
Después de crear nuestra cuenta podemos crear uno o un número ilimitado de repositorios.
Pueden ser públicos o privados y poseer varios colaboradores.
Para subir el código de cualquier proyecto y administrarlo debidamente se emplea Git.
Es un programa de control de versiones que hace posible controlar los cambios, ediciones, versiones y revisiones del código por varias personas o colaboradores.
En Windows es necesario usar GitShell
Otra opción es crear una copia de proyectos existentes, para eso se emplea la opción Fork.
 
**○ Zer da wiki bat?**
   
Wiki es un concepto que se utiliza en el ámbito de Internet para referirse a las páginas web cuyos contenidos pueden ser editados por múltiples usuarios a través de cualquier navegador. Dichas páginas, por lo tanto, se desarrollan a partir de la colaboración de los internautas, quienes pueden agregar, modificar o eliminar información.



**○Nola jeitsi fitxeroak?**
   
Los que solo desean usar el código fuente del proyecto, pueden descargarlo en un paquete ZIP que contiene todos los archivos y documentos.
Los archivos con la extensión MD, son archivos de texto que se pueden abrir con el navegador web.

**○Nola sortu bat?** 
   
Para crear un repositorio en GitHub, solo hay que seleccionar el botón “Create a New Repo”, de la barra de herramientas, habiendo entrado a GitHub con tu cuenta

**○Nola igo fitxeroak? Eta nola eguneratu?**
   
Para subir un proyecto ya realizado a GitHub, habrá que seguir exactamente los mismos pasos, ya que para iniciar un proyecto nuevo, habrá que subir los archivos creados y luego modificarlos en el editor de la página.
En este caso, los archivos junto con su contenido, ya están hechos. Solo hay que subirlos y editarlos si surge algún inconveniente.
Para subir un archivo hay que ubicarse en la carpeta del repositorio y seguir estos pasos:
git add archivo
git commit -m "comentario"
git push
Es importante realizar los 3, ya que si no se ingresa un comentario, no se realiza el cambio.


