# JDBC (Java Database Connectivity) — Comprehensive Notes

## 1. Introduction

**JDBC (Java Database Connectivity)** is a standard Java API (part of **Java SE**) that enables Java applications to connect to and interact with relational databases. Originally developed by Sun Microsystems, JDBC defines a uniform set of interfaces and classes so Java programs can:

- Establish connections to local, remote, or cloud-hosted databases
- Send SQL statements (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, DDL, and stored procedures)
- Retrieve and process tabular query results
- Manage database transactions (`commit`, `rollback`, savepoints, and isolation levels)

### What Is an API?

An **API (Application Programming Interface)** is a contract—a set of rules, interfaces, classes, and method signatures—that defines *how* software components communicate. In JDBC:

- **The JDBC API** defines *what* operations can be performed (abstract interfaces such as `Connection`, `Statement`, and `ResultSet`).
- **The JDBC Driver** (provided by the database vendor) implements *how* those operations are executed for a specific database engine.

### Prerequisites for Learning JDBC

1. **Core Java:** OOP concepts, interfaces, exception handling, and `try-with-resources`.
2. **Database Fundamentals:** Tables, rows, columns, primary/foreign keys, and ACID transactions.
3. **SQL:** Data Manipulation Language (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) and Data Definition Language (`CREATE`, `ALTER`, `DROP`).

### Why Learn JDBC?

- **Foundation of Java Frameworks:** Popular persistence frameworks—including **Hibernate**, **Spring JDBC**, **Spring Data JPA**, and **MyBatis**—all use JDBC internally under the hood. Understanding JDBC makes it much easier to tune performance, debug connection leaks, and troubleshoot framework issues.
- **Troubleshooting & Optimization:** Direct knowledge of `PreparedStatement` caching, batching, connection pooling, fetch sizes, and SQL execution helps eliminate bottlenecks.
- **Legacy & Lightweight Systems:** Many enterprise legacy applications and high-throughput microservices with strict performance or footprint requirements use raw JDBC or thin JDBC wrappers (`JdbcTemplate`, JDBI) directly.

### JDBC Version Evolution (Key Milestones)

| JDBC Version | Java Release | Key Additions & Changes |
|---|---|---|
| **JDBC 1.0 – 3.0** | JDK 1.1 – 5.0 | Core API (`Connection`, `Statement`, `ResultSet`), `DataSource`, `Savepoint`, `RowSet`, `getGeneratedKeys()` |
| **JDBC 4.0** | Java SE 6 | Automatic driver loading via SPI (`META-INF/services/java.sql.Driver`), `SQLXML`, enhanced `SQLException` hierarchy |
| **JDBC 4.1** | Java SE 7 | `AutoCloseable` support on `Connection`, `Statement`, `ResultSet` for `try-with-resources` |
| **JDBC 4.2** | Java SE 8 | `java.time` (`LocalDate`, `LocalTime`, `LocalDateTime`) mapping, `executeLargeUpdate()` / `executeLargeBatch()`, **removal of Type 1 JDBC-ODBC Bridge** |
| **JDBC 4.3** | Java SE 9+ | `ConnectionBuilder`, `ShardingKey`, `beginRequest()` / `endRequest()` for connection pools |

---

## 2. Need for JDBC: Storage, Persistence, and ODBC Comparison

Applications process data in memory, which raises a fundamental distinction between **temporary** and **permanent** storage:

1. **Temporary Storage (RAM):** Variables and objects live in Random Access Memory while the JVM is running. All data is lost when the application terminates or the machine shuts down.
2. **Permanent Storage (Persistence):** Data must be written to a durable medium—either the **file system** or a **database**—to survive beyond the application's lifecycle.

### File Handling (`java.io.*`) vs. Databases (JDBC)

While Java's `java.io.*` and `java.nio.*` packages can persist data to flat files on disk, flat files fall short for real-world applications:

| Aspect | File Handling (`java.io.*`) | Database via JDBC |
|---|---|---|
| **Data Organization** | Unstructured or custom-delimited text/binary | Structured tables with schemas, constraints, and relations |
| **Querying & Filtering** | Manual parsing and linear scanning in Java | Declarative, indexed SQL queries executed by the DBMS |
| **Concurrency** | Prone to race conditions and file corruption | ACID transactions, row/table locking, multi-user safety |
| **Security** | Limited to OS file permissions | User authentication, role-based access control, TLS encryption |
| **Scalability** | Degrades rapidly as file size grows | Built for large datasets, indexing, and remote/cloud access |

### JDBC vs. ODBC

Before JDBC, Microsoft's **ODBC (Open Database Connectivity)** was the primary standard for database access.

| Feature | ODBC | JDBC |
|---|---|---|
| **Introduced By** | Microsoft | Sun Microsystems (now Oracle / Java Community) |
| **Language Support** | Language-independent (C, C++, etc.) | Java only |
| **Programming Paradigm** | Procedural (C-style functions and pointers) | Object-oriented (Java classes and interfaces) |
| **Platform Dependency** | Requires native OS-specific ODBC drivers on the client | Platform-independent when using pure-Java (Type 3 / Type 4) drivers |
| **Suitability for Java** | Poor (requires native bridging and incurs JNI overhead) | Native to Java SE; optimal performance and portability |

---

## 3. Supported Databases & Database-Specific Drivers (JARs)

Any relational database (and many analytical or SQL-compatible engines) that supplies a JDBC driver can be accessed through the exact same JDBC API.

### Why a Database-Specific JAR Is Required

The `java.sql` package in the JDK mostly contains **interfaces** (`Connection`, `Statement`, `PreparedStatement`, `ResultSet`, `Driver`) with abstract method signatures—it contains no database-specific networking or wire-protocol logic.

Each database vendor compiles its own implementation classes (`.class` files) that translate JDBC calls into that database's wire protocol and packages them into a **JAR file** (the **JDBC Driver**). Adding this JAR to your project's **classpath** (or build tool dependencies) lets your Java code switch databases by changing only the **driver JAR**, **connection URL**, and any vendor-specific SQL dialect—with minimal or no changes to data-access code.

### Common Databases, Driver Classes, and JDBC URLs

| Database | Driver Artifact / JAR | Driver Class Name | Standard JDBC URL Format |
|---|---|---|---|
| **MySQL** | `mysql-connector-j-8.x.x.jar` | `com.mysql.cj.jdbc.Driver` | `jdbc:mysql://localhost:3306/<db_name>` |
| **PostgreSQL** | `postgresql-42.x.x.jar` | `org.postgresql.Driver` | `jdbc:postgresql://localhost:5432/<db_name>` |
| **Oracle Database** | `ojdbc11.jar` | `oracle.jdbc.OracleDriver` | `jdbc:oracle:thin:@localhost:1521/<service_name>` |
| **SQL Server (MSSQL)** | `mssql-jdbc-12.x.jar` | `com.microsoft.sqlserver.jdbc.SQLServerDriver` | `jdbc:sqlserver://localhost:1433;databaseName=<db_name>` |
| **SQLite** | `sqlite-jdbc-3.x.jar` | `org.sqlite.JDBC` | `jdbc:sqlite:/path/to/database.db` |

---

## 4. Components of JDBC

JDBC is best understood in terms of its **core runtime components** and **ecosystem/legacy components**:

### Core Runtime Components

1. **JDBC API (`java.sql.*` and `javax.sql.*`):**
   - `java.sql` provides core interfaces and classes for connections, SQL execution, results, transactions, and exceptions.
   - `javax.sql` provides enterprise extensions such as `DataSource`, connection pooling (`PooledConnection`, `ConnectionPoolDataSource`), distributed transactions (`XADataSource`), and `RowSet`.
2. **JDBC `DriverManager` and `DataSource`:**
   - `DriverManager` maintains a registry of loaded JDBC drivers and selects the matching driver when `getConnection(url, user, password)` is called.
   - `javax.sql.DataSource` is preferred in production applications because it supports connection pooling, distributed transactions, and externalized configuration.
3. **JDBC Drivers:**
   - Vendor-supplied implementations of the JDBC interfaces that convert Java calls into database-specific protocol messages.

### Ecosystem & Legacy Components

- **JDBC Test Suite:** A compliance test suite used by database vendors and driver developers to verify that a JDBC driver correctly implements the JDBC specification (CRUD operations, metadata, transactions, data types). It is a driver-certification tool, not part of application runtime code.
- **JDBC-ODBC Bridge (`sun.jdbc.odbc.JdbcOdbcDriver`):** A legacy Type 1 driver that translated JDBC calls into ODBC calls via native libraries. **Important:** *The JDBC-ODBC Bridge was deprecated and completely removed in **Java 8 (JDK 8)**; it is no longer part of modern Java.*

---

## 5. JDBC Architecture

The JDBC architecture is strictly **layered**, decoupling the Java application from vendor-specific database protocols:

```text
  +-----------------------------------+
  |         Java Application          |  (Standalone, Servlet, Spring, etc.)
  +-----------------------------------+
                    |
                    v
  +-----------------------------------+
  |             JDBC API              |  (java.sql.*, javax.sql.*)
  +-----------------------------------+
                    |
                    v
  +-----------------------------------+
  |     DriverManager / DataSource    |  (Selects & manages the driver / pool)
  +-----------------------------------+
                    |
                    v
  +-----------------------------------+
  |            JDBC Driver            |  (Vendor JAR: MySQL, Oracle, PostgreSQL)
  +-----------------------------------+
                    |
                    v
  +-----------------------------------+
  |       Data Source (Database)      |  (RDBMS / Cloud DB)
  +-----------------------------------+
```

### Layer Responsibilities

- **Application:** Any Java program that needs to read or write persistent data. It interacts only with the JDBC API and never communicates directly with the database engine.
- **JDBC API:** Exposes standardized contracts:
  - **Interfaces:** `Driver`, `Connection`, `Statement`, `PreparedStatement`, `CallableStatement`, `ResultSet`, `RowSet`, `ResultSetMetaData`, `DatabaseMetaData`, `Savepoint`, `Blob`, `Clob`, `DataSource`
  - **Classes:** `DriverManager`, `Types`, `SQLException`, `BatchUpdateException`, `Date`, `Time`, `Timestamp`
  - *(Note: `Blob` and `Clob` are **interfaces** in `java.sql`, not concrete classes.)*
- **DriverManager / DataSource:** `DriverManager` inspects registered drivers and delegates `getConnection(...)` to the first driver whose `acceptsURL(url)` returns `true`. `DataSource` typically delegates to a connection pool.
- **JDBC Driver:** Client-side adapter (located on the application's classpath) that translates JDBC calls into the database's native wire protocol or client API.
- **Data Source:** The target relational database storing the data.

---

## 6. JDBC Processing Models

Depending on deployment topology, JDBC supports two architectural models:

### 6.1 Two-Tier Architecture (Client/Server)

The Java application communicates directly with the database through a JDBC driver.

```text
[Java Client Application] ---> [JDBC Driver] ---> [Database Server]
```

- **How it works:** The client sends SQL statements directly to the database server (which may reside on the same machine or across a network), and the database returns results directly to the client.
- **Use case:** Desktop tools, local utilities, CLI scripts, small internal applications.
- **Drawback:** Database credentials, connection URLs, and business logic live on the client machine, increasing security exposure and limiting scalability.

### 6.2 Three-Tier Architecture (Multi-Tier)

A **middle tier** (application server / backend service) sits between the user-facing client and the database.

```text
[Client / Browser / UI] ---> [Application Server (Middle Tier)] ---> [JDBC Driver] ---> [Database Server]
```

- **How it works:** The client sends high-level requests (e.g., HTTP/REST) to the middle tier. The middle tier enforces authentication, business rules, and connection pooling, executes SQL via JDBC, processes the `ResultSet`, and returns formatted responses to the client.
- **Benefits:**
  - **Security:** Database credentials and direct network access stay confined to the server tier.
  - **Scalability:** Connection pools (e.g., HikariCP) in the middle tier multiplex thousands of client requests over a bounded number of database connections.
  - **Maintainability:** Business logic and SQL are centralized on the server.

### 6.3 Comparison

| Aspect | 2-Tier Architecture | 3-Tier Architecture |
|---|---|---|
| **Communication Path** | Client talks directly to the database | Client talks to middle tier; middle tier talks to database |
| **Security** | Lower; client holds DB access/credentials | Higher; DB is isolated behind the middle tier |
| **Scalability** | Limited by direct client connections | High; supports connection pooling and load balancing |
| **Complexity** | Simple to set up | More complex (requires application server / backend tier) |

---

## 7. Types of JDBC Drivers

JDBC drivers are categorized into four types based on how they translate JDBC calls and whether they rely on native (non-Java) code:

| Type | Name | Architecture / Mechanism | Pure Java? | Platform Independent? | Status / Notes |
|---|---|---|---|---|---|
| **Type 1** | **JDBC-ODBC Bridge Driver** | Translates JDBC calls into ODBC calls, which then use a native ODBC driver | No (uses native C/ODBC libraries) | No | **Removed in Java 8.** Slowest due to double translation. |
| **Type 2** | **Native-API Driver** | Converts JDBC calls into vendor-specific native client API calls (e.g., Oracle OCI C library) | Partially Java | No (requires native client binaries) | Faster than Type 1, but hard to deploy across OSes. |
| **Type 3** | **Network Protocol Driver** | Sends JDBC calls over a database-independent network protocol to a middleware server, which translates them for the target DB | Yes (client side) | Yes | Good for multi-DB routing, but adds middleware complexity. |
| **Type 4** | **Thin Driver (Direct-to-DB Pure Java)** | Communicates directly with the database server using the vendor's native wire protocol | **Yes (100% Pure Java)** | **Yes** | **Industry standard.** Fastest and easiest to deploy (single JAR). |

---

## 8. Core JDBC API Reference

### Key Interfaces (`java.sql.*` & `javax.sql.*`)

*(All major resource interfaces—`Connection`, `Statement`, `PreparedStatement`, `CallableStatement`, and `ResultSet`—extend `java.lang.AutoCloseable`, enabling automatic cleanup with `try-with-resources`.)*

| Interface | Package | Purpose |
|---|---|---|
| `Driver` | `java.sql` | Implemented by every vendor driver; entry point for creating `Connection` objects. |
| `Connection` | `java.sql` | Represents an active database session; creates statements and manages transactions (`setAutoCommit()`, `commit()`, `rollback()`, `setSavepoint()`). |
| `Statement` | `java.sql` | Executes static SQL queries (`executeQuery()`, `executeUpdate()`, `execute()`). |
| `PreparedStatement` | `java.sql` | Subinterface of `Statement`; represents a precompiled, parameterized SQL statement (`?` placeholders). |
| `CallableStatement` | `java.sql` | Subinterface of `PreparedStatement`; executes database stored procedures and functions (`IN`, `OUT`, `INOUT` parameters). |
| `ResultSet` | `java.sql` | Cursor-based table of data returned by a `SELECT` query; navigated via `next()` and read via `getInt()`, `getString()`, `getObject()`, etc. |
| `RowSet` | `javax.sql` | JavaBeans-compliant wrapper around `ResultSet` (supports disconnected/scrollable modes such as `CachedRowSet`). |
| `ResultSetMetaData` | `java.sql` | Describes the structure of a `ResultSet` (column count, names, labels, SQL types). |
| `DatabaseMetaData` | `java.sql` | Describes the database and driver (DBMS version, supported isolation levels, tables, primary keys). |
| `Savepoint` | `java.sql` | Marks a point within a transaction to which `conn.rollback(savepoint)` can partially roll back. |
| `Blob` / `Clob` | `java.sql` | Interfaces representing SQL Binary Large Objects and Character Large Objects (via SQL locators). |
| `DataSource` | `javax.sql` | Factory for `Connection` objects; preferred over `DriverManager` for connection pooling and JNDI. |

### Key Classes & Exceptions (`java.sql.*`)

| Class | Purpose |
|---|---|
| `DriverManager` | Static utility class that manages registered `Driver` implementations and opens `Connection` objects. |
| `Types` | Defines integer constants identifying generic SQL/JDBC types (e.g., `Types.INTEGER`, `Types.VARCHAR`, `Types.NULL`). |
| `SQLException` | Checked exception thrown on database access errors, invalid SQL, or constraint violations (exposes `getErrorCode()`, `getSQLState()`, and chained `getNextException()`). |
| `BatchUpdateException` | Subclass of `SQLException` thrown when an error occurs during `executeBatch()`, exposing `getUpdateCounts()`. |
| `Date` / `Time` / `Timestamp` | SQL date/time wrappers extending `java.util.Date` (prefer `java.time.LocalDate` / `LocalDateTime` via `setObject()` / `getObject()` in JDBC 4.2+). |

---

## 9. Development Environment & Database Setup

### 9.1 Adding the JDBC Driver to Your Project

1. **Manual JAR Setup (Eclipse / IntelliJ):**
   - Download the vendor driver (e.g., **MySQL Connector/J** platform-independent `.zip` from `dev.mysql.com/downloads/connector/j/`).
   - Extract the archive to obtain `mysql-connector-j-8.x.x.jar`.
   - In Eclipse: *Right-click Project → Build Path → Configure Build Path → Libraries → Classpath → Add External JARs* (or group into a reusable **User Library**).
2. **Modern Build Tools (Recommended):**
   - **Maven (`pom.xml`):**
     ```xml
     <dependency>
         <groupId>com.mysql</groupId>
         <artifactId>mysql-connector-j</artifactId>
         <version>8.4.0</version>
     </dependency>
     ```
   - **Gradle (`build.gradle`):**
     ```groovy
     implementation 'com.mysql:mysql-connector-j:8.4.0'
     ```

### 9.2 Sample MySQL Database & Table Setup

Using MySQL Workbench or the MySQL CLI:

```sql
CREATE DATABASE jdbclearning;
USE jdbclearning;

CREATE TABLE studentInfo (
    id INT NOT NULL,
    sname VARCHAR(40) NOT NULL,
    sage INT NOT NULL,
    scity VARCHAR(40) NOT NULL,
    PRIMARY KEY (id)
);
```

*(Note: Table names in MySQL are case-sensitive on Linux/macOS file systems depending on `lower_case_table_names`. Keep `studentInfo` consistent across SQL and Java code.)*

---

## 10. Seven Steps to Develop a JDBC Application

Every standard JDBC workflow follows these seven steps:

1. **Import the JDBC Package:** `import java.sql.*;`
2. **Load and Register the Driver:** *(Automatic since JDBC 4.0; see Section 11.)*
3. **Establish the Connection:** Call `DriverManager.getConnection(url, user, password)` (or `dataSource.getConnection()`) to obtain a `Connection`.
4. **Create a Statement Object:** Call `conn.createStatement()`, `conn.prepareStatement(sql)`, or `conn.prepareCall(sql)`.
5. **Execute the Query:** Use `executeQuery()`, `executeUpdate()`, or `execute()`.
6. **Process the Result:** Iterate through `ResultSet` (for `SELECT`) or inspect the affected row count (for DML).
7. **Close the Resources:** Close `ResultSet`, `Statement`, and `Connection` (preferably via `try-with-resources`).

### Anatomy of a JDBC URL

```text
jdbc:mysql://localhost:3306/jdbclearning
 |     |        |       |        |
 |     |        |       |        +-- Database (schema) name
 |     |        |       +----------- Port number (MySQL default: 3306)
 |     |        +------------------- Hostname or IP address
 |     +---------------------------- Sub-protocol (database vendor)
 +---------------------------------- Main protocol (always "jdbc")
```

Optional query parameters can be appended to the URL (e.g., `?useSSL=false&serverTimezone=UTC&rewriteBatchedStatements=true`).

### Minimal Working Skeleton

```java
import java.sql.*;

public class LaunchApp {
    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/jdbclearning";
        String user = "root";
        String password = "your_password";

        try (Connection conn = DriverManager.getConnection(url, user, password);
             Statement stmt = conn.createStatement()) {

            System.out.println("Connected successfully!");
            // Execute queries and process results here

        } catch (SQLException e) {
            System.err.println("SQLState: " + e.getSQLState() + " | ErrorCode: " + e.getErrorCode());
            e.printStackTrace();
        }
    }
}
```

---

## 11. Deep Dive: `Class.forName()`, Driver Registration & `DataSource`

### How `Class.forName()` Works

`Class.forName(String className)` is a static method in `java.lang.Class` (part of the **Java Reflection API**). Calling it dynamically loads and initializes the specified class into the JVM at runtime without instantiating it with `new`.

When a class is initialized, its **`static` initializer block** runs automatically. Every JDBC driver class contains a static block that registers an instance of itself with `DriverManager`:

```java
// Inside com.mysql.cj.jdbc.Driver (simplified)
static {
    try {
        DriverManager.registerDriver(new Driver());
    } catch (SQLException e) {
        throw new RuntimeException("Can't register driver!", e);
    }
}
```

So calling `Class.forName("com.mysql.cj.jdbc.Driver");` loads the MySQL driver class, triggers its static block, and registers it with `DriverManager`.

### Alternative Manual Registration

You can also register a driver directly:

```java
DriverManager.registerDriver(new com.mysql.cj.jdbc.Driver());
```

*(Caution: Calling `new com.mysql.cj.jdbc.Driver()` already loads the class and runs its `static` block, so passing it to `DriverManager.registerDriver(...)` registers the driver **twice** and hardcodes a compile-time dependency on the vendor driver class.)*

### JDBC 4.0+ Automatic Driver Loading (SPI)

Since **JDBC 4.0 (Java 6)**, neither `Class.forName()` nor `DriverManager.registerDriver()` is required:

- Driver JARs include a service-provider file at `META-INF/services/java.sql.Driver` containing the fully qualified driver class name.
- When `DriverManager.getConnection(...)` is called, Java's `ServiceLoader` automatically discovers and loads all JDBC drivers present on the classpath.
- *(Note: `Class.forName()` is still occasionally seen in legacy codebases or specialized OSGi/servlet container environments where automatic SPI discovery is restricted.)*

### `DriverManager` vs. `DataSource` (Connection Pooling)

Opening a raw TCP socket and authenticating a database session via `DriverManager.getConnection()` is expensive (often tens of milliseconds per call). In multi-user server applications:

- **`javax.sql.DataSource`** abstracts connection acquisition behind a factory interface.
- Production applications pair `DataSource` with a **connection pool** (such as **HikariCP**, **Apache DBCP2**, or **c3p0**).
- The pool keeps a warm set of physical `Connection` objects open; calling `dataSource.getConnection()` borrows an idle connection in microseconds, and calling `conn.close()` returns it to the pool instead of tearing down the TCP socket.

---

## 12. CRUD Operations with `Statement`

`Statement` provides three primary execution methods depending on the SQL command:

| Method | SQL Operations | Return Type | Meaning of Return Value |
|---|---|---|---|
| `executeUpdate(sql)` | `INSERT`, `UPDATE`, `DELETE`, DDL (`CREATE`, `DROP`) | `int` | Number of rows affected (`0` for DDL or when no rows matched) |
| `executeQuery(sql)` | `SELECT` | `ResultSet` | Tabular result set containing matching rows |
| `execute(sql)` | Any SQL (dynamic/multi-result/stored proc) | `boolean` | `true` if the first result is a `ResultSet`; `false` if it's an update count or no result |

### 12.1 Insert (`INSERT`)

```java
String sql = "INSERT INTO studentInfo (id, sname, sage, scity) VALUES (1, 'Rohan', 17, 'Bengaluru')";
int rowsAffected = stmt.executeUpdate(sql);

if (rowsAffected > 0) {
    System.out.println("Insertion successful! Rows affected: " + rowsAffected);
} else {
    System.out.println("Insertion failed. No rows affected.");
}
```

### 12.2 Update (`UPDATE`)

```java
String sql = "UPDATE studentInfo SET sage = 24 WHERE id = 2";
int rowsAffected = stmt.executeUpdate(sql);

if (rowsAffected > 0) {
    System.out.println("Update successful! Rows affected: " + rowsAffected);
} else {
    System.out.println("Update failed. No matching record found.");
}
```

### 12.3 Retrieve (`SELECT`) & `ResultSet` Capabilities

`ResultSet` maintains a cursor initially positioned **before the first row**. Calling `rs.next()` advances the cursor by one row and returns `false` when no rows remain. Columns can be read by **1-based column index** or **column name** (column name is safer and self-documenting):

```java
String sql = "SELECT id, sname, sage, scity FROM studentInfo";
try (ResultSet rs = stmt.executeQuery(sql)) {
    while (rs.next()) {
        int id = rs.getInt("id");
        String name = rs.getString("sname");
        int age = rs.getInt("sage");
        String city = rs.getString("scity");
        System.out.println(id + " | " + name + " | " + age + " | " + city);
    }
}
```

#### `ResultSet` Types, Concurrency & Metadata

By default, `createStatement()` produces a `TYPE_FORWARD_ONLY` and `CONCUR_READ_ONLY` `ResultSet`. You can configure scrollability and updatability when creating the statement:

```java
Statement stmt = conn.createStatement(
    ResultSet.TYPE_SCROLL_INSENSITIVE,
    ResultSet.CONCUR_READ_ONLY
);
```

- **Scroll types:** `TYPE_FORWARD_ONLY` (default, fastest), `TYPE_SCROLL_INSENSITIVE` (supports `previous()`, `first()`, `last()`, `absolute(n)`, does not reflect concurrent DB edits), `TYPE_SCROLL_SENSITIVE` (reflects concurrent DB edits).
- **Inspecting unknown schemas dynamically:** Use `ResultSetMetaData`:
  ```java
  ResultSetMetaData meta = rs.getMetaData();
  int colCount = meta.getColumnCount();
  for (int i = 1; i <= colCount; i++) {
      System.out.println(meta.getColumnLabel(i) + " (" + meta.getColumnTypeName(i) + ")");
  }
  ```

### 12.4 Delete (`DELETE`)

```java
String sql = "DELETE FROM studentInfo WHERE id = 2";
int rowsAffected = stmt.executeUpdate(sql);

if (rowsAffected > 0) {
    System.out.println("Record deleted successfully!");
} else {
    System.out.println("No record found for the given ID.");
}
```

### 12.5 Universal Execution with `execute()`

When the SQL query type is unknown at compile time—or when executing scripts/stored procedures that return multiple results—use `execute()` with `getResultSet()`, `getUpdateCount()`, and `getMoreResults()`:

```java
boolean hasResultSet = stmt.execute(sql);

if (hasResultSet) {
    try (ResultSet rs = stmt.getResultSet()) {
        while (rs.next()) {
            System.out.println(
                rs.getInt(1) + " " + rs.getString(2) + " " + rs.getInt(3) + " " + rs.getString(4)
            );
        }
    }
} else {
    int rowsAffected = stmt.getUpdateCount(); // returns -1 if no more results
    System.out.println("Non-SELECT executed. Rows affected: " + rowsAffected);
}
```

---

## 13. Exception Handling, Resource Management & Utility Design

Database connections, statements, and result sets consume scarce OS sockets and database server memory. Failing to close them causes **connection leaks** and **memory leaks**.

### 13.1 Classic `try-catch-finally` vs. Modern `try-with-resources`

- **Classic `try-catch-finally`:** Must declare resources as `null` before `try` and close them in **reverse order of creation** (`ResultSet` → `Statement` → `Connection`) with explicit `null` checks inside `finally` to avoid `NullPointerException`.
- **Modern `try-with-resources` (Java 7+, Recommended):** Automatically closes all `AutoCloseable` resources in reverse order when the `try` block exits, even if an exception is thrown (and preserves suppressed exceptions cleanly).

### 13.2 Reusable JDBC Utility Class (`JdbcUtil`)

Centralizing configuration, connection creation, and null-safe resource cleanup in a utility class eliminates boilerplate across your application:

```java
import java.sql.*;

public final class JdbcUtil {
    private static final String URL = "jdbc:mysql://localhost:3306/jdbclearning";
    private static final String USER = "root";
    private static final String PASSWORD = "your_password";

    private JdbcUtil() {
        // Prevent instantiation of utility class
    }

    static {
        // Explicit loading (optional in JDBC 4.0+, useful for legacy compatibility)
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
        } catch (ClassNotFoundException e) {
            throw new ExceptionInInitializerError("MySQL JDBC Driver not found: " + e.getMessage());
        }
    }

    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASSWORD);
    }

    public static void closeResources(ResultSet rs, Statement stmt, Connection conn) {
        try {
            if (rs != null) rs.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        try {
            if (stmt != null) stmt.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        try {
            if (conn != null) conn.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```

*(Closing each resource in its own `try-catch` block guarantees that a failure while closing `rs` will never prevent `stmt` and `conn` from being closed.)*

---

## 14. `PreparedStatement`: Parameterized & Secure Queries

`PreparedStatement` extends `Statement` and represents a **precompiled SQL statement** with `?` placeholders for dynamic parameters.

### Why `PreparedStatement` Is Preferred Over `Statement`

1. **SQL Injection Prevention:** With `Statement`, concatenating user input directly into SQL strings allows malicious input (e.g., `' OR '1'='1`) to alter the SQL command structure. `PreparedStatement` binds values strictly as typed data parameters, neutralizing SQL injection.
2. **Precompilation & Performance:** The database parses, validates, and compiles the query execution plan once when `prepareStatement(sql)` is called, and subsequent executions reuse that plan. *(Note: On MySQL Connector/J, server-side prepared statements are enabled with `useServerPrepStmts=true`; otherwise the driver emulates them client-side while still protecting against SQL injection.)*
3. **Type Safety & Null Handling:** Setter methods (`setInt()`, `setString()`, `setDouble()`, `setObject()`, etc.) enforce types and handle quoting/escaping automatically. Parameter indices are **1-based** (`1, 2, 3, ...`). To bind a SQL `NULL`, use `pstmt.setNull(index, Types.VARCHAR)` (or the matching `java.sql.Types` constant).
4. **Retrieving Auto-Generated Keys:** For `AUTO_INCREMENT` / `SERIAL` primary keys, pass `Statement.RETURN_GENERATED_KEYS` and read `pstmt.getGeneratedKeys()`.

### 14.1 `Statement` vs. `PreparedStatement`

| Feature | `Statement` | `PreparedStatement` |
|---|---|---|
| **Hierarchy** | Base interface | Subinterface (`PreparedStatement extends Statement`) |
| **Creation** | `conn.createStatement()` (no SQL passed) | `conn.prepareStatement(sql)` (SQL passed upfront) |
| **Parameterization** | None; values concatenated into SQL string | Uses `?` placeholders bound via `setXxx(index, value)` |
| **SQL Injection** | **Vulnerable** if input is concatenated | **Protected** against SQL injection |
| **Compilation** | Parsed & compiled on every execution | Precompiled once; execution plan reused |
| **Reusability** | Same `Statement` can run different SQL strings | Bound to one SQL template; reused with different arguments |
| **Best Use Case** | Static DDL (`CREATE TABLE`) with no user input | All dynamic or repeated DML/queries (`INSERT`, `UPDATE`, `DELETE`, `SELECT`) |

### 14.2 CRUD Examples with `PreparedStatement`

#### Insert (with `Scanner` Input & Auto-Generated Keys Note)

```java
String sql = "INSERT INTO studentInfo (id, sname, sage, scity) VALUES (?, ?, ?, ?)";

try (Connection conn = JdbcUtil.getConnection();
     PreparedStatement pstmt = conn.prepareStatement(sql);
     Scanner scan = new Scanner(System.in)) {

    System.out.print("Enter ID: ");
    int id = scan.nextInt();
    scan.nextLine(); // consume trailing newline

    System.out.print("Enter Name: ");
    String name = scan.nextLine();

    System.out.print("Enter Age: ");
    int age = scan.nextInt();
    scan.nextLine();

    System.out.print("Enter City: ");
    String city = scan.nextLine();

    pstmt.setInt(1, id);
    pstmt.setString(2, name);
    pstmt.setInt(3, age);
    pstmt.setString(4, city);

    int rowsAffected = pstmt.executeUpdate();
    System.out.println(rowsAffected > 0 ? "Data inserted successfully!" : "Insertion failed.");
} catch (SQLException e) {
    e.printStackTrace();
}
```

#### Update

```java
String sql = "UPDATE studentInfo SET sage = ? WHERE id = ?";

try (Connection conn = JdbcUtil.getConnection();
     PreparedStatement pstmt = conn.prepareStatement(sql)) {

    pstmt.setInt(1, 24); // new age
    pstmt.setInt(2, 2);  // target student id

    int rowsAffected = pstmt.executeUpdate();
    System.out.println(rowsAffected > 0 ? "Updated " + rowsAffected + " row(s)." : "No record found.");
}
```

#### Delete

```java
String sql = "DELETE FROM studentInfo WHERE id = ?";

try (Connection conn = JdbcUtil.getConnection();
     PreparedStatement pstmt = conn.prepareStatement(sql)) {

    pstmt.setInt(1, 2);

    int rowsAffected = pstmt.executeUpdate();
    System.out.println(rowsAffected > 0 ? "Deleted successfully!" : "No record found for ID.");
}
```

#### Retrieve (`SELECT`) with Empty-Result Handling

Because `rs.next()` advances the cursor, checking `if (!rs.next())` consumes the first row if present. Use a `do-while` loop in the `else` branch so the first row is not skipped:

```java
String sql = "SELECT id, sname, sage, scity FROM studentInfo WHERE id = ?";

try (Connection conn = JdbcUtil.getConnection();
     PreparedStatement pstmt = conn.prepareStatement(sql)) {

    pstmt.setInt(1, 1);

    try (ResultSet rs = pstmt.executeQuery()) {
        if (!rs.next()) {
            System.out.println("No data found for the given ID.");
        } else {
            do {
                System.out.println("ID: " + rs.getInt("id"));
                System.out.println("Name: " + rs.getString("sname"));
                System.out.println("Age: " + rs.getInt("sage"));
                System.out.println("City: " + rs.getString("scity"));
            } while (rs.next());
        }
    }
}
```

---

## 15. `CallableStatement` (Stored Procedures & Functions)

`CallableStatement` extends `PreparedStatement` and is used to invoke database **stored procedures** and **functions** using JDBC escape syntax (`{call ...}`):

- `IN` parameters are set with `setXxx(...)`.
- `OUT` and `INOUT` parameters must be registered before execution with `registerOutParameter(index, Types.XXX)` and read afterward with `getXxx(index)`.

```java
String callSql = "{call getStudentNameById(?, ?)}"; // 1: IN id, 2: OUT sname

try (Connection conn = JdbcUtil.getConnection();
     CallableStatement cstmt = conn.prepareCall(callSql)) {

    cstmt.setInt(1, 1);
    cstmt.registerOutParameter(2, Types.VARCHAR);

    cstmt.execute();
    String studentName = cstmt.getString(2);
    System.out.println("Student Name: " + studentName);
}
```

---

## 16. Transaction Management & Isolation Levels

By default, JDBC connections run in **auto-commit mode** (`conn.getAutoCommit() == true`), meaning every single SQL statement is committed immediately upon execution. For multi-step operations that must succeed or fail together (e.g., bank transfers), disable auto-commit and manage transactions explicitly:

```java
try (Connection conn = JdbcUtil.getConnection()) {
    conn.setAutoCommit(false);
    try (PreparedStatement debit = conn.prepareStatement("UPDATE accounts SET balance = balance - ? WHERE id = ?");
         PreparedStatement credit = conn.prepareStatement("UPDATE accounts SET balance = balance + ? WHERE id = ?")) {

        debit.setDouble(1, 500.0);
        debit.setInt(2, 101);
        debit.executeUpdate();

        credit.setDouble(1, 500.0);
        credit.setInt(2, 102);
        credit.executeUpdate();

        conn.commit();
    } catch (SQLException e) {
        conn.rollback(); // Roll back all changes in this transaction
        throw e;
    } finally {
        conn.setAutoCommit(true); // Restore default before returning to a pool
    }
}
```

- **Partial Rollback with `Savepoint`:** `Savepoint sp = conn.setSavepoint("sp1");` allows `conn.rollback(sp)` to undo only operations performed after `sp1`.
- **Transaction Isolation Levels (`conn.setTransactionIsolation(...)`):**
  - `Connection.TRANSACTION_READ_UNCOMMITTED`: Allows dirty reads, non-repeatable reads, phantom reads.
  - `Connection.TRANSACTION_READ_COMMITTED`: Prevents dirty reads (PostgreSQL/Oracle default).
  - `Connection.TRANSACTION_REPEATABLE_READ`: Prevents dirty and non-repeatable reads (MySQL InnoDB default).
  - `Connection.TRANSACTION_SERIALIZABLE`: Strictest isolation; prevents phantom reads as well.

---

## 17. Batch Updates

**Batch Update** groups multiple non-`SELECT` SQL operations (`INSERT`, `UPDATE`, `DELETE`) and sends them to the database in fewer network round-trips rather than executing each statement individually.

### Why Use Batch Updates?

- **Reduced Network Round-Trips:** Eliminates per-query network latency during bulk operations.
- **Higher Throughput:** Ideal for mass data ingestion, bulk updates, or cleanup jobs.
- **Works with Both `Statement` and `PreparedStatement`:**
  - `Statement` batches different SQL strings.
  - `PreparedStatement` batches multiple parameter sets against a single precompiled SQL template (most efficient).
- **MySQL Performance Tip:** Append `rewriteBatchedStatements=true` to the MySQL JDBC URL so the driver rewrites batched `INSERT`s into multi-row statements (`INSERT INTO t VALUES (...), (...), (...)`) over the wire.

### Core Batch Methods

- `addBatch()` / `addBatch(String sql)`: Queues the current parameter set (or SQL string) into the local batch without executing it yet.
- `executeBatch()` (or `executeLargeBatch()` in JDBC 4.2+ for `long[]`): Submits all queued commands to the database and returns an `int[]` array where each element corresponds to a command in the batch:
  - `>= 0`: Number of rows affected by that command.
  - `Statement.SUCCESS_NO_INFO` (`-2`): Command succeeded, but the affected row count is unavailable.
  - `Statement.EXECUTE_FAILED` (`-3`): Command failed (often accompanied by `BatchUpdateException`).
- `clearBatch()`: Clears any queued commands from the batch.

### Transactional Batch Update Example

Wrapping a batch in an explicit transaction (`setAutoCommit(false)`) with deterministic `rollback()` ensures **atomicity** (all succeed or all roll back) and significantly improves write performance:

```java
import java.sql.*;
import java.util.Arrays;

public class BatchUpdateExample {
    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/jdbclearning";
        String user = "root";
        String password = "your_password";
        String sql = "UPDATE studentInfo SET sage = ? WHERE id = ?";

        try (Connection conn = DriverManager.getConnection(url, user, password)) {
            conn.setAutoCommit(false); // Start transaction

            try (PreparedStatement pstmt = conn.prepareStatement(sql)) {
                pstmt.setInt(1, 20);
                pstmt.setInt(2, 1);
                pstmt.addBatch();

                pstmt.setInt(1, 24);
                pstmt.setInt(2, 5);
                pstmt.addBatch();

                pstmt.setInt(1, 16);
                pstmt.setInt(2, 44);
                pstmt.addBatch();

                int[] rowsAffected = pstmt.executeBatch();
                conn.commit(); // Commit all updates atomically

                System.out.println("Batch result: " + Arrays.toString(rowsAffected));
            } catch (BatchUpdateException bue) {
                conn.rollback();
                System.err.println("Batch failed: " + bue.getMessage());
                System.err.println("Partial counts: " + Arrays.toString(bue.getUpdateCounts()));
            } catch (SQLException e) {
                conn.rollback();
                throw e;
            } finally {
                conn.setAutoCommit(true);
            }
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```

---

## 18. Advantages, Limitations & Quick Summary

### Advantages of JDBC

- Standard, vendor-neutral API across relational databases (`java.sql.*`, `javax.sql.*`)
- Full control over raw SQL, transactions, isolation levels, and batching
- Built-in SQL injection protection and precompilation via `PreparedStatement`
- Platform independence when paired with Type 3 or Type 4 pure-Java drivers
- Foundation underlying higher-level Java persistence frameworks (Hibernate, Spring Data JPA)

### Limitations of JDBC

- Verbose boilerplate if used directly without a helper/framework (connection handling, mapping `ResultSet` rows to Java objects)
- Requires writing and maintaining raw SQL strings manually
- Checked `SQLException` handling can clutter business logic
- Does not provide built-in object-relational mapping (ORM), caching, or connection pooling out of the box (though `DataSource` pools like HikariCP solve pooling)

### Quick Summary

- **JDBC** bridges Java applications and relational databases using standard interfaces (`java.sql.*`, `javax.sql.*`) and vendor-specific driver JARs.
- **Type 4 (Thin)** pure-Java drivers are the modern standard; **Type 1 (JDBC-ODBC Bridge)** was removed in Java 8.
- **3-Tier Architecture** with `DataSource` connection pooling is preferred in production for security, centralized logic, and scalability.
- **JDBC 4.0+** loads drivers automatically via SPI, making `Class.forName()` optional.
- Always prefer **`PreparedStatement`** over `Statement` for dynamic queries, **`try-with-resources`** for leak-free cleanup, and **explicit transactions + batching** for multi-step or bulk writes.