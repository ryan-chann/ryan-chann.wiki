# Leetcode Database Easy Questions

## [Leetcode 175: Combine Two Tables] (https://leetcode.com/problems/combine-two-tables/description/)
```
    SELECT Person.firstName, Person.lastName, Address.city, Address.state
    FROM Person
    LEFT JOIN Address ON Person.personId = Address.personId
```

## [Leetcode 181: Employees Earning More Than Their Managers] (https://leetcode.com/problems/employees-earning-more-than-their-managers/description/)
```
    SELECT employee.name AS Employee
    FROM Employee AS employee
    JOIN Employee AS manager ON employee.managerId = manager.id
    WHERE employee.salary > manager.salary
```

## [Leetcode 182: Duplicate Emails](https://leetcode.com/problems/duplicate-emails/description/)
```
    SELECT email as Email
    FROM Person
    GROUP BY email
    HAVING COUNT(email) > 1
```

## [Leetcode 183: Customer Who Never Order](https://leetcode.com/problems/customers-who-never-order/description/)
```
    SELECT Customers.name AS Customers
    FROM Customers
    LEFT JOIN Orders ON Customers.id = Orders.customerId
    WHERE Orders.customerId IS NULL
```