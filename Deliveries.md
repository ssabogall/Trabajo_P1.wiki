# DELIVERIES 1: Project definition and software requirements specification
# 1. Introduction
## 1.1  Purpose
Baneton is a web-based application designed for bakeries to efficiently manage inventory, track sales, and monitor product stock levels in real-time. The purpose of this system is to provide bakery owners and employees with a centralized platform to record daily production, sales transactions, and raw material usage, ensuring accurate tracking and reducing waste. Furthermore, it offers a platform for online sales and customer communication.

## 1.2 Scope
We will develop a web application called Baneton, which will serve as an integrated platform for managing the bakery's operations. The application is designed to help bakery owners and staff manage daily processes such as sales tracking, inventory management and delivery coordination. The platform will reduce reliance on manual tools such as paper records or messaging apps like WhatsApp.

Bakery staff will be able to track product sales, monitor inventory in real time and manage home delivery orders from a single system. In addition, administrators will have access to system settings to configure product catalogs.


## 1.3 Product Overview
### 1.3.1 Product perspective
Baneton is an independent, web-based platform designed to centralize and simplify bakery operations such as inventory control, sales tracking, and delivery coordination. While it is not part of a larger system, it is being developed with future integration capabilities in mind such as support for payment gateways, delivery services, and messaging platforms (e.g., WhatsApp Business or Telegram) to enhance customer communication and automation.

The system is built using Django for the backend and business logic, Bootstrap for a responsive and accessible frontend UI, and PostgreSQL as the database engine to manage dynamic data like inventory, products, sales records, and orders. GitHub is used for version control, allowing collaborative development and tracking of all source code changes.

The most important interaction is between Django and PostgreSQL: Django processes business logic and interfaces with the database to manage system state and respond to user actions. Bootstrap structures and styles the frontend, ensuring usability and consistency across devices.

Baneton is intended to be accessible through any modern browser and will be fully responsive to mobile devices, enabling bakery staff to manage operations from phones, tablets, or desktops.

### 1.3.2  Product functions
- Register new products and raw material as they arrive.
- Record sales transactions.
- Track ingredient usage in production.
- Generate sales reports.
- Save the sales history reports.
- Send low-stock notifications.

### 1.3.3 User characteristics


### 1.3.4 Limitations


## 1.4 Definitions
| Term/Acronym | Definition |
|--------------|------------|
| **SRS** | Software Requirements Specification – a document that describes what the software will do and how it will be expected to perform. |
| **UI** | User Interface – the visual elements through which a user interacts with the software. |
| **UX** | User Experience – the overall experience and satisfaction of a user when interacting with the system. |
| **CRUD** | Create, Read, Update, Delete – basic operations for managing data in databases. |
| **DB** | Database – structured data storage used by the system. |
| **SP1** | Sprint 1 – indicates that a feature or requirement is planned for the first sprint of development. |
| **Admin** | Administrator – a user with advanced permissions to manage the system. |
| **Baneton** | The name of the bakery management system being developed in this project. |
| **MoSCoW** | A prioritization technique: Must have, Should have, Could have, Won’t have (for now). |
| **FR** | Functional Requirement – a specific function the system must perform.

# 2. References

# 3. Specific requirements
## 3.1 External interfaces


## 3.2 Functions
##  Sales and Reporting

| Code   | Functional Requirement |
|--------|------------------------|
| FN-01 | The Baneton web app shall generate and display a sales report highlighting the best-selling products. |
| FN-13 | The Baneton web app shall provide administrators with the ability to view summarized daily information. |
| FN-14 | The Baneton web app shall provide administrators with the ability to view any previous day sales information. |

##  Product Display and Catalog

| Code   | Functional Requirement |
|--------|------------------------|
| FN-02 | The Baneton web app shall provide users with the ability to view all available products that are in stock. |
| FN-03 | The Baneton web app shall provide users with the ability to view current and updated prices of all available products. |
| FN-12 | The Baneton web app shall show the corresponding image for each product while displaying product information. |

##   Inventory and Stock Control

| Code   | Functional Requirement |
|--------|------------------------|
| FN-04 | The Baneton web app shall track all inventory changes between raw materials and finished products. |
| FN-05 | The Baneton web app shall notify the administrator with a visual and/or sound alert when any product or raw material reaches its minimum threshold. |

##  Orders and Customer Interaction

| Code   | Functional Requirement |
|--------|------------------------|
| FN-06 | The Baneton web app shall provide users with the ability to complete and submit an online order form for processing and delivery. |
| FN-11 | The Baneton web app shall provide users with the ability to search for desired products during product browsing. |

##  Admin Features

| Code   | Functional Requirement |
|--------|------------------------|
| FN-10 | The Baneton web app shall provide administrators with the ability to access a dedicated administrative interface while logged in. |

##  Database and Backend Preparation

| Code   | Functional Requirement |
|--------|------------------------|
| FN-07 | The development team shall organize the database before deploying the system. |
| FN-08 | The development team shall create a relational database structure before deploying the system. |
| FN-09 | The Baneton web app shall connect to a configured database to access and store all application data before handling user operations. |



## 3.3 Usability requirements
- **US-01: Consistent Design**  
  The Baneton web app shall maintain a consistent visual structure, using the same color palette, typography, and layout throughout all pages to ensure users feel familiar while navigating the system.

- **US-02: Performance Response Time**  
  Under normal operating conditions, the system should complete key operations such as registering a sale or updating stock in less than 2 seconds for users with a stable internet connection.

- **US-03: Accessibility and Mobile Usability**  
  The interface shall be responsive and accessible from mobile devices, ensuring that bakery staff can interact with the platform effectively even when using smartphones or tablets.

- **US-04: Intuitive Navigation**  
  Navigation within the platform should be intuitive and easy to understand, with a logical structure that allows the user to find the main functionalities without the need for prior training.

- **US-05: Cross-Browser Compatibility**  
  The platform must be compatible with the most common browsers (Google Chrome, Firefox, Microsoft Edge, Safari), ensuring a consistent experience regardless of the user's environment.


# DELIVERIES 2: Solutions desing and function preview
# DELIVERIES 3: MPV
# DELIVERIES 3: MPV + Documentation