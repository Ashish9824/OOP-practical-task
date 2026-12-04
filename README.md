# OOP-practical-task

### Task 1: Student Details Management

```cpp
#include <iostream>
#include <string>
using namespace std;

class Student {
private:
    string name;
    int rollNo;
    double marks;

public:
    Student(string n, int r, double m) {
        name = n;
        rollNo = r;
        marks = m;
    }

    void displayDetails() const {
        cout << "Student Name: " << name << endl;
        cout << "Roll No: " << rollNo << endl;
        cout << "Marks: " << marks << endl;
    }
};

int main() {
    Student s1("Rahul", 101, 85);
    Student s2("Priya", 102, 92);
    Student s3("Aman", 103, 78);

    s1.displayDetails();
    s2.displayDetails();
    s3.displayDetails();

    return 0;
}
```[cite: 1]

---

### Task 2: Bank Account Management

```cpp
#include <iostream>
#include <string>
using namespace std;

class BankAccount {
private:
    string accountHolder;
    string accountNumber;
    double balance;

public:
    BankAccount(string holder, string accNum, double initialBalance) {
        accountHolder = holder;
        accountNumber = accNum;
        balance = initialBalance;
    }

    void deposit(double amount) {
        balance += amount;
        cout << "Deposited: " << amount << endl;
    }

    void withdraw(double amount) {
        balance -= amount;
        cout << "Withdrawn: " << amount << endl;
    }

    double getBalance() const {
        return balance;
    }

    void displayAccount() const {
        cout << "Account Holder: " << accountHolder << endl;
        cout << "Account Number: " << accountNumber << endl;
    }
};

int main() {
    BankAccount acc("Rahul", "ACC1001", 5000);

    cout << "Account Holder: Rahul" << endl;
    cout << "Initial Balance: " << acc.getBalance() << endl;
    acc.deposit(2000);
    acc.withdraw(1000);
    cout << "Final Balance: " << acc.getBalance() << endl;

    return 0;
}
```[cite: 1]

---

### Task 3: Employee Salary Management

```cpp
#include <iostream>
#include <string>
using namespace std;

class Employee {
private:
    string employeeName;
    int employeeId;
    double salary;

public:
    Employee(string name, int id, double empSalary) {
        employeeName = name;
        employeeId = id;
        salary = empSalary;
    }

    void setSalary(double newSalary) {
        if (newSalary >= 0) {
            salary = newSalary;
        }
    }

    double getSalary() const {
        return salary;
    }

    void displayEmployee() const {
        cout << "Employee ID: " << employeeId << endl;
        cout << "Employee Name: " << employeeName << endl;
        cout << "Salary: " << salary << endl;
    }
};

int main() {
    Employee emp1("Aarav", 201, 45000);
    emp1.displayEmployee();

    emp1.setSalary(52000);
    cout << "Updated Salary: " << emp1.getSalary() << endl;

    return 0;
}
```[cite: 1, 2]

---

### Task 4: Mobile Phone Details

```cpp
#include <iostream>
#include <string>
using namespace std;

class Mobile {
private:
    string brand;
    string model;
    double price;

public:
    Mobile(string b, string m, double p) {
        brand = b;
        model = m;
        price = p;
    }

    void setPrice(double newPrice) {
        if (newPrice >= 0) {
            price = newPrice;
        }
    }

    double getPrice() const {
        return price;
    }

    void displayMobile() const {
        cout << "Brand: " << brand << endl;
        cout << "Model: " << model << endl;
        cout << "Price: " << price << endl;
    }
};

int main() {
    Mobile m1("Samsung", "Galaxy S23", 64999);
    Mobile m2("OnePlus", "12R", 39999);

    m1.displayMobile();
    cout << endl;
    m2.displayMobile();

    m2.setPrice(37999);
    cout << "\nUpdated Price of " << m2.getPrice() << endl;

    return 0;
}
```[cite: 2]

---

### Task 5: Product Inventory

```cpp
#include <iostream>
#include <string>
using namespace std;

class Product {
private:
    string productName;
    int productId;
    int quantity;

public:
    Product(string name, int id, int qty) {
        productName = name;
        productId = id;
        quantity = (qty >= 0) ? qty : 0;
    }

    void addStock(int qty) {
        if (qty > 0) {
            quantity += qty;
            cout << "Added " << qty << " units to " << productName << "." << endl;
        } else {
            cout << "Invalid stock quantity." << endl;
        }
    }

    void sellProduct(int qty) {
        if (qty <= 0) {
            cout << "Invalid sale quantity." << endl;
        } else if (qty > quantity) {
            cout << "Not enough stock available for " << productName << "." << endl;
        } else {
            quantity -= qty;
            cout << "Sold " << qty << " units of " << productName << "." << endl;
        }
    }

    void displayStock() const {
        cout << "Product ID: " << productId << endl;
        cout << "Product Name: " << productName << endl;
        cout << "Remaining Stock: " << quantity << endl;
    }
};

int main() {
    Product p1("Wireless Mouse", 301, 25);
    p1.addStock(10);
    p1.sellProduct(15);
    p1.sellProduct(30);
    p1.displayStock();

    return 0;
}
```[cite: 2]

---

### Bonus Challenge: Bank Account with Validation

```cpp
#include <iostream>
#include <string>
using namespace std;

class BankAccount {
private:
    string accountHolder;
    string accountNumber;
    double balance;

public:
    BankAccount(string holder, string accNum, double initialBalance) {
        accountHolder = holder;
        accountNumber = accNum;
        balance = (initialBalance >= 0) ? initialBalance : 0;
    }

    void deposit(double amount) {
        if (amount < 0) {
            cout << "Invalid deposit amount. Negative deposit rejected." << endl;
            return;
        }
        balance += amount;
        cout << "Deposited: " << amount << endl;
    }

    void withdraw(double amount) {
        if (amount <= 0) {
            cout << "Invalid withdrawal amount. Must be greater than zero." << endl;
            return;
        }
        if (amount > balance) {
            cout << "Insufficient Balance" << endl;
            return;
        }
        balance -= amount;
        cout << "Withdrawn: " << amount << endl;
    }

    double getBalance() const {
        return balance;
    }
};

int main() {
    BankAccount acc("Rahul", "ACC1001", 5000);

    cout << "Initial Balance: " << acc.getBalance() << endl;
    acc.deposit(-500);
    acc.deposit(2000);
    acc.withdraw(0);
    acc.withdraw(-200);
    acc.withdraw(10000);
    acc.withdraw(1000);
    cout << "Final Balance: " << acc.getBalance() << endl;

    return 0;
}
```[cite: 1, 2]

```
