import java.util.Scanner;

public class FitnessApp {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.println("===== PROFILO FITNESS TRACKER =====");

        System.out.print("Enter your name: ");
        String name = sc.nextLine();

        System.out.print("Enter your weight (kg): ");
        double weight = sc.nextDouble();

        System.out.print("Enter your height (m): ");
        double height = sc.nextDouble();

        double bmi = weight / (height * height);

        System.out.println("\nHello " + name + "!");
        System.out.println("Your BMI is: " + String.format("%.2f", bmi));

        if (bmi < 18.5)
            System.out.println("Category: Underweight");
        else if (bmi < 25)
            System.out.println("Category: Normal weight");
        else if (bmi < 30)
            System.out.println("Category: Overweight");
        else
            System.out.println("Category: Obese");

        sc.close();
    }
}
