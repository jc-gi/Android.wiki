#Programación Orientada a Objetos
Tipo de programación que consiste en la creación de objetos que tengan atributos y métodos. Los objetos generalmente son sustantivos. Los atributos son sustantivos que describen al objeto. Sus métodos son acciones que se pueden o puede realizar con dicho objeto.

##Ejemplo: 
    public class Ropa //clase, objeto
    { 
       //Atributos
       private int id;
       private double precio;
       private String talla;
       private String color;
       
       //Constructor
       public Ropa(int id, double precio, String talla, String color)
       {
           this.id = id;
           this.precio = precio;
           this.talla = talla;
           this.color = color;
       }

       //Metodos
       public int getIdRopa(){return id;};
       public double getPrecio(){return precio;}
       public String getTalla(){return talla;}
       public String getColor(){return color;}

       public void mostrarDatos(String NombreClase)
       {
	    System.out.println("ID:     " + getIdRopa());
	    System.out.println("Precio: " + getPrecio());
	    System.out.println("Talla:  " + getTalla());
	    System.out.println("Color:  " + getColor());
       }
    }
Clase es la forma como defines a un objeto con el que puedes crear más objetos. En el ejemplo anterior tenemos una clase cuyos atributos son id, precio, talla y color. Sus métodos son los que te regresan los atributos como getIDRopa, getPrecio, getTalla, getColor y mostrarDatos. La diferencia entre todos los métodos get y mostrarDatos es que nosotros utilizamos los get para tomar los atributos del objeto. Como los atributos son privados necesitamos métodos que nos devuelvan estos atributos. 

##Declaración
La declaración de atributos es algo bastante sencillo. De preferencia es inicializar dichos atributos como privados para mejor seguridad de tu programa. Los atributos pueden ser del tipo que tu lo desees. 

La declaración de métodos es de la siguiente manera:

      public int suma(int a, int b)
      {
          return a + b;
      }


**public:** es el modificador de acceso.

**int:** es el tipo que va a regresar el método, o en el caso de void que no regrese.

**suma:** es el nombre del método.

**int a, int b:** son los argumentos que recibe.

Ya que tenemos una clase objeto su declaración es bastante sencilla.

     public static void main(String[] args) {
		Ropa prenda = new Playera(1,299.0, "Grande", "Azul");		
	}

Se inicializa como tipo de variable la clase de la cual se quiere hacer un objeto seguido del nombre del objeto. Esto se iguala a new NombredeClase y entre paréntesis los argumentos que recibe el constructor de la clase para crear una instancia de esa clase.
