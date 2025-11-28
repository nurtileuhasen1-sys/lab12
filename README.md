# lab12
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;
import java.util.Random;

abstract class User {
    protected int id;
    protected String name;
    protected String email;
    protected String address = "Не указан";
    protected String phone = "Не указан";
    protected final String role;

    public User(String name, String email, String role) {
        this.id = new Random().nextInt(100000) + 1;
        this.name = name;
        this.email = email;
        this.role = role;
    }

    public void updateData(String newAddress, String newPhone) {
        this.address = newAddress;
        this.phone = newPhone;
        System.out.println(name + ": Данные обновлены.");
    }

    public String getAddress() { return address; }
    public String getName() { return name; }
    public String getEmail() { return email; }
}

class Client extends User {
    private int loyaltyPoints = 0;
    private final List<Order> orderHistory = new ArrayList<>();

    public Client(String name, String email) {
        super(name, email, "CLIENT");
    }

    public void addLoyaltyPoints(int points) {
        loyaltyPoints += points;
        System.out.println(name + " начислено " + points + " баллов лояльности.");
    }
    
    public void addOrderToHistory(Order order) {
        orderHistory.add(order);
    }
}

class Admin extends User {
    public Admin(String name, String email) {
        super(name, email, "ADMIN");
    }

    public void logAction(String action) {
        String timestamp = LocalDateTime.now().toString();
        System.out.println("[ADMIN LOG] (" + timestamp + ") " + action);
    }
}

class Product {
    private final int id;
    private String name;
    private double price;
    private int stock;
    private Category category;
    private double discountPercentage;

    public Product(int id, String name, double price, int stock, Category category, double discount) {
        this.id = id;
        this.name = name;
        this.price = price;
        this.stock = stock;
        this.category = category;
        this.discountPercentage = discount;
    }

    public double getFinalPrice() {
        return price * (1.
