#Introducción al lenguage JAVA
##¿Por qué JAVA (por qué tan famoso )?
* Orientado al objeto (tendencia en boga)
* Simple (similar a c, sin complejidades)
* Multiplataforma (Windows, PowerMac, Unix)
* Robusto (hace chequeos, elimina punteros)
* Recolección de basura automática
* Bibliotecas estándar
* Realmente portable en un 100%
* Facilidades para programación en redes

Todo programa es escrito como el método estático
llamado main en una clase cualquiera

##Un primer programa en JAVA
     public class Hello {
        public static void main(String args[ ]) {

              System.out.println(“Hola Mundo“);
        }
      }

* Este método se empieza a ejecutar cuando se invoca el intérprete de java para una clase dada  
* args es un arreglo de Strings que contiene los parámetros con los que fue invocado el programa.

##Tipos primitivos de datos en JAVA
* enteros: int, long, short, byte
  Const. 1, -1, 1024, 1L
* reales: float, double
  Const. 1.0, -3.14159, 1.5e4, 1.0f
* caracter: char
  Const. ‘a’, ‘X’, ‘@’
* lógico: boolean
  Const. true, false
* Constantes de String: “Hola“,“12 de Abril“

##Declaraciones
int i;

int i = 1;

double pi = 3.14159;

char c = ‘a’;

boolean estamos_bien = true;

Las declaraciones de variables pueden ir en cualquier parte del programa pero siempre antes de que la variable sea usada.Hay que tener cuidado con el rango de validez (scope) de la declaración.

##Expresiones y asignación

**Aritmeticas:** suma + 20 * c / (mod % 3)

**Relacionales:** a > b, b >= c, c != 4, a == 0

**De String:** “hola “+ nombre + “ hoy es “+ dia + “de”+ mes

**Casts:** (int) pi (pi = 3.1) (int) (Math.random()*100)+1)

**Otros:** a == 1 ? a+1 : a-1

**Asignacion:** a = 1;

**Asignación como operador:** a = b = c = d = 0;

**boolean cero =** ( b = c - 10) == 0;

##Conversiones de tipo
Java no reclama si un tipo de menor rango se convierte as uno de mayor rango:
**byte < short < int < long < float < double**

###Ejemplos

* int i = 1;
* long l = i; **//ok**
* l = 1000000000000;
* float f = l; **//ok**
* double d= 1.0e24; int i = d;**// Error**
* float f = 1.0f; int i = f; **// Error**
* short s = i;
* double d = 1.0; int i =(int)d; **//ok**
* int i = 256;

##Instrucciones de Control


- Instrucción condicional: if (cond) instr;
if(cond) instr; else instr;
-Ciclos: while (cond) instr;
-Ciclos: do instr; while (cond);
-Ciclos for (instr1; i<10; instr2)instr;
-Selección switch/case
Agrupación de instrucciones bajo un if, else, while, for, etc. se realiza con paréntesis crespo { }