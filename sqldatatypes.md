# SQL Data Types

## Exact Numeric Datatype

```sql
CREATE TABLE Product_Sales (
    ProductID INT PRIMARY KEY,
    Quantity SMALLINT,
    UnitPrice DECIMAL(10,2),
    TotalAmount DECIMAL(10,2)
);
```

## Approximate Numeric Datatype

```sql
CREATE TABLE Measurements (
    SensorID INT,
    Temperature FLOAT,
    Humidity REAL
); 
```

## Character and String Datatype

```sql
CREATE TABLE Employee_Info (
    EmpID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName CHAR(30),
    Bio TEXT
);
```

## Unicode Character String Datatype

```sql
CREATE TABLE International_Users (
    UserID INT PRIMARY KEY,
    FullName NVARCHAR(100),
    Country NCHAR(50)
); 
```

## Date and Time Datatype

```sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    OrderDate DATE,
    OrderTime TIME,
    ShippedAt DATETIME
);
```

## Binary Datatypes in SQL

```sql
CREATE TABLE Product_Images (
    ImageID INT PRIMARY KEY,
    ImageName VARCHAR(100),
    ImageData VARBINARY(MAX)
);
```

## Boolean Datatype in SQL

```sql
CREATE TABLE User_Status (
    UserID INT PRIMARY KEY,
    IsActive BIT,
    IsVerified BIT
);
```

## XML Datatypes

```sql
CREATE TABLE XML_Records (
    RecordID INT PRIMARY KEY,
    ConfigData XML
)
```

## Spatial Datatype (Geometry)

```sql
CREATE TABLE Locations (
    LocationID INT PRIMARY KEY,
    Area GEOMETRY
);
```
