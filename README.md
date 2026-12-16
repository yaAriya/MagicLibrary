# MagicLibrary

MagicLibrary is a small Java console project for managing a library.  
It works with users and books, and it supports basic actions like reading data, adding records, and renting or returning books.

The project can work in two ways:
- **MySQL mode (current default):** stores data in a MySQL database through Hibernate.
- **File mode:** stores data in text files (`book.txt`, `user.txt`) through file-based DAO classes.

You can also see commented code for the file mode (for example `initializeCache()` in services and file-based DAOs). It shows prepared logic for loading file data into memory cache.

## Technologies

- Java 17+ (Maven compiler is set to 21)
- Maven
- Spring (Context, ORM, Transaction)
- Hibernate ORM
- MySQL
- HikariCP (connection pool)
- Log4j2 / SLF4J
- AspectJ (AOP) and JUnit 5 + Mockito for tests

## Project structure and patterns

The project uses a simple layered architecture:

- `entity` - data models (`User`, `Book`)
- `dao` - data access layer (interfaces and implementations)
- `service` - business logic and validation flow
- `config` - Spring and Hibernate configuration
- `aspect` / `annotation` - AOP logging with `@Loggable`

Main patterns and ideas used in the project:

- **Layered architecture** (controller/invoker -> service -> DAO -> database/file)
- **Interface + implementation** (for services, DAOs, readers, writers, converters)
- **Dependency Injection** with Spring annotations and Java config
- **DAO pattern** with two storage options: MySQL-based and file-based
- **AOP logging** for service methods
- **Transaction management** with Spring (`@Transactional`)
- **Custom runtime exceptions** for clear error handling (for example: `BookServiceException`, `UserServiceException`, `InvalidEntityException`, `EntityNotFoundException`, `BookDaoException`, `ApplicationConfigException`, `BookFileReaderException`, `BookFileWriterException`)

## Data storage modes

- **Database mode:** uses `MySQLBasedBookDao` and `MySQLBasedUserDao` (this is the default option now, marked with `@Primary`).
- **File mode:** uses `FileBasedBookDao` and `FileBasedUserDao` and works with `book.txt` / `user.txt`.
- In the code, there are commented parts for file mode cache loading (for example `initializeCache()` in services and file-based DAOs). This logic was prepared to load data from files into memory before work.

## How to run

1. Install **Java** and **Maven**.
2. Install and start **MySQL**.
3. Create a database (default name in config: `magiclibrary`).
4. Check database settings in `src/main/resources/application.properties`.
5. Build the project:

   ```bash
   mvn clean package
   ```

6. Run the main class:

   ```bash
   mvn exec:java -Dexec.mainClass="invoker.Main"
   ```

You can also run `invoker.Main` directly from your IDE.

## Tests

Run tests with:

```bash
mvn test
```
