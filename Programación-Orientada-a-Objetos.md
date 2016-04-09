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
Clase es la forma como defines a un objeto con el que puedes crear más objetos.