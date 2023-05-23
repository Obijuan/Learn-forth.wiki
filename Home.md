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

Vamos a empezar a construir nuestro intérprete forth desde 0, para el RISC-V. Vamos a utilizar inicialmente el simulador RARs. Tiene la ventaja de que nos premite validar nuestro código, y depurarlo fácilmente. Otra ventaja es que dispone de Entrada/salida. El principal inconveniente es que NO NOS PERMITE MEZCLAR DATOS CON INSTRUCCIONES, por lo se tienen que hacer en segmetnos separados. En muchas implementaciones de forth el código máquina de la instrucciones está dentro del propio diccionario, junto a los datos. Esto ya lo solventaremos más adelante

Nuestro objetivo inicial será implementar el programa forth `1 1 + .` directamente en esamblador, intentando imitar lo que el intérprete hace. El programa, en realidad es sencillo, basta con realizar 4 llamadas consecutivas. Una a la subrutina que implementa la palabra `1`, a la que habrá que llamar 2 veces seguidas, luego llamar a la subrutina de suma y por último a la que implementa la palabra `.`. Y aquí acaba el programa.

En esta primera versión tendríamos el siguiente programa:

```asm
   .text
   jal do_1     #-- Ejecutar la palabra 1
   jal do_1     #-- Ejecutar la palabra 1 (otra vez)
   jal do_add   #-- Ejecutar la palabra +
   jal do_point #-- Ejecutar la palabra .
   #-- Terminar
```

La función `do_1()` mete el número 1 en la pila. Por ello tenemos que definir primero la pila. Vamos a utilizar una pila pequeña, inicialmente de **4 bytes**, para poder depurar fácilmente. Esta pila metemos en el segmento de datos

```asm
   .data
   #-----------------------
   #-- PILA
   #----------------------	
	.space 4
stack:
```
En nuestra implementación en el rars usamos el modelo compacto de memoria, donde el **código** se sitúa a partir de la **dirección 0** y los datos a partir de la `0x2000`. Por tanto la pila ocupa las posiciones 0x2000, 0x2001, 0x2002 y 0x2003. Inicialmente el **puntero de pila** apunta a la dirección 0x2004. Este valor indica que LA PILA ESTÁ VACIA

Esto es lo que se hace nada más comenzar el programa: inicializar el puntero de pila. Este es el código:

```asm
  #-- Inicializar la pila
  la sp, stack
```

La función `do_1` inserta el número 1 en la pila. Como es el primer elemento, se situará en la dirección `0x2003`. Para ello, esta función debe realizar las siguientes operaciones:
* Decrementar el puntero de pila (sp) en 1 byte
* Almacenar el valor 1 en la dirección indicada por sp

Esta es la implementación en RISC-V:

```asm
#---------------
#-- Palabra 1	
#--
#-- Meter 1 en la pila (PUSH 1)
#---------------

do_1:
        #-- Crear espacio en la pila para un byte
	addi sp,sp,-1
	
	#-- Guardar el 1 en la pila
	li t0, 1
	sb t0, 0(sp)
	
	#-- Hemos terminado
	ret
```

Ahora implementamos la operación de suma. Las operaciones que debe hacer son:
* Obtener el siguiente elemento de la pila
* Incrementar el puntero de pila en 1 byte
* Obtener el siguiente elemento de la pila
* Incrementar el puntero de pila en 1 byte
* Realizar la suma de los elementos obtenidos
* Depositar el resultado en la pila, para lo cual debe decrementar primero sp en 1

Esta es la implementacion:

```asm
#---------------
#-- Palabra +
#--
#-- Obtener los dos ultimos elementos de la pila,
#-- sumarlos y depositar el resultado en la pila
#---------------
do_add:

	#-- Leer el primer elemento
	lb t0, 0(sp)
	addi sp,sp,1
	
	#-- Leer segundo elemento
	lb t1, 0(sp)
	addi sp,sp,1
	
	#-- Realizar la suma
	add t0, t0,t1
	
	#-- Guardar resultado en la pila
	addi sp,sp,-1
	sb t0, 0(sp)
	
	#-- Hemos terminado
	ret
```

Y ya por último, para imprimir el resultado basta con leer el elemento de la pila (y luego incrementar sp), y llamar al sistema operativo del simulador para imprimir el resultado. Esta es la implementación:

```asm
#-------------------------
#-- Palabra .
#--
#-- Sacar el ultimo elemento de la pila e
#-- imprimirlo
#-------------------
do_point:
	
	#-- Sacar el elemento de la pila
	lb t0, 0(sp)
	addi sp,sp,1
	
	#-- Imprimirlo
	mv a0, t0
	li a7, PRINT_INT
	ecall
	
	ret
```

Este es el programa final, que está almacenado el fichero `01-suma-1-1.s`:

```asm
#--------------------------------------------------------------------
#-- INTERPRETE DE FORTH. Version 1
#--
#--  Implementación en ensamblador del programa Forth:
#--  1 1 + .
#--
#-- El resultado se imprime en la consola del simulador
#-- Una vez completado, termina
#--------------------------------------------------------------------

	#-- Servicios del sistema operativo
	.eqv PRINT_INT 1
	.eqv EXIT 10
	.eqv PRINT_STRING 4

	.text

	#-- Inicializar la pila
	la sp, stack

	#-- Programa Forth: 1 1 + .
	jal do_1
	jal do_1
	jal do_add
	jal do_point
			
	#-- Interprete de forth: Imprimir " ok"
	la a0, ok_msg
	li a7, PRINT_STRING
	ecall
	
	#-- Terminar
	li a7, EXIT
	ecall
		
#----------------------------------------------------------------
#-- Implementacion de las palabras primitivas
#----------------------------------------------------------------			
					
#---------------
#-- Palabra 1	
#--
#-- Meter 1 en la pila (PUSH 1)
#---------------

do_1:
        #-- Crear espacio en la pila para un byte
	addi sp,sp,-1
	
	#-- Guardar el 1 en la pila
	li t0, 1
	sb t0, 0(sp)
	
	#-- Hemos terminado
	ret
	
#---------------
#-- Palabra +
#--
#-- Obtener los dos ultimos elementos de la pila,
#-- sumarlos y depositar el resultado en la pila
#---------------
do_add:

	#-- Leer el primer elemento
	lb t0, 0(sp)
	addi sp,sp,1
	
	#-- Leer segundo elemento
	lb t1, 0(sp)
	addi sp,sp,1
	
	#-- Realizar la suma
	add t0, t0,t1
	
	#-- Guardar resultado en la pila
	addi sp,sp,-1
	sb t0, 0(sp)
	
	#-- Hemos terminado
	ret
	
#-------------------------
#-- Palabra .
#--
#-- Sacar el ultimo elemento de la pila e
#-- imprimirlo
#-------------------
do_point:
	
	#-- Sacar el elemento de la pila
	lb t0, 0(sp)
	addi sp,sp,1
	
	#-- Imprimirlo
	mv a0, t0
	li a7, PRINT_INT
	ecall
	
	ret
	
	
#---------------------------------
#-- SEGMENTO DE DATOS
#---------------------------------	
	.data
	
   #-----------------------
   #-- PILA
   #----------------------	
	.space 4
stack:

    #---- Mensajes del interprete
ok_msg: .string "  ok\n"
```

Este programa se prueba así desde la consola:

```bash
obijuan@Hoth:~/Develop/Learn-forth/Log/2023-05-23
$ ./run.sh 01-suma_1_1.s 
2  ok
obijuan@Hoth:~/Develop/Learn-forth/Log/2023-05-23
$ 
```

Vemos que sale el mensaje `2  ok`.  ¡Ha funcionado!

Todavía no estamos ejecutando programas fuente en forth, sino que los estamos "compilando" a pelo e implementándolos directamente en ensamblador. Pero... ¡Ya podemos ejecutar programas forth! Siempre y cuando hayamos implementado previamente las palabras indicadas

Vamos a probar otro programa:

```forth
1 1 1 + + .
```

Este programa suma los tres unos y muestra el resultado en la consola (3). Lo probamos primero en gforth:

```bash
$ gforth
Gforth 0.7.3, Copyright (C) 1995-2008 Free Software Foundation, Inc.
Gforth comes with ABSOLUTELY NO WARRANTY; for details type `license'
Type `bye' to exit
1 1 1 + + . 3  ok
```

Para implementarlo con nuestro intérprete lo "compilados" a pelo, realizando las llamadas necesarias. En nuestro caso, el programa forth traducido sería este (el resto de la implementación será igual que en 01-suma-1-1.s:

```asm
	#-- Programa Forth: 1 1 1 + + .
	jal do_1
	jal do_1
	jal do_1
	jal do_add
	jal do_add
	jal do_point
```

El programa completo está en el fichero `02-suma-1-1-1.s`. Esto es lo que ocurre al ejecutarlo:

```bash
obijuan@Hoth:~/Develop/Learn-forth/Log/2023-05-23
$ ./run.sh 02-suma_1_1_1.s 
3  ok
obijuan@Hoth:~/Develop/Learn-forth/Log/2023-05-23
$ 
```

### Refactorizando 01-suma-1-1.s

En las implementaciones de Forth hay muchas instrucciones que se repiten, y que tienen una semántica específica en el intérprete de Forth, por lo que se agrupan en **MACROS**. Vamos a definir macros para las diferentes partes

Por un lado tenemos las macros usadas para **acceder al sistema operativo**: 
* **EXIT**: Terminar
* **PRINT_T0**: Imprimir el valor del registro t0
* **PRINT_STRING**: Imprimir una cadena en la consola

Por otro lado están las macro usadas para la implementación de las **palabras primitivas**

* **PUSH_BYTE (valor)**: Meter valor en la pila
* **PUSH_T0**: Meter el registro t0 en la pila
* **POP_T0**: Recuperar el registro t0 de la pila

Las implementaciones de las primitivas están en el fichero `primitives.s`. Usando las macros definidas anteriormente, quedan así:

```asm
#----------------------------------------------------------------
#-- Implementacion de las palabras primitivas
#----------------------------------------------------------------			
	
		
	.globl do_1, do_add, do_point				
					
	.include "macros.h"
	
	.text			
#---------------
#-- Palabra 1	
#--
#-- Meter 1 en la pila (PUSH 1)
#---------------

do_1:
      
	#-- Guardar el 1 en la pila
	PUSH_BYTE (1)
	
	#-- Hemos terminado
	ret
	
#---------------
#-- Palabra +
#--
#-- Obtener los dos ultimos elementos de la pila,
#-- sumarlos y depositar el resultado en la pila
#---------------
do_add:

	#-- Leer el primer elemento en t1
	POP_T0
	mv t1,t0
	
	#-- Leer segundo elemento
	POP_T0
	
	#-- Realizar la suma
	add t0, t0,t1
	
	#-- Guardar resultado en la pila
	PUSH_T0
	
	#-- Hemos terminado
	ret
	
#-------------------------
#-- Palabra .
#--
#-- Sacar el ultimo elemento de la pila e
#-- imprimirlo
#-------------------
do_point:
	
	#-- Sacar el elemento de la pila
	POP_T0
	
	#-- Imprimirlo
	PRINT_T0
	
	ret
```

Lo interesante es que ahora el programa principal, donde está nuestro programa "Forth compilado", es mucho más sencillo:

```asm
#--------------------------------------------------------------------
#-- INTERPRETE DE FORTH. Version 3
#--
#--  Implementación en ensamblador del programa Forth:
#--  1 1 + .
#--
#-- El resultado se imprime en la consola del simulador
#-- Una vez completado, termina
#--------------------------------------------------------------------

	.include "macros.h"

	.text

	#-- Inicializar la pila
	la sp, stack

	#-- Programa Forth: 1 1 + .
	jal do_1
	jal do_1
	jal do_add
	jal do_point
			
	#-- Interprete de forth: Imprimir " ok"
	PRINT_STRING ("  ok\n")
	
	#-- Terminar
	EXIT
		
#---------------------------------
#-- SEGMENTO DE DATOS
#---------------------------------	
	.data
	
   #-----------------------
   #-- PILA
   #----------------------	
	.space 4
stack:
```

De esta forma, podemos ir definiendo TODAS las primitivas necesarias. En este enlace, hay una serie de artículos muy buenos sobre las implementaciones de Forth: [http://www.bradrodriguez.com/papers/](http://www.bradrodriguez.com/papers/)  

En esta parte [MOVING FORTH Part 5: The Z80 Primitives](http://www.bradrodriguez.com/papers/moving5.htm) se explica una implementación para el Z80 de las primitivas. **Todas las primitivas** están definidas aquí:  [http://www.bradrodriguez.com/papers/camel80.txt](http://www.bradrodriguez.com/papers/camel80.txt)  

En esta tabla están resumidas: [http://www.bradrodriguez.com/papers/glosslo.txt](http://www.bradrodriguez.com/papers/glosslo.txt)  

### Instrucciones de más alto nivel

Vamos a definir una nueva instrucción: add3, que suma los 3 elementos que haya en la pila. Esta es la definición en Forth:

```forth
: add3 + + ;
```

Ahora creamos un programa nuevo que  usa esta nueva instrucción:

```
1 1 1 add3 .
```

El resultado en gforh es este:

```forth
$ gforth
Gforth 0.7.3, Copyright (C) 1995-2008 Free Software Foundation, Inc.
Gforth comes with ABSOLUTELY NO WARRANTY; for details type `license'
Type `bye' to exit
: add3 + + ;  ok
1 1 1 add3 . 3  ok
```

Vamos a implementar ese programa en nuestro intérprete en ensamblador. Una posibilidad sería implementar `add3` directamente como una primitiva. Pero dado que add3 en realidad lo que hace es llamar dos veces a la operación de suma, lo vamos a definir de esa forma

Add3 es ahora un subrutina intermedia, que llama a otras dos subrutinas. Por tanto, la direccion de retorno la tenemos que guardar en OTRA PILA (No es la pila de datos). Esta pila se llama `rstack` (return stack) y contiene las direcciones de retorno de las subrutinas superiores. Vamos a utilizar el registro s0 como puntero de esta pila

La definimos así:

```asm
	.data
	
   #-----------------------
   #-- PILA de Datos
   #----------------------	
	.space 4  #-- Tamaño 4 bytes
stack:

   #-----------------------
   #-- PILA de retorno
   #-- Elementos de 32 bits
   #-----------------------
   	.align 2  #-- Alinear a palabra
        .space 16  #-- Tamaño: 4 palabras
rstack:
```

El nuevo programa forth a ejecutar es este:

```asm
#-- Programa Forth: 1 1 1 add3 .
	jal do_1
	jal do_1
	jal do_1
	jal do_add3
	jal do_point
```

Para que funcione hay que inicializar primero la pila de retorno:

```asm
	.text

	#-- Inicializar la pila de datos
	la sp, stack
	
	#-- Inicializar la pila de retorno
	la s0, rstack
```

Y ahora hay que definir la función `do_add3`:

```asm
#--------------------------------
#-- Palabras de nivel superior	
#--------------------------------
do_add3:
	#-- Guardar direccion de retorno en la pila r
	addi s0,s0,-4
	sw ra, 0(s0)
	
	#-- Llamar a las palabras + +
	jal do_add
	jal do_add
	
	#-- Recuperar la direccion de retnor de la pila r
	lw ra, 0(s0)
	addi s0,s0,4

	#-- Devolver control
	ret	
```

El programa completo se encuentra en el fichero `04-add3-1-1-1.s`. Y al ejecutarlo desde la consola esto es lo que se obtiene:

```asm
obijuan@Hoth:~/Develop/Learn-forth/Log/2023-05-23
$ ./run.sh 02-suma_1_1_1.s 
3  ok
obijuan@Hoth:~/Develop/Learn-forth/Log/2023-05-23
$
```

### Refactorizando 04-add3-1-1-1.s

Vamos a hacer lo mismo que antes... definir macros para las instrucciones más comunes. También nos llevamos `add3` al fichero `higher_level.s`

Estas son las nuevas macros definidas:

* **PUSH_RA**: Almacenar dirección de retorno en rstack

```asm
	#-- Guardar direccion de retorno en rstack
	.macro PUSH_RA
	  addi s0,s0,-4
	  sw ra,0(s0)
	.end_macro
```

* **POP_RA**: Recuperar la dirección de retorno de rstack

```asm
	#-- Repucerar direccion de retorno de rstack
	.macro POP_RA
	   lw ra,0(s0)
	   addi s0,s0,4
	.end_macro
```

El nuevo programa queda así:

```asm
#--------------------------------------------------------------------
#-- INTERPRETE DE FORTH. Version 5
#-- 
#--  Implementación en ensamblador del programa Forth:
#--  1 1 1 add3 .
#--
#-- Donde ahora add3 es una instrucción de nivel superior, definida
#--  a partir de palabras primitivas
#--
#-- El resultado se imprime en la consola del simulador
#-- Una vez completado, termina
#--------------------------------------------------------------------

	.include "macros.h"

	.text

	#-- Inicializar la pila de datos
	la sp, stack
	
	#-- Inicializar la pila de retorno
	la s0, rstack

	#-- Programa Forth: 1 1 1 add3 .
	jal do_1
	jal do_1
	jal do_1
	jal do_add3
	jal do_point
			
	#-- Interprete de forth: Imprimir " ok"
	PRINT_STRING ("  ok\n")
	
	#-- Terminar
	EXIT
		

		
		
#---------------------------------
#-- SEGMENTO DE DATOS
#---------------------------------	
	.data
	
   #-----------------------
   #-- PILA de Datos
   #----------------------	
	.space 4  #-- Tamaño 4 bytes
stack:

   #-----------------------
   #-- PILA de retorno
   #-- Elementos de 32 bits
   #-----------------------
   	.align 2  #-- Alinear a palabra
        .space 16  #-- Tamaño: 4 palabras
rstack:
```
Se encuentra en el fichero `05-add3-1-1-1.s`

### Hacia el intérprete

Con esta filosofía, si se implementan las funciones primitivas necesarioas y las de alto nivel, se puede tener un primer intérprete externo. Es lo que voy a intentar hacer. De momento este intérprete sólo ejecutará palabras de forth... no permitirá crear nuevas... Iré creando las cosas a medida que las vaya necesitando

Voy a ecar un vistazo al código del libro "Moving forth"....

La implementación comienza con este programa: [http://www.bradrodriguez.com/papers/camel80.txt](http://www.bradrodriguez.com/papers/camel80.txt). El programa principal es este...

```z80
; CP/M ENTRY POINT
        org 100h
reset:  ld hl,(6h)   ; BDOS address, rounded down
        ld l,0       ;    = end of avail.mem (EM)
        dec h        ; EM-100h
        ld sp,hl     ;      = top of param stack
        inc h        ; EM
        push hl
        pop ix       ;      = top of return stack
        dec h        ; EM-200h
        dec h
        push hl
        pop iy       ;      = bottom of user area
        ld de,1      ; do reset if COLD returns
        jp COLD      ; enter top-level Forth word
```

Lo importante de este código es que la palabra de alto nivel que se invoca es `COLD`. Al probarla desde gforth efectivamente el intérprete se reinicia... y buscando información efectivamente sirva para reiniciar el sistema...

Voy a buscar la definición de COLD en el códig. En el listado anterior, de las primitivas NO está, porque claro, es una palabra de más alto nivel. Lo voy a buscar aquí: [http://www.bradrodriguez.com/papers/camel80h.txt](http://www.bradrodriguez.com/papers/camel80h.txt). Está definida justo al final:

```z80
;Z COLD     --      cold start Forth system
;   UINIT U0 #INIT CMOVE      init user area
;   80 COUNT INTERPRET       interpret CP/M cmd
;   ." Z80 CamelForth etc."
;   ABORT ;
    head COLD,4,COLD,docolon
        DW UINIT,U0,NINIT,CMOVE
        DW LIT,80h,COUNT,INTERPRET
        DW XSQUOTE
        DB 35,'Z80 CamelForth v1.01  25 Jan 1995'
        DB 0dh,0ah
        DW TYPE,ABORT       ; ABORT never returns
```

No soy capaz de entenderlo.... en fin... todavía me queda mucho por aprender...


