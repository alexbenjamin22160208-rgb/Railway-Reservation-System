# Railway-Reservation-System
import java.util.Scanner;

class Node {
    int seatNo;
    String name;
    int age;
    char gender;
    Node next;

    Node(int seatNo, String name, int age, char gender) {
        this.seatNo = seatNo;
        this.name = name;
        this.age = age;
        this.gender = gender;
        this.next = null;
    }
}

public class TrainReservation {

    static Node head = null;
    static int[] seats;
    static int totalSeats;
    static Scanner sc = new Scanner(System.in);

    // Book a ticket
    static void bookTicket() {
        int seatIndex = -1;

        // Find first available seat
        for (int i = 0; i < totalSeats; i++) {
            if (seats[i] == 0) {
                seatIndex = i;
                break;
            }
        }

        if (seatIndex == -1) {
            System.out.println("No seats available.");
            return;
        }

        System.out.print("Enter Name: ");
        String name = sc.next();

        System.out.print("Enter Age: ");
        int age = sc.nextInt();

        System.out.print("Enter Gender (M/F): ");
        char gender = sc.next().charAt(0);

        Node newNode = new Node(seatIndex + 1, name, age, gender);

        // Insert at end of linked list
        if (head == null) {
            head = newNode;
        } else {
            Node temp = head;
            while (temp.next != null) {
                temp = temp.next;
            }
            temp.next = newNode;
        }

        seats[seatIndex] = 1;
        System.out.println("Ticket booked! Seat No: " + (seatIndex + 1));
    }

    // Cancel a ticket
    static void cancelTicket() {
        System.out.print("Enter seat number to cancel: ");
        int seat = sc.nextInt();

        if (seat < 1 || seat > totalSeats || seats[seat - 1] == 0) {
            System.out.println("Invalid or unbooked seat.");
            return;
        }

        Node temp = head;
        Node prev = null;

        while (temp != null && temp.seatNo != seat) {
            prev = temp;
            temp = temp.next;
        }

        if (temp == null) {
            System.out.println("Passenger not found.");
            return;
        }

        if (prev == null) {
            head = temp.next;
        } else {
            prev.next = temp.next;
        }

        seats[seat - 1] = 0;
        System.out.println("Ticket cancelled for Seat No: " + seat);
    }

    // View seat status
    static void viewTrainStatus() {
        System.out.println("\nTrain Status:");
        for (int i = 0; i < totalSeats; i++) {
            System.out.println("Seat " + (i + 1) + ": " +
                    (seats[i] == 0 ? "Available" : "Booked"));
        }
    }

    // View passenger list
    static void viewPassengerList() {
        if (head == null) {
            System.out.println("No passengers.");
            return;
        }

        System.out.println("\nPassenger List:");
        Node temp = head;
        while (temp != null) {
            System.out.println("Seat No: " + temp.seatNo +
                    " | Name: " + temp.name +
                    " | Age: " + temp.age +
                    " | Gender: " + temp.gender);
            temp = temp.next;
        }
    }

    public static void main(String[] args) {
        System.out.print("Enter total number of seats: ");
        totalSeats = sc.nextInt();

        seats = new int[totalSeats]; // default initialized to 0

        int choice;
        do {
            System.out.println("\nMenu:");
            System.out.println("1. Book Ticket");
            System.out.println("2. Cancel Ticket");
            System.out.println("3. View Train Status");
            System.out.println("4. View Passenger List");
            System.out.println("5. Exit");
            System.out.print("Enter your choice: ");
            choice = sc.nextInt();

            switch (choice) {
                case 1:
                    bookTicket();
                    break;
                case 2:
                    cancelTicket();
                    break;
                case 3:
                    viewTrainStatus();
                    break;
                case 4:
                    viewPassengerList();
                    break;
                case 5:
                    System.out.println("Exiting...");
                    break;
                default:
                    System.out.println("Invalid choice.");
            }
        } while (choice != 5);

        sc.close();
    }
}
