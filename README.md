# Online Menu Web Application

IT4045C Final Project – Online Menu CRUD Application

A Spring Boot web application that lets a restaurant view and manage its menu online. Staff can add, update, and delete menu items, and customers can browse the current menu. Menu data is stored in a MySQL database and shown through Thymeleaf pages styled with Bootstrap.

## Purpose of the Application

Many small restaurants still rely on printed or hand-edited menus. When a price changes, a dish is added, or an item is discontinued, the menu becomes outdated and has to be reprinted or rewritten by hand. This costs time and money and can confuse customers.

This application gives restaurant staff one simple place to keep the menu accurate, and gives customers an up-to-date menu they can view online.

## Target Users

| User | Needs |
|---|---|
| Restaurant Owner / Manager | Add new dishes, update prices and descriptions, remove discontinued items, and confirm deletions to avoid mistakes. |
| Customer | View a clear, current, and organized menu with item descriptions and prices. |

## Planned Features

The application supports the full CRUD (Create, Read, Update, Delete) workflow for menu items.

- **View menu (Read):** Display all menu items in a table sorted by category and item name.
- **Add menu item (Create):** Enter the item name, category, description, and price, then save the new record.
- **Update menu item (Update):** Open a pre-populated form, edit the item, and save the changes.
- **Delete menu item (Delete):** Remove an item after a browser confirmation prompt.
- **Secure staff login:** Require authentication before menu management pages can be accessed.

### Endpoints

| CRUD | Endpoint | HTTP Method | Purpose |
|---|---|---|---|
| Read | `/Menu/list` | GET | Retrieve and display all menu items. |
| Create | `/Menu/viewAddForm` | GET | Open a blank menu item form. |
| Create / Update | `/Menu/save` | POST | Save a new or edited menu item. |
| Update | `/Menu/viewUpdateForm?itemId=...` | GET | Load an existing item into the form. |
| Delete | `/Menu/delete?itemId=...` | GET | Delete the selected item after UI confirmation. |

## Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Development IDE | IntelliJ IDEA | Develop, run, and maintain the project. |
| Backend | Java + Spring Boot | Web application, MVC controller, service layer, and configuration. |
| Persistence | Spring Data JPA | Maps the `MenuItem` entity to the `menu_item` table and performs database operations. |
| Frontend | Thymeleaf + Bootstrap 4 | Renders dynamic HTML pages and provides responsive styling. |
| Database | MySQL | Stores persistent menu data in the local `menu` database. |
| Local Server / DB Environment | WAMPServer | Local environment used with MySQL. |
| Database Administration | phpMyAdmin | Create, inspect, and manage the database and records. |
| Version Control | Git + GitHub | Source code storage and team collaboration. |

## Application Design

### Architecture

Requests flow through separate layers so the user interface stays independent of the database:

```
Web Browser (Thymeleaf + Bootstrap)
        |
MenuController  (Spring MVC request handling)
        |
MenuService / MenuServiceImpl  (business-service layer)
        |
MenuRepository  (Spring Data JPA)
        |
MySQL database "menu", table "menu_item"
```

### Security

The application uses Spring Security with a custom login page. Users must log in before they can access the menu list, add form, update form, or delete action.

- Login page: `/login`
- Protected pages: `/Menu/**`
- Logout: available from the menu pages

Demo credentials for this project:

- Username: `admin`
- Password: `Pa$$w0rd`

### Database

The application connects to a local MySQL database named `menu` at `localhost:3306`. Hibernate automatic schema creation is disabled, so the table must exist before the application starts.

| Column | Type | Role |
|---|---|---|
| id | INT, auto-increment | Primary key, identity generated |
| name | VARCHAR(255), NOT NULL | Menu item name |
| category | VARCHAR(100), NOT NULL | Menu category (Appetizers, Entrées, Desserts, Drinks) |
| description | VARCHAR(500), NOT NULL | Brief description of the item |
| price | DECIMAL(8,2), NOT NULL, >= 0 | Item price |

The schema is checked into the repo — it is not something each teammate has
to recreate by hand:

- `db/schema.sql` — creates the `menu` database and the `menu_item` table.
- `db/seed-data.sql` — inserts 16 sample items (4 per category) for testing.
- `docs/database-setup.md` — step-by-step phpMyAdmin / WAMPServer setup,
  verification queries, and troubleshooting (including "Unknown database
  'menu'" and "Table 'menu.menu_item' doesn't exist").

The column definitions above match `MenuItem.java` exactly. Category
spelling is `Entrées` (with the accent) everywhere — in the form, the seed
data, and the table — so items group under one category instead of two.

### How to Run
Prerequisites: Java 17, MySQL running locally (see
`docs/database-setup.md` — import `db/schema.sql`, then `db/seed-data.sql`).

```bash
./mvnw spring-boot:run
```
or
```bash
Open the project folder in intellij ultimate, click run
```
Then open <http://localhost:8080/Menu/list>. (On Windows, use
`mvnw.cmd spring-boot:run`.)

If you are not logged in, the application redirects you to
<http://localhost:8080/login>. Sign in with the demo credentials,
then you will be sent to the secure menu list page.

demo credentials: 
username:admin 
password:Pa$$w0rd

### Testing

Automated tests run against an in-memory H2 database, so no MySQL server
is needed:

```bash
./mvnw test
```

That runs the context test plus repository tests (save / find / sorted list /
update / delete), service tests, and controller tests for all five endpoints.
Manual CRUD checks against the live MySQL database are listed in
`docs/test-plan.md` (TC-01 to TC-08), including the create → update →
delete → restart-and-verify-persistence sequence.

### Wireframes

**Menu List (Read)**

```
localhost:8080/Menu/list

Online Menu Manager
[ Add New Menu Item ]

Item Name         Category    Description                   Price   Actions
Chicken Alfredo   Entrees     Creamy pasta, grilled chicken $14.99  [Update] [Delete]
Caesar Salad      Appetizers  Romaine, parmesan, croutons   $8.50   [Update] [Delete]
Margherita Pizza  Entrees     Tomato, mozzarella, basil     $12.00  [Update] [Delete]
Chocolate Cake    Desserts    Layered cake with ganache     $6.75   [Update] [Delete]
```

**Add / Update Menu Item (Create / Update)**

```
localhost:8080/Menu/viewAddForm

Online Menu Manager
[ Menu List ]

Add Menu Item
Item name:    ______________
Category:     ______________
Description:  ______________
Price:        ______________
[ Save ]
```

The Update page uses the same form, pre-filled with the selected item's values.

**Login Page (Security)**

```
localhost:8080/login

Online Menu Manager
Username: [________]
Password: [________]
[ Log In ]
```

**Delete Confirmation**

```
localhost:8080 says
To confirm deletion, please click OK; otherwise, click Cancel
[ OK ]  [ Cancel ]
```

> Screenshots of the finished pages can be added here as the project is built.

## Getting Started

Follow these steps to run the application on your own computer.

### Prerequisites

- JDK 17 or newer
- IntelliJ IDEA
- [WAMPServer](https://www.wampserver.com/en/) (provides MySQL and phpMyAdmin)
- Git

### 1. Clone the repository

```
git clone https://github.com/XuhuiZou/Online-Menu-Web-Application.git
```

Then open the project folder in IntelliJ IDEA and let Maven download the dependencies.

### 2. Start WAMPServer

Start WAMPServer and wait until its tray icon turns green, which means MySQL is running.

### 3. Create the database and table

You can use **either setup path** below — both work. Pick the one you prefer.

**Option A: one-file import**

1. Open phpMyAdmin at `http://localhost/phpmyadmin`.
2. Select the **Import** tab, choose the file `database/menu.sql` from this repository, and click **Go**. (You can also paste the file's contents into the **SQL** tab and run it.)
3. Confirm that the `menu` database now contains a `menu_item` table with sample rows.

**Option B: split schema + seed files**

1. Open phpMyAdmin at `http://localhost/phpmyadmin`.
2. Import `db/schema.sql` first.
3. Then import `db/seed-data.sql`.
4. Confirm that the `menu` database now contains the `menu_item` table with sample rows.

The repository keeps both options so users can choose whichever setup style is easier for them.

The script creates the `menu` database (UTF-8, so the category "Entrées" saves correctly), the `menu_item` table, and sample menu items. Running it again resets the table to the sample data. Hibernate automatic schema creation is disabled, so this step is required before the application starts.

### 4. Check the database connection

Open `src/main/resources/application.properties` and make sure it matches your local MySQL setup:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/menu?useUnicode=true&characterEncoding=UTF-8
spring.datasource.username=root
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=none
```

WAMPServer's default MySQL user is usually `root` with an empty password. If your setup uses a different username or password, change it here, but do not commit your personal password to the repository.

### 5. Run the application

Run the main class (the one annotated with `@SpringBootApplication`) from IntelliJ, then open:

```
http://localhost:8080/Menu/list
```

You should see the menu list with the sample items. Use **Add New Menu Item**, **Update**, and **Delete** to test the CRUD features.

If the security setup is working correctly:

- visiting `/Menu/list` while logged out redirects to `/login`
- logging in with `admin` / `Pa$$w0rd` opens the menu manager
- clicking **Log Out** returns you to the login page

### Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| Application fails to start with a connection error | WAMPServer is not running, MySQL is not on port 3306, or the username/password in `application.properties` is wrong. |
| `Unknown database 'menu'` | The `database/menu.sql` script has not been imported yet. |
| Port 8080 already in use | Stop the other program using port 8080, or set `server.port=8081` in `application.properties`. |

## Team Members and Responsibilities

Course: IT4045C – Final Project

| Team Member | Role | Responsibilities |
|---|---|---|
| Xuhui Zou | GitHub Repository Owner / Backend Developer | Owns the public GitHub repository, manages access for teammates, and prioritizes features. Builds the `MenuItem` entity, repository, service, and controller classes. |
| Bunlong Pheak | UI / Frontend Developer | Coordinates the team and builds the Thymeleaf templates and Bootstrap interface. |
| Fakhruddin Shaik | Database Developer / Tester / Documentation | Creates and manages the MySQL `menu` database and `menu_item` table in phpMyAdmin, tests all CRUD operations, and maintains the design document. |

## Repository

Public GitHub repository: <https://github.com/XuhuiZou/Online-Menu-Web-Application>
