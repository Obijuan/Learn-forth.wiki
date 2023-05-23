# Log

## 2023-05-23

El lenguaje Forth siempre me ha atraido mucho, sobre todo porque está ligado a los niveles más bajos del software. He encontrado muy inspirador a este proyecto: [AlexForth6809](https://github.com/adumont/AlexForth6809), de Alexandre Dumont en el que está implementando, desde 0, un intérprete de Forth. Lo interesante es que lo está documentado día a día, de manera que es muy fácil aprender su funcionamiento
 
Esa es justo la mejor manera de entender Forth: programarte tu propio intérprete. Y eso es justo lo que voy a hacer yo usando un RISC-V. La implementación es la excusa. Durante el camino quiero ir aprendiendo todos los conceptos de forth, que son muchos (y las siglas!!!)

Para practicar con el lenguaje se puede utilizar el Forth de GNU: [gforth](https://www.gnu.org/software/gforth/)  
Desde ubuntu se instala muy fácilmente así:

```
sudo apt install gforth
```
Un programa muy sencillo que podemos hacer en forth es el que realice la suma 1+1, y muestre el resultado en la pantalla. El programa en cuestión es este:

```forth
1 1 + .
```

Y desde el Gforth se prueba así:

```bash
$ gforth
Gforth 0.7.3, Copyright (C) 1995-2008 Free Software Foundation, Inc.
Gforth comes with ABSOLUTELY NO WARRANTY; for details type `license'
Type `bye' to exit
1 1 + . 2  ok
```

Observamos que a la derecha del `.` ha aparecido esto: `2 ok`. El dos es el resultado de la suma y el `ok` es el mensaje de forth indicando que se han ejecutado las instrucciones correctamente

Este programa de Forth está formado por 4 palabras. Cada palabra hace una acción:

* `1`: Introduce el numero 1 en la pila
* `+`: Lee de la pila los siguientes dos operandos, los suma y deja el resultado en la pila
* `.`: Saca de la pila el último valor y lo imprime en la consola

Vamos a empezar a construir nuestro intérprete forth desde 0, para el RISC-V. Inicialmente no tenemos entrada/salida por lo que no podemos todavía implementar la palabra `.` para imprimir el elemento en la cima de la pila. Pero sí podemos implementar las palabras `1` y `+`

Por tanto, nuestro objetivo inicial será implementar el programa forth `1 1 +` directamente en esamblador, intentando imitar lo que el intérprete hace. El programa, en realidad es sencillo, basta con realizar 3 llamadas consecutivas. Una a la subrutina que implementa la palabra `1`, a la que habrá que llamar 2 veces seguidas y luego llamar a la subrutina de suma. Y aquí acaba el programa.

En esta primera versión tendríamos el siguiente programa:

```asm
   .text
   jal do_1   #-- Ejecutar la palabra 1
   jal do_1   #-- Ejecutar la palabra 1 (otra vez)
   jal do_add #-- Ejecutar la palabra +
inf:  j inf   #-- Terminar
```

La función do_1() mete el número 1 en la pila. Por ello tenemos que definir primero la pila. Vamos a utilizar una pila pequeña, inicialmente de 4 bytes, para poder depurar fácilmente. Esta pila metemos en el segmento de datos

```asm
   .data

```
