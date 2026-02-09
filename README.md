import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        //Task 1.1 - Variable Declaration
        int a = 20;
        int b = 5;
        double d = 2.4;
        char c = 'l';
        boolean B = true;

        System.out.println("a = " + a);
        System.out.println("b = " + b);
        System.out.println("d = " + d);
        System.out.println("c = " + c);
        System.out.println("B = " + B);

        // Task 1.2 - Arithmetic Operations
        System.out.println("sum: " + (a + b));
        System.out.println("Difference: " + (a - b));
        System.out.println("Product: " + ((double) a / b));
        System.out.println("Quotient: " + (a % b));

        // Task  2.1 - Basic Input
        System.out.println("Enter your name: ");
        String name = sc.nextLine();
        System.out.println("Enter your age: ");
        int age = sc.nextInt();
        System.out.println("Hello" + name + ", you will be " + (age + 1) + "next year.");

        // Task 2.2 comparing Numbers
        System.out.println("Enter first integer: ");
        int C = sc.nextInt();
        System.out.println("Enter second integer: ");
        int D = sc.nextInt();
        System.out.println("Larger number: " + Math.max(C, D));

        //Task 3.1 - if/else
        System.out.println("Enter an integer: ");
        int number = sc.nextInt();

        if (number > 0) {
            System.out.println("Positive");
        } else if (number < 0) {
            System.out.println("Negative");
        } else {
            System.out.println("Zero");
        }

        // Task 3.2 Switch
        System.out.println("Enter a number (1-7): ");
        int day = sc.nextInt();

        switch (day) {
            case 1:
                System.out.println("Monday");
                break;
            case 2:
                System.out.println("Tuesday");
                break;
            case 3:
                System.out.println("Wednesday");
                break;
            case 4:
                System.out.println("Thursday");
                break;
            case 5:
                System.out.println("Friday");
                break;
            case 6:
                System.out.println("Saturday");
                break;
            case 7:
                System.out.println("Sunday");
                break;
            default:
                System.out.println("Invalid day");
        }

        // Task 4.1 - for loop
        for (int i = 1; i <= 20; i++) {
        }
        System.out.println();

        // Task 4.2 - while loop
        int sum = 0;
        int input;

        while (true) {
            System.out.println("Enter a number (-1 to stop): ");
            input = sc.nextInt();
            if (input == -1) {
                break;
            }
            sum += input;
        }
        System.out.println("sum: " + sum);

        // Task 4.3 - Nested loops
        for (int i = 1; i <= 5; i++) {
            for (int j = 1; j <= i; j++) {
                System.out.println("*");
            }
            System.out.println();
        }

        // Task 5.1 - Array Input
        int[] arr = new int[5];
        int total = 0;

        for (int i = 0; i < arr.length; i++) {
            System.out.print("Enter number " + (i + 1) + ": ");
            arr[i] = sc.nextInt();
            total += arr[i];
        }
        System.out.println("Array elements: ");
        for (int x : arr) {
            System.out.print(x + " ");
        }
        System.out.println();

        double average = (double) total / arr.length;
        System.out.println("sum: " + total);
        System.out.println("Average: " + average);

        //Task 5.2 - Min & Max
        int min = arr[0];
        int max = arr[0];

        for (int x : arr) {
            if (x < min) min = x;
            if (x > max) max = x;
        }
        System.out.println("Minimum: " + min);
        System.out.println("Maximum: " + max);

        // Task 6.1
        System.out.println("Enter number of students: ");
        int students = sc.nextInt();

        int[] scores = new int[students];
        int scoresum = 0;
        int highest = Integer.MIN_VALUE;
        int passed = 0;

        for (int i = 0; i < students; i++) {
            System.out.println("Enter score for student " + (i + 1) + ": ");
            scores[i] = sc.nextInt();
            scoresum += scores[i];

            if (scores[i] > highest) {
                highest = scores[i];
            }
            if (scores[i] >= 60) {
                passed++;
            }
        }
        System.out.println("Average score: " + ((double) scoresum / students));
        System.out.println("Highest score: " + highest);
        System.out.println("Students passed: " + passed);

        sc.close();
    }
}
