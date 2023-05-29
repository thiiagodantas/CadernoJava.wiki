Atividade 1

``public class Ola{
    public static void main (String[]args){
        System.out.println("Olá mundo")
    }
}``





# 2 - Variaveis java

https://github.com/thiiagodantas/CadernoJava/blob/main/Main.java

# 3 - Ola Mundo Kotlin e variaveis


Atividade 2

class Main {
  public static void main(String[] args) {
    System.out.println("Olá Mundo!");
    int num = 5;
    System.out.println(num);
    int myNum = 5;
    float myFloatNum = 666.869f;
    char myLetter = 'T';
    boolean myBool = false;
    String myText = "Olá como é legal ser lgbt";
    System.out.println(myNum);
    System.out.println(myFloatNum);
    System.out.println(myLetter);
    System.out.println(myBool);
    System.out.println(myText);
    System.out.println(myText + myBool);
    int x = 5;
    float y = x;
    System.out.println(x);
     System.out.println(y);
    double myDouble = 9.78d;
    int myInt = (int) myDouble; 
    System.out.println(myDouble);
    System.out.println(myInt);
  }
}``

Atividade 3

`` fun main() {
  println("Olá mundo")
  var nome: String = "Thi"
  val nascimento: Int = 2005

println(nome)          // exibe o nome
println(nascimento)     // exibe o nascimento

val myNum: Int = 5                // Int
val myDoubleNum: Double = 5.99    // Double
val myLetter: Char = 'D'          // Char
val myBoolean: Boolean = true     // Boolean
val myText: String = "Olá"      // String

println (myNum)
println (myDoubleNum)
println (myLetter)
println (myBoolean)
println (myText)

} 

Atividade 4

  fun main() {
  println("Qual sua idade?")
  var idade = readLine()!!
  println("Sua idade é: "+idade)
  //numeros digitados no teclado sao interpretados como texto
   //String
  //convertendo string para int
  val num = idade.toInt()
  
  if (num >= 18) {
    println("Você é maior de idade")
  }else {
    println("Você é menor de idade")
  }

}