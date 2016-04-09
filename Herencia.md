#Herencia
La herencia es la capacidad entre clases de heredar atributos y métodos de una clase padre. Esto te permite tener clases similares pero con funcionamiento tal vez diferente o que necesiten de trabajar en conjunto con otras clases. 

La herencia funciona de la siguiente manera: 
     
     public Ropa(int id, double precio, String talla, String color){
		
		this.id = id;
		this.precio = precio;
		this.talla = talla;
		this.color = color;		
	}

Supongamos que se quiere hacer un programa en el cuál se haga un inventario de todo lo que tiene una tienda de ropa. Para evitar tener que crear clase tras clase con los mismos atributos podemos hacer una clase padre de la cual las demás clases hereden sus propiedades. Esto se realiza de la siguiente manera:

     public class Pantalon extends Ropa
     {

	    public String corte;
	    private char genero;
	
	    public Pantalon(int id, double precio, String talla, String color, String corte, char genero)
	    {
		    super(id, precio,talla,color);
		    this.corte = corte;
		    this.genero = genero;
	    }
     }

En esta nueva clase llamada Pantalon tenemos que hereda sus atributos de la clase Ropa. ¿Cómo lo sabemos? Si vemos la declaración de la clase podemos ver que tiene la palabra **extends**. Esta palabra reservada se utiliza para decir que se va a utilizar otra clase para heredar sus atributos y métodos, que en este caso es la clase Ropa. 

El otro elemento que tenemos que agregar para poder heredar de otra clase es el **super()** dentro del constructor. Esto se utiliza para decir que atributos de la clase padre va a utilizar nuestra clase hija. En este caso Pantalon utiliza el id, 
precio, talla y color de Ropa y nada más nosotros agregamos los atributos específicos de la clase. 

Al igual que aquí tenemos un padre para una clase hija, esta clase hija puede ser padre de otra clase y así como nosotros lo lleguemos a requerir.

Otro elemento que utilizamos en este ejemplo fue la palabra **this**. Esta palabra la utilizamos para decir que a la variable a la que nos referimos es a la de la clase en la cual está declarada dicha variable. 