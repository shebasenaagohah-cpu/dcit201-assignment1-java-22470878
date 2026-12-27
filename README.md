# DCIT 201: Assignment 1 (Java)

**Name:** YOUR NAME
**Student ID:** 22470878
**Repository:** https://github.com/USERNAME/dcit201-assignment1-java-22470878

## How to run

You need JDK 17 or newer. Open a terminal in the repository folder, then run the commands for a question:

| Question | Commands |
|---|---|
| Q1 | `cd q1-encapsulation`, `javac *.java`, `java WalletTest` |
| Q2 | `cd q2-inheritance`, `javac *.java`, `java VehicleTest` |
| Q3 | `cd q3-polymorphism`, `javac *.java`, `java PayrollTest` |
| Q4 | `cd q4-abstraction`, `javac *.java`, `java NotificationTest` |

## Question 1: Encapsulation

### Output
```
Valid deposit of 8000: true
Invalid deposit of -50: false
Withdraw with wrong PIN: false
Successful withdrawal of 500: true
Transfer 300 to Kofi: true
Transfer to null: false
Transfer to same wallet: false
Withdraw more than balance: false
Withdraw 4500 (breaks daily limit): false
Change PIN with wrong old PIN: false
Change PIN to 3 digits: false
Change PIN correctly: true
Old PIN after change: false
Invalid phone caught: Phone number must be 10 digits starting with 0
Invalid PIN caught: PIN must be exactly 4 digits
Ama's transactions: 3
Ama Mensah (024****567): GHS 7200.00
Kofi Boateng (020****543): GHS 300.00
```

### Answer
There is no `setBalance()` because the balance should only change through a deposit, withdrawal or transfer, which check the rules first. A setter would let any code set any amount. There is no `getPin()` because the PIN is secret. The class only needs to check a PIN that someone enters, not give it out.

If `balance` were public, any code could write `wallet.balance = 1000000;` or make it negative. That would skip the PIN check, the daily limit and the transaction count.

## Question 2: Inheritance

### Output
```
Reg: GR-1234-24 | Capacity: 15 | Route: Madina - Legon
Fare for 20 km: GHS 19.00

Reg: GT-5678-23 | Capacity: 4 | A/C: Yes
Fare for 20 km: GHS 48.00

Reg: AS-2468-22 | Capacity: 45 | Company: STC
Fare for 20 km: GHS 50.00

Reg: GW-1357-25 | Capacity: 35 | Company: VIP Jeoun | Wi-Fi: Yes
Fare for 20 km: GHS 75.00
```

### Class hierarchy
```
Vehicle
├── Trotro
├── Taxi
└── IntercityBus
    └── VipBus
```

### Overriding getRegistrationNumber() in Taxi
```
Taxi cannot override getRegistrationNumber() in Vehicle
```
`getRegistrationNumber()` is declared `final` in `Vehicle`, so no subclass can override it. This guarantees that every vehicle returns its registration number in the same way.

## Question 3: Polymorphism

### Output
```
E001 | Akua Owusu | Salaried | GHS 4000.00
E002 | Yaw Darko | Hourly | GHS 4375.00
E003 | Efua Sam | Commission | GHS 2750.00
E004 | Kwame Asare | Intern | GHS 1200.00
Total payroll: GHS 12325.00
Default bonus for Akua Owusu: GHS 400.00
15% bonus for Akua Owusu: GHS 600.00
Akua Owusu is on a fixed amount
Yaw Darko worked 170.0 hours
Efua Sam sold GHS 15000.00
Kwame Asare is on a fixed amount
```

### Answer
**Compile-time polymorphism** is shown by the two `calculateBonus` methods in `Payroll`. They share a name but have different parameters, and the compiler picks one from the arguments.

**Run-time polymorphism** is shown by the subclasses overriding `calculatePay()` and `getRole()`. The method that runs depends on the actual object.

Each employee prints the correct role although the array type is `Employee[]` because Java uses dynamic method dispatch. The array type controls which methods can be called, but the object's real class decides which version runs.

## Question 4: Abstraction

### Output
```
SMS to 0241234567: Lab starts at 2pm today. (Cost: GHS 0.05)
SMS to 0209876543: Reminder: your DCIT 201 assign... (Cost: GHS 0.10)
FAILED: invalid SMS recipient 12345
Email to student@st.ug.edu.gh: Your results are now available... (Cost: GHS 0.00)
Push to tok_abc12345: New notice from the faculty. (Cost: GHS 0.00)
Total cost: GHS 0.15
SMS to 0241234567 scheduled for 2027-01-15 09:00
SMS to 0209876543 scheduled for 2027-01-15 09:00
Email to student@st.ug.edu.gh scheduled for 2027-01-15 09:00
```

### Trying new Notification(...)
```
 Notification is abstract; cannot be instantiated
```
`Notification` is abstract, so it cannot be created directly. It has abstract methods with no body, so a plain `Notification` would be incomplete.

`Notification` is an abstract class because all notifications share fields, a constructor, getters and the `send()` method. `Schedulable` is an interface because it only describes an ability that some notifications have. SMS and email can be scheduled, but push cannot. A class can also extend only one class but implement several interfaces.

## AI use statement
I used Claude (an AI tool by Anthropic) to explain the Java  and test programs, to draft this README including the answers, and to guide me in setting up IntelliJ and Git.