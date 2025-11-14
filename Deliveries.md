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
**Purpose:**
Allow users (cashiers, bakers, administrators) to interact with the Baneton system to register sales, check inventory, manage orders, and access reports.  
**Inputs:**
- Registration or modification of products (name, price, quantity, image).  
- Registration of sales and customer orders.  
- Update of raw material and finished product inventory.  
- Product search.  
**Outputs:**
- Product catalog with price and image.  
- Daily or historical sales reports.  
- Low stock alerts (visual and audible).  
- Order confirmations.  
**Valid Range / Tolerances:**
- Mandatory data in forms (validation of empty fields, data types).  
- Positive numeric values for quantities and prices.  
**Screen Formats / Organization:**
- Responsive design using Bootstrap/TailwindCSS.  
- Separate screens for catalog, sales, inventory, and administration.  
- Fixed navigation menu with clear icons and labels.  
**Window Formats:**
- Modular view for each function (e.g., sales, inventory, reports).  
- Pop-up forms (modals) to add or edit records.  

### 3.1.2 Database Interface
**Purpose:**
- Connect Django's business layer with the PostgreSQL database to store and retrieve information about products, sales, inventory, and orders.  
**Inputs:**
- SQL queries generated by Django ORM.  
- Insertion and updating of data related to products, sales, inventory, and users.  
**Outputs:**
- Product lists, sales reports, inventory history.  
- Data filtered by date, product, or user.  
**Data Formats:**
- Relational structure in PostgreSQL.  
- Fields with defined data types (text, integer, decimal, date).  
**Timing:**
- Expected response time < 2 seconds for common operations.  

### 3.1.3 Communication Interface
**Purpose:**
Facilitate information exchange between frontend and backend, ensuring data transmission security.  
**Protocol:**
- HTTP/HTTPS (preferably HTTPS).  
- Internal REST API for communication between the web interface and server.  
**Data Formats:**
- JSON for sending and receiving data between client and server.  
**Relationships:**
Links the User Interface with the Database through the Django backend.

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

https://drive.google.com/file/d/1zHOaBqmL5ISe7uCJNFuKOF7MEraqFS3B/view?usp=sharing


# 5. Project management

https://github.com/ssabogall/Trabajo_P1

<img width="245" height="624" alt="imagen" src="https://github.com/user-attachments/assets/2810849b-f54b-4d35-940a-a929a900c3cb" />
<img width="243" height="632" alt="imagen" src="https://github.com/user-attachments/assets/36c53353-2ea8-488d-8ad1-01586fd53dbf" />




# DELIVERIES 2: Solutions desing and function preview
# 1. Architecture & Data
## 1.1. Deployment Diagram
![WhatsApp Image 2025-09-08 at 9 01 40 AM](https://github.com/user-attachments/assets/dabd2e95-1193-428f-9e1f-b1700832adfe)


## 1.2. Component Diagram
<img width="1041" height="562" alt="image" src="https://github.com/user-attachments/assets/814910d1-6904-41cd-b901-4a8d5d6e84b7" />

## 1.3. Data Model
<img width="1356" height="598" alt="image" src="https://github.com/user-attachments/assets/3cbebc5e-6be3-49d2-94d5-a3a684f4bf6e" />



# 2. Mockups

<img width="1161" height="526" alt="image" src="https://github.com/user-attachments/assets/7b10f4e9-7eec-42c1-9f2e-22ae848b73a1" />
<img width="787" height="521" alt="image" src="https://github.com/user-attachments/assets/2a4227f3-5fd4-4726-a613-478f3bee282b" />
<img width="524" height="518" alt="image" src="https://github.com/user-attachments/assets/90ac6d8f-bb6b-4dc4-808c-5b739cc05d09" />

Link to mockups on Canva:
https://www.canva.com/design/DAGyQDTADsc/zID20PhGBYaRIg7t6ybHAw/edit?utm_content=DAGyQDTADsc&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

# 3. Repository
- https://github.com/ssabogall/Trabajo_P1.git

# 4. Video

## Video youtube: 
- https://youtu.be/gknX2cEiSpI


# 5. Project management
<img width="366" height="325" alt="imagen" src="https://github.com/user-attachments/assets/7f263ee5-f559-4aee-bc69-9808f2f16b3e" />


# DELIVERIES 3: MPV
# 1. Architecture & Data
## 1.1 Deployment Diagram
<img width="1208" height="572" alt="Captura de pantalla 2025-10-16 070629" src="https://github.com/user-attachments/assets/e47586a5-4fda-4679-b7a7-eb1e423a1045" />

## 1.2 Component Diagram
The **Component Diagram** provides a high-level view of the main software modules of the **Banetón Management System**, as well as their dependencies and interactions.  

This diagram was refined based on the **requirements of the current sprint**, focusing on the integration of the **client landing page**, **administration dashboard**, and **inventory management system**.
**Tools Used:**  
- Diagram created in **draw.io**  
- Follows **UML Component Diagram notation**
- Link: https://drive.google.com/file/d/1eEcrJogb1ndeq1lSHYcS9ELrqC9GByWf/view?usp=sharing
<img width="750" height="484" alt="image" src="https://github.com/user-attachments/assets/a60dbc18-1a93-4ae7-b959-d8b4b4321b95" />

## 1.2 ER Diagram
The Entity–Relationship (ER) Diagram provides a high-level conceptual model of the core data structures within the Banetón Management System. It illustrates the main entities, their attributes, and the relationships between them, serving as the foundation for database design and system integration.

Tools Used:Diagram created in draw.io

Link: https://drive.google.com/file/d/1wiNlBS34ekIx4EThMw_unsIFGpRkP0UL/view?usp=sharing
<img width="1211" height="982" alt="ER_Baneton drawio (1)" src="https://github.com/user-attachments/assets/061dc221-39bf-487c-88a7-3073085f533a" />



# 2. Corporate Image
## 2.1 Logo 
<img width="430" height="309" alt="image" src="https://github.com/user-attachments/assets/cbc68ca5-0886-4e09-a13a-0c40e52693b8" />

The **Banetón** logo represents the artisanal and natural essence of the bakery.  
Its soft, organic shapes and warm tones convey tradition, quality, and authenticity.

## 2.2 Slogan
> **“Sánduches y panes de masa madre hechos con amor.”**

This slogan reflects the brand’s core values:
- **Tradition:** the use of natural sourdough.  
- **Closeness:** handmade with care and passion.  
- **Authenticity:** a unique, natural, and honest flavor experience.

## 2.3 Color Palette  
<img width="669" height="310" alt="image" src="https://github.com/user-attachments/assets/140a828f-0977-4162-ba2f-f66b096b59d8" />

- Backgrounds and sections: **#FAF3E0 (cream)**  
- Buttons and highlights: **#8E9775 (green)**  
- Text and details: **#6B4F3B (brown)**

## 2.4 Typography  
<img width="626" height="295" alt="image" src="https://github.com/user-attachments/assets/60fe8bcf-836c-442b-b072-91db3e844317" />

- **Poppins:** Modern, legible, and stylish
- **Nunito:** Warm, friendly, and readable
 
> The combination of these fonts reflects **Banetón’s** essence — a modern digital bakery with a handcrafted heart.  
> They bring harmony between tradition and innovation.

## 2.5 Brand Integration in the Product Interface  

<img width="798" height="400" alt="image" src="https://github.com/user-attachments/assets/b249310f-1cd4-4e53-af0c-599c24500270" />
<img width="801" height="398" alt="image" src="https://github.com/user-attachments/assets/61beaa95-716b-42bb-a538-9a83a3060680" />
<img width="797" height="326" alt="image" src="https://github.com/user-attachments/assets/486d5231-6ec6-4dc1-9c9b-9ad2bedc5fe9" />

Across all screens of the **Banetón System**, visual elements maintain a **coherent, warm, and professional identity**, ensuring a unified user experience that strengthens the brand’s recognition, showing the logo, color palette, and fonts.
If you would like to learn more about the Baneton brand manual and see more images, please visit https://www.canva.com/design/DAG1xWUU9lI/ahT79LhZSdy6n6vAJuKGXg/edit?utm_content=DAG1xWUU9lI&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

# 3. Repository
# 4. Video
https://youtu.be/fwSwzclr8Fs
# Deliverable 4: PMV + Documentation
# 1. Project requirements
<img width="1285" height="300" alt="imagen" src="https://github.com/user-attachments/assets/c3af01a0-9c4d-46ce-afc4-a96b7a1dbc18" />
<img width="1287" alt="imagen" src="https://github.com/user-attachments/assets/d079d97a-0279-405b-af6b-8574e8624d52" />

Link: https://eafit-my.sharepoint.com/:x:/g/personal/masuarezs1_eafit_edu_co/ESnO0oamQjFPsDSfwh-nZSQBNwGWQQIGdmWxb6JgsFpIwA?e=ILsFuJ

# 2. System design
## 2.1. Deployment View
![WhatsApp Image 2025-11-12 at 10 55 16 PM](https://github.com/user-attachments/assets/6c94b247-273e-4982-85ee-b4bc594fd552)

## 2.2. Implementation View
The **Component Diagram** provides a high-level view of the main software modules of the **Banetón Management System**, as well as their dependencies and interactions.  

This diagram was refined based on the **requirements of the current sprint**, focusing on the integration of the **client landing page**, **administration dashboard**, and **inventory management system**.
**Tools Used:**  
- Diagram created in **draw.io**  
- Follows **UML Component Diagram notation**
- Link: https://drive.google.com/file/d/18jopX9uXnRjADddqDKPJzPLE75zAbBUi/view?usp=drive_link
<img width="1227" height="674" alt="Captura de pantalla 2025-11-13 135953" src="https://github.com/user-attachments/assets/76dd5a7c-1859-40da-8c38-1e12776594ce" />

## 2.3. Data Model
The Entity–Relationship (ER) Diagram provides a high-level conceptual model of the core data structures within the Banetón Management System. It illustrates the main entities, their attributes, and the relationships between them, serving as the foundation for database design and system integration.

Tools Used:Diagram created in draw.io

Link: https://drive.google.com/file/d/1wiNlBS34ekIx4EThMw_unsIFGpRkP0UL/view?usp=sharing
<img width="1211" height="982" alt="ER_Baneton drawio (1)" src="https://github.com/user-attachments/assets/061dc221-39bf-487c-88a7-3073085f533a" />


# 3. Repository
https://github.com/ssabogall/Trabajo_P1
# 4. Video
https://drive.google.com/file/d/1m5d4krQM1kGIWCrCQGiKAbt115xIhj1v/view?usp=sharing

# 5. Project Management