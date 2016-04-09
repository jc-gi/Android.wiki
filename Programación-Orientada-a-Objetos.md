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
    }
Clase es la forma como defines a un objeto con el que puedes crear más objetos.