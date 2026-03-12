# IP2026_01
Atividades de sala em java 

**NUMERO 11**

import java.util.Scanner;

public class Uni3exe11 {

    //Entrada: tempC 
    //Processo: tempF = (tempC * 1.8) + 32
    //Saída:tempF

    public static void main(String[] args) {
        Scanner temperatura = new Scanner(System.in);
        System.out.print("Digite a temperatura em Celsius: ");
        float tempC = temperatura.nextFloat();

        float tempF = (tempC * 1.8f) + 32;

        System.out.print("Temperatura em Fahrenheit é de: " + tempF);

        temperatura.close();

    }

    
}
