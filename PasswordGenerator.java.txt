import java.util.Random;

class PasswordGenerator {

    static String chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789@#$%";

    public static String generatePassword(int length) {
        Random rand = new Random();
        StringBuilder password = new StringBuilder();

        for (int i = 0; i < length; i++) {
            int index = rand.nextInt(chars.length());
            password.append(chars.charAt(index));
        }
        return password.toString();
    }
}