#Métodos
Existen diferentes tipos de métodos de los cuales explicaremos los más importantes a continuación.

##Método Constructor
1. Método que crea nuevas instancias de una clase.
2. Llevará siempre el mismo nombre que la clase.
3. Puede o no llevar argumentos.
4. Nunca devuelve un valor.

###Ejemplo:
     public Ropa(int id, double precio, String talla, String color){
		
		this.id = id;
		this.precio = precio;
		this.talla = talla;
		this.color = color;		
	}

##Método Estático
1. Está definido para toda la clase.
2. Se define con la palabra reservada static.
3. Se puede acceder a él indicando el nombre de la clase, la notación punto y el nombre del método.

###Ejemplo:
     public class Calculadora
     {
         public static final double pi = 3.14159; 
         //final se utiliza para decir que no se podrá cambiar el valor de la variable
         public static int valor = 0;
     }

Se pueden hacer sobrecargas de métodos simplemente cambiando el tipo de argumentos que recibe.
###Ejemplo:
     public float suma(float a, float b)
     {
          return a + b;  //Aquí regresará un float
     }

     public float suma(int a, int b)
     {
          return a + b;  //Aquí regresará un int
     }

De la misma manera se pueden sobrecargar constructores para recibir más argumentos.
###Ejemplo:
     public Ropa()
     {

     }

     public Ropa(int id, double precio, String talla, String color)
     {
                this.id = id;
		this.precio = precio;
		this.talla = talla;
		this.color = color;
     }

