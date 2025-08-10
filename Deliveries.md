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

The most important interaction is between Django and sqlite3: Django processes business logic and interfaces with the database to manage system state and respond to user actions. Bootstrap structures and styles the frontend, ensuring usability and consistency across devices.

Baneton is intended to be accessible through any modern browser and will be fully responsive to mobile devices, enabling bakery staff to manage operations from phones, tablets, or desktops.

### 1.3.2  Product functions
- Register new products and raw material as they arrive.
- Record sales transactions.
- Track ingredient usage in production.
- Generate sales reports.
- Save the sales history reports.
- Send low-stock notifications.

### 1.3.3 User characteristics

Baneton is built for the real people working in small and medium-sized bakeries — the ones handling daily sales, checking inventory, managing deliveries, or keeping everything running smoothly. These users come from different backgrounds, and not all of them are comfortable with digital tools. That’s why it’s important to make the system feel easy, familiar, and useful to everyone who uses it.

#### Who Will Use Baneton?

- **Bakery Owners**  
They're usually in charge of everything — from sales to inventory to staff. Some are used to using technology, while others might still rely on paper or WhatsApp. That’s why Baneton needs to be simple and intuitive, helping them get the job done without adding complexity.

- **Bakery Staff (Cashiers, Bakers, Delivery Workers)**  
These are the people using Baneton throughout the day — to enter sales, check product stock, or process orders. Most are familiar with smartphones or basic apps, but they shouldn’t need technical training to use the system. Clear buttons, straightforward menus, and fast responses make their work easier.

- **Administrators (Managers or Assistants)**  
Some bakeries may have someone more tech-savvy handling reports, updating products, or managing access. These users might explore more advanced features, so we give them the tools they need without overwhelming the interface.

#### Things We’re Considering for Better Usability

- **Education and Background**  
Our users come from all kinds of educational backgrounds. Some finished high school, others may have business degrees. Either way, the system should avoid jargon and speak their language — clean, simple, and clear.

- **Comfort with Technology**  
We assume most users are not IT experts. So we’re designing Baneton to be easy to learn just by using it. Clear navigation, helpful messages, and minimal steps go a long way.

- **Mobile-First Design**  
Phones and tablets are often the go-to devices in a busy bakery. Baneton needs to work well on small screens, with responsive layouts and easy tap targets.

- **Accessibility for All**  
While full accessibility isn’t the main focus yet, we’re taking steps in the right direction — like using high contrast colors, large fonts, and clean layouts — so the system feels friendly and usable to everyone.


### 1.3.4 Limitations

This section outlines the technical, operational, and knowledge-based limitations that may affect the development and functionality of the **Baneton** system during its construction and implementation.

- a) Regulatory Policies  
There are currently no legal restrictions that prevent the development or use of the system within the intended environment. However, the system will remain simple and will not involve the handling of sensitive data or regulated features.

- b) Hardware Limitations  
The system will be developed as a web application accessible through modern browsers. No native versions for specific devices or operating systems will be created, and no local installation will be required.

- c) Interfaces to Other Applications  
The system will not integrate with external platforms or third-party applications. All functionality will be internal and managed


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


1. **ISO/IEC/IEEE 29148:2011 – Systems and Software Engineering — Requirements Engineering**  
   This international standard helped us structure and write this Software Requirements Specification (SRS). It ensured that our requirements were clear, complete, and traceable throughout the document.

2. **Product Vision Board – Baneton**  
   This internal document was essential in defining the main goals of the project. It helped us understand who the users are, what problems they face, and which features would provide the most value. It also guided the functional scope of the system from the beginning.

3. **Functional Requirements Document (Book.pdf)**  
   This file contains the core functional requirements of the system. They were written using a semi-structured format and the MoSCoW prioritization method, helping us decide what features are essential and which ones can wait.

4. **Research Article – “Towards a New Template for the Specification of Requirements in Semi-Structured Natural Language”**  
    [https://www.researchgate.net/publication/339396006](https://www.researchgate.net/publication/339396006)  
   This paper inspired us to write our requirements more clearly and in a way that can be verified. It provided useful examples and structure, especially for functional sections.

5. **GitHub – Baneton Project Wiki**  
   We used GitHub as our main platform for writing and sharing documentation. It also allowed us to keep track of changes and collaborate as a team in an organized way.  
    `https://github.com/your-repo/Baneton/wiki`

6. **Tools and Technologies Used**

   - **Django** – Backend framework that handles server-side logic.  
      [https://docs.djangoproject.com/en/5.0/](https://docs.djangoproject.com/en/5.0/)

   - **Django REST Framework** – Tool for building RESTful APIs.  
     [https://www.django-rest-framework.org](https://www.django-rest-framework.org)

   - **PostgreSQL** – Relational database used to store application data.  
      [https://www.postgresql.org/docs/](https://www.postgresql.org/docs/)

   - **Bootstrap** – CSS framework for responsive UI design.  
      [https://getbootstrap.com/](https://getbootstrap.com/)

   - **Tailwind CSS** – Utility-first CSS framework for fast UI development.  
      [https://tailwindcss.com/docs/installation](https://tailwindcss.com/docs/installation)

   - **HTML/CSS/JavaScript** – Core frontend technologies for building the interface.  
      [HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)  
      [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)  
      [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

   - **React** – JavaScript library used to create dynamic, component-based user interfaces.  
      [https://react.dev/](https://react.dev/)

   - **GitHub** – Platform for version control and collaborative development.  
      [https://github.com](https://github.com)

7. **YouTube – “Speak English with Mr. Duncan”**  
    [https://www.youtube.com/user/duncaninchina](https://www.youtube.com/user/duncaninchina)  
   This YouTube channel was a helpful resource for improving our English listening and writing skills, which helped us create better documentation.




# 3. Specific requirements
## 3.1 External interfaces
### 3.1.1 User Interface
#### **Purpose:**
Permitir a los usuarios (cajeros, panaderos, administradores) interactuar con el sistema Baneton para registrar ventas, consultar inventario, gestionar pedidos y acceder a reportes.
Inputs:
- Registro o modificación de productos (nombre, precio, cantidad, imagen).
- Registro de ventas y pedidos de clientes.
- Actualización de inventario de materias primas y productos terminados.
- Búsqueda de productos.
#### **Outputs:**
Catálogo de productos con precio e imagen.
Reportes de ventas diarios o históricos.
Alertas de bajo stock (visuales y sonoras).
- Confirmaciones de pedidos.
#### **Valid Range / Tolerances:**
- Datos obligatorios en formularios (validación de campos vacíos, tipos de datos).
- Valores numéricos positivos para cantidades y precios.
- Screen Formats / Organization:
- Diseño responsivo con Bootstrap/TailwindCSS.
- Pantallas separadas para catálogo, ventas, inventario y administración.
- Menú de navegación fijo con iconos y etiquetas claras.
**### Window Formats:**
- Vista modular para cada función (ej. ventas, inventario, reportes).
- Formularios emergentes (modales) para agregar o editar registros.
### 3.1.2 Database Interface
#### **Purpose:**
- Conectar la capa de negocio de Django con la base de datos PostgreSQL para almacenar y recuperar información de productos, ventas, inventario y pedidos.
#### **Inputs:**
- Consultas SQL generadas por el ORM de Django.
- Inserción y actualización de datos de productos, ventas, inventario y usuarios.
#### **Outputs:**
- Listas de productos, reportes de ventas, historial de inventario.
- Datos filtrados por fecha, producto o usuario.
**### Data Formats:**
- Estructura relacional en PostgreSQL.
- Campos con tipos de datos definidos (texto, entero, decimal, fecha).
#### **Timing:**
- Respuesta esperada < 2 segundos en operaciones comunes.
### 3.1.3 Communication Interface
#### **Purpose:**
Facilitar el intercambio de información entre frontend y backend, y garantizar la seguridad en la transmisión de datos.
#### **Protocol:**
- HTTP/HTTPS (preferentemente HTTPS).
- API interna REST para comunicación entre la interfaz web y el servidor.
- Data Formats:
- JSON para envío y recepción de datos entre cliente y servidor.
#### **Relationships:**
Vincula la Interfaz de Usuario con la Base de Datos a través del backend Django.

## 3.2 Functions
###  Sales and Reporting

| Code   | Functional Requirement |
|--------|------------------------|
| FN-01 | The Baneton web app shall generate and display a sales report highlighting the best-selling products. |
| FN-13 | The Baneton web app shall provide administrators with the ability to view summarized daily information. |
| FN-14 | The Baneton web app shall provide administrators with the ability to view any previous day sales information. |

###  Product Display and Catalog

| Code   | Functional Requirement |
|--------|------------------------|
| FN-02 | The Baneton web app shall provide users with the ability to view all available products that are in stock. |
| FN-03 | The Baneton web app shall provide users with the ability to view current and updated prices of all available products. |
| FN-12 | The Baneton web app shall show the corresponding image for each product while displaying product information. |

###   Inventory and Stock Control

| Code   | Functional Requirement |
|--------|------------------------|
| FN-04 | The Baneton web app shall track all inventory changes between raw materials and finished products. |
| FN-05 | The Baneton web app shall notify the administrator with a visual and/or sound alert when any product or raw material reaches its minimum threshold. |

###  Orders and Customer Interaction

| Code   | Functional Requirement |
|--------|------------------------|
| FN-06 | The Baneton web app shall provide users with the ability to complete and submit an online order form for processing and delivery. |
| FN-11 | The Baneton web app shall provide users with the ability to search for desired products during product browsing. |

###  Admin Features

| Code   | Functional Requirement |
|--------|------------------------|
| FN-10 | The Baneton web app shall provide administrators with the ability to access a dedicated administrative interface while logged in. |

###  Database and Backend Preparation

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


## 3.4 Constraints

The following constraints define the technical and scope-related limits that must be respected during the development of the Baneton system. These are fixed conditions that ensure consistency in the project and align with the team’s current capabilities.

- **Web browser access only**  
  The system must be accessible exclusively through web browsers. Desktop or native mobile applications will not be developed at this stage.

- **Use of specific technologies**  
  The system must be developed using:
  - **Python** as the main programming language.
  - **Django** as the web framework for server-side logic.
  - **SQLITE3** as a possible relational database engine.  
  These tools were selected based on compatibility with the development environment and the team’s current level of experience.

- **Single-language implementation**  
  All user interface elements and documentation will be in **Spanish**, as the project is intended for local bakeries. Multilingual support will not be included at this stage.

- **Limited deployment**  
  The system will be deployed in a local or basic development environment. Production-grade hosting or deployment to cloud platforms is not planned for this phase.

- **No integration with external systems**  
  The system will operate independently and will not integrate with third-party applications, APIs, or legacy platforms.

- **Academic and time limitations**  
  Due to the academic context of the project and limited development time, only essential features will be implemented. Additional features are out of scope for this initial version.


# 4. Video

# 5. Project management


# DELIVERIES 2: Solutions desing and function preview
# DELIVERIES 3: MPV
# DELIVERIES 3: MPV + Documentation