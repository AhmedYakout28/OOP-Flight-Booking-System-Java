# Flight Booking System (Java OOP + Swing GUI)

A desktop **airline reservation system** built in **Java** applying core Object-Oriented Programming principles (**inheritance, polymorphism, encapsulation, abstraction**) and the **Strategy pattern** for payment processing, complete with a **Java Swing GUI** and file-based persistence.

## Architecture Highlights
- **User Hierarchy:** `user` base class extended by `Administrator`, `Agent`, and `Customer`.
- **Flight Hierarchy:** Abstract `Flight` extended by `Domestic` and `International`.
- **Booking Classes:** `EconomyBooking`, `BusinessBooking`, and `FirstClassBooking` with dynamic pricing and seat availability tracking.
- **Payment Strategies:** `CreditCard` and `BankTransfer` implementations behind a unified payment abstraction.
- **Persistence:** `FileManager` saves and reloads users, flights, and passenger records across sessions.
- **Desktop GUI:** Interactive Java Swing interface (`FlightBookingUI`).

## Build & Run
```bash
javac *.java
java FlightBookingUI
```

## Team & Attribution
Developed as a **collaborative software engineering project**.
- **Ahmed Yakout** — Technical lead & project supervision, OOP architecture design review, and integration oversight.
