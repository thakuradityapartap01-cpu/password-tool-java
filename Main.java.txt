import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        while (true) {
            System.out.println("\n1. Check Password Strength");
            System.out.println("2. Generate Password");
            System.out.println("3. Exit");

            System.out.print("Enter choice: ");
            int choice = sc.nextInt();
            sc.nextLine();

            switch (choice) {
                case 1:
                    System.out.print("Enter password: ");
                    String password = sc.nextLine();
                    String result = PasswordChecker.checkStrength(password);
                    System.out.println("Strength: " + result);
                    break;

                case 2:
                    System.out.print("Enter length: ");
                    int length = sc.nextInt();
                    System.out.println("Generated Password: " + PasswordGenerator.generatePassword(length));
                    break;

                case 3:
                    System.out.println("Exiting...");
                    return;

                default:
                    System.out.println("Invalid choice.");
            }
        }
    }
}