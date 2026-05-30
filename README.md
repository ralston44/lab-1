# lab-1
-- Create a table
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Salary DECIMAL(10,2)
);

-- Insert data
INSERT INTO Employees (EmployeeID, FirstName, LastName, Salary)
VALUES
(1, 'John', 'Doe', 50000.00),
(2, 'Jane', 'Smith', 60000.00),
(3, 'Mike', 'Johnson', 55000.00);

-- Retrieve all records
SELECT * FROM Employees;

-- Retrieve employees with salary greater than 55000
SELECT FirstName, LastName, Salary
FROM Employees
WHERE Salary > 55000;

-- Update a record
UPDATE Employees
SET Salary = 65000
WHERE EmployeeID = 2;

-- Delete a record
DELETE FROM Employees
WHERE EmployeeID = 3;
