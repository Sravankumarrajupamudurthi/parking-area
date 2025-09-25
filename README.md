import java.util.*;

class Vehicle {
    String vehicleNumber;
    String type; // Car / Bike
    long entryTime;
    long exitTime;
    double charge;

    Vehicle(String vehicleNumber, String type) {
        this.vehicleNumber = vehicleNumber;
        this.type = type;
        this.entryTime = System.currentTimeMillis(); // entry time in ms
    }

    void setExitTime() {
        this.exitTime = System.currentTimeMillis();
    }

    long getDurationMinutes() {
        if (exitTime == 0) return 0;
        return (exitTime - entryTime) / (1000 * 60); // convert ms to minutes
    }

    void calculateCharge() {
        long duration = getDurationMinutes();
        if (type.equalsIgnoreCase("Car")) {
            charge = 20 + duration * 2; // Base 20 + 2 per minute
        } else if (type.equalsIgnoreCase("Bike")) {
            charge = 10 + duration * 1; // Base 10 + 1 per minute
        } else {
            charge = duration * 2;
        }
    }

    @Override
    public String toString() {
        return "Vehicle{" +
                "Number='" + vehicleNumber + '\'' +
                ", Type='" + type + '\'' +
                ", Duration=" + getDurationMinutes() + " mins" +
                ", Charge=" + charge +
                '}';
    }
}

class ParkingLot {
    int totalSlots;
    int availableSlots;
    Map<String, Vehicle> activeVehicles = new HashMap<>();
    List<Vehicle> record = new ArrayList<>();

    ParkingLot(int totalSlots) {
        this.totalSlots = totalSlots;
        this.availableSlots = totalSlots;
    }

    void vehicleEntry(String number, String type) {
        if (availableSlots > 0) {
            Vehicle v = new Vehicle(number, type);
            activeVehicles.put(number, v);
            availableSlots--;
            System.out.println("Vehicle Entered: " + number + " (" + type + ")");
        } else {
            System.out.println("No Slots Available!");
        }
    }

    void vehicleExit(String number) {
        Vehicle v = activeVehicles.get(number);
        if (v != null) {
            v.setExitTime();
            v.calculateCharge();
            record.add(v);
            activeVehicles.remove(number);
            availableSlots++;
            System.out.println("Vehicle Exited: " + v);
        } else {
            System.out.println("Vehicle Not Found!");
        }
    }

    void showAvailableSlots() {
        System.out.println("Available Slots: " + availableSlots + "/" + totalSlots);
    }

    void showRecords() {
        System.out.println("---- Parking Records ----");
        for (Vehicle v : record) {
            System.out.println(v);
        }
    }
}

public class ParkingLotSystem {
    public static void main(String[] args) throws InterruptedException {
        Scanner sc = new Scanner(System.in);
        ParkingLot lot = new ParkingLot(5); // 5 slots for demo

        while (true) {
            System.out.println("\n=== Parking Lot Menu ===");
            System.out.println("1. Vehicle Entry");
            System.out.println("2. Vehicle Exit");
            System.out.println("3. Show Available Slots");
            System.out.println("4. Show Records");
            System.out.println("5. Exit");
            System.out.print("Enter choice: ");
            int ch = sc.nextInt();
            sc.nextLine(); // consume newline

            switch (ch) {
                case 1:
                    System.out.print("Enter Vehicle Number: ");
                    String number = sc.nextLine();
                    System.out.print("Enter Type (Car/Bike): ");
                    String type = sc.nextLine();
                    lot.vehicleEntry(number, type);
                    break;

                case 2:
                    System.out.print("Enter Vehicle Number: ");
                    String exitNum = sc.nextLine();
                    lot.vehicleExit(exitNum);
                    break;

                case 3:
                    lot.showAvailableSlots();
                    break;

                case 4:
                    lot.showRecords();
                    break;

                case 5:
                    System.out.println("Exiting System...");
                    sc.close();
                    return;

                default:
                    System.out.println("Invalid Choice!");
            }
        }
    }
}
