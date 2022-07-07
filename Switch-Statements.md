By their nature, switch statements always do N things. Unfortunately we can’t always avoid switch statements, but we can make sure that each switch statement is buried in a low-level class and is never repeated.  

We do this, of course, withpolymorphism.

## Original Implmentation
Consider CalculatePay method in [Payroll.cs](https://github.com/magarbikram/clean-code-rules-c-sharp/blob/main/CleanCode/Payroll.cs)

```csharp
public Money CalculatePay(Employee employee)
{
    switch (employee.Type)
    {
        case EmployeeType.Commissioned:
            return CalculateCommissionedPay(employee);
        case EmployeeType.Hourly:
            return CalculateHourlyPay(employee);
        case EmployeeType.Salaried:
            return CalculateSalariedPay(employee);
        default:
            throw new InvalidEmployeeTypeException(employee.Type);
    }
}

```

* There are several problem with this function.
* First it is large and when new employee type is added it will grow.
* Second, it very clearly does more than one thing.
* Third, it violates the [Single Responsibility Principle (SRP)](https://youtu.be/5RwhyZnVRS8) because there is more than one reason for it to change.
* Fourth, it violates the [Open Closed Principle (OCP)](https://youtu.be/VFlk43QGEgc) because it must change whenever new types are added
* But possibly the worst problem with this function is that there are an unlimited number of other functions that will have the same structure. For example we could have 
`IsPayday(Employee employee, Date date)` or `DeliverPay(Employee employee, Money pay)` or others that have a same switch structure

The solution to this problem is to bury the switch statement in the basement of an [ABSTRACT FACTORY](https://refactoring.guru/design-patterns/abstract-factory/csharp/example) and never let anyone see it. The factory will use the switch statement to create appropriate instances of the derivatives of Employee, and the various functions, such as CalculatePay, IsPayday, and DeliverPay, will be dispatched polymorphically through the Employee interface.

## Refactoring
[PayrollRefactor1.cs](https://github.com/magarbikram/clean-code-rules-c-sharp/blob/main/CleanCode/PayrollRefactor1.cs), [Employee.cs](https://github.com/magarbikram/clean-code-rules-c-sharp/blob/main/CleanCode/Employee.cs), [EmployeeFactory.cs](https://github.com/magarbikram/clean-code-rules-c-sharp/blob/main/CleanCode/EmployeeFactory.cs), [IEmployeeFactory.cs](https://github.com/magarbikram/clean-code-rules-c-sharp/blob/3eb19aacfe9d18daf9a3caf3baee3b58f4293413/CleanCode/IEmployeeFactory.cs)
```csharp
public abstract class Employee
{
    public EmployeeType Type { get; internal set; }
    public abstract bool IsPayDay();
    public abstract Money CalculatePay();
    public abstract void DeliverPay(Money pay);
}

----------------------------------------------------

public interface IEmployeeFactory
{
    Employee MakeEmployee(EmployeeRecord employeeRecord);
}

-------------------------------------------------------
public class EmployeeFactory : IEmployeeFactory
{
    public EmployeeFactory()
    {
    }

    public Employee MakeEmployee(EmployeeRecord employeeRecord)
    {
        switch (employeeRecord.Type)
        {
            case EmployeeType.Commissioned:
                return new CommissionedEmployee();
            case EmployeeType.Hourly:
                return new HourlyEmployee();
            case EmployeeType.Salaried:
                return new SalariedEmployee();
            default:
                throw new InvalidEmployeeTypeException(employeeRecord.Type);
        }
    }
}

----------------------------------------------------------------------------------
public class PayrollRefactor1
{
    public PayrollRefactor1()
    {
    }
    public Money CalculatePay(Employee employee)
    {
        return employee.CalculatePay();
    }
}


```
