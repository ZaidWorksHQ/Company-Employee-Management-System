# Company-Employee-Management-System
-- COMPANY EMPLOYEE MANAGEMENT SYSTEM

CREATE DATABASE Company;

USE Company;

CREATE TABLE Division (
    div_id INT PRIMARY KEY,
    div_name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE Staff (
    staff_id INT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    pay DECIMAL(10,2) CHECK (pay > 0),
    hire_date DATE,
    div_id INT,
    FOREIGN KEY (div_id) REFERENCES Division(div_id)
);

INSERT INTO Division (div_id, div_name)
VALUES
    (1, 'Human Resources'),
    (2, 'Software Development'),
    (3, 'Marketing');

INSERT INTO Staff (staff_id, full_name, pay, hire_date, div_id)
VALUES
    (201, 'Rahul Sharma', 58000, '2020-02-15', 2),
    (202, 'Neha Verma', 48000, '2021-05-20', 1),
    (203, 'Karan Mehta', 75000, '2019-08-12', 2),
    (204, 'Sneha Kapoor', 42000, '2018-11-05', 3),
    (205, 'Vikas Singh', 35000, '2020-06-18', 1),
    (206, 'Pooja Nair', 46000, '2022-01-25', 2),
    (207, 'Arjun Patel', 32000, '2021-10-14', 3);

SELECT * FROM Division;

SELECT full_name, pay
FROM Staff
WHERE pay > 50000
ORDER BY pay DESC;

UPDATE Staff
SET pay = 68000
WHERE staff_id = 204;

DELETE FROM Staff
WHERE staff_id = 207;

SELECT div_id, SUM(pay) AS total_pay
FROM Staff
GROUP BY div_id;

SELECT div_id, AVG(pay) AS avg_pay
FROM Staff
GROUP BY div_id
HAVING AVG(pay) > 50000;

SELECT
    s.staff_id,
    s.full_name AS staff_name,
    s.pay,
    dv.div_name AS division_name
FROM Staff AS s
JOIN Division AS dv
    ON s.div_id = dv.div_id;
