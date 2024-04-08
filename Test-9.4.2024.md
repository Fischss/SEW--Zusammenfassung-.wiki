# SEW Test Zusammenfassung
 Stoff : Arrays, Schleifen, Math.random, methoden, String-Operator, Einfacher Typecast

##  Arrays 
### Arrays kann man sich als listen vorstellen und agieren auch als eine Liste

    import java.io.File; //importen alle libaries
    import java.util.Scanner;

    public class ArrayWriter {
 	    static String[] name = new String[9999];//das ist die Liste sie ist in diesem fall 9999 Strings lang also kann man 9999 Strings darin speichern
        public void arraywriter(){//die methode 
    	    Scanner sc = new Scanner(System.in);//so benutzt man den scanner unter anderem
    		
    	    System.out.println("In welche SEW.array wollen sie etwas reinspeichern? ");//ausgabe 
    	    int pos = sc.nextInt();//scanner(input)
    	    System.out.println("Was wollen sie reinschreiben (muss ein String sein) ?");//ausgabe
    	    String value = sc.next();//scanner (input)
    	    name[pos] = value;//es wrd bei der Liste name mit der eingegebenen position (erste input) mit der value als dem zweiten input eingegeben 
        }
    }



	   

##  Schleifen 
### Sind wie dein altag und wiederholen sich immer wieder 

* art nummer 1:

		for(int i=0; i<10; i++){//das ist die art for schleife und man initalisiert die variable i mit 0 und es wird bis i < 10 ist i immer um eins erhöht
		  System.out.println("Hello World " + i);//es wird ausgegeben welchen wert i hat
		}

* art nummer 2:

	    boolean var=true;

	    while(var)//das ist die art while schleife und man benutzt eine variable als "starter" indem es solange es den wert true hat ausgegeben wird 
	    {
	      var=false;
	      System.out.println("Hello World");
	    }

* art nummer 3:

	boolean var=false;

	    do {//währenddessen while true ist wird hier das do ausgeführt

	      System.out.println("Hello World");

	    }

	    while(var);//das ist die art do-while schleife und man benutzt eine variable als "starter" indem es solange es den wert true hat ausgegeben wird 


## Math.random 
### Math.random ist eine Methode wo man eine random zahl also double bekommt


## Methoden
### Einfach erklärt wenn man eine methode "called" wird sie ausgeführt wie das man einen Kelner im resturant ruft und er dir dein essen bringt mit "methodname();" kann man die method callen


## String-Operator
### ich glaub er meint zb

    String name = "Besir";
    int age = 88;
    String formattedString = String.format("Name: %s, Age: %d", name, age); //Mit String.format wird es so "Name: Besir, Age: 88" angezeigt


## Typecast
### im grunde wird ein int zu einer anderen variablen "art" gemacht

    int i = 2;
    double ii = (double)i;



