## System Architecture Diagram
### Key components and their interactions:

Presentation Layer: Handles user interactions through a web interface.
Business Logic Layer: Implements the core business rules and logic, such as product management, order processing, and inventory control.
Data Access Layer: Manages data persistence and retrieval using a relational database.
Database: Stores the system's data, including product information, orders, customers, suppliers, and more.
### Layer Diagrams
### Presentation Layer:

layer diagram showing the components within the presentation layer, such as controllers, views, and templates

### Business Logic Layer:

layer diagram showing the components within the business logic layer, such as services, managers, and domain objects

### Data Access Layer:

layer diagram showing the components within the data access layer, such as repositories and data access objects

### Component Diagrams
Example: Product Management Component
Opens in a new window
[medium.com](https://medium.com/@robertdennyson/creating-c4-and-uml-diagrams-using-plantuml-with-vscode-extension-90032a21ec43)
component diagram showing the relationships between the Product model, ProductRepository, and ProductService

## Key components and their interactions:

**Product:** Represents a product entity in the domain model.
**ProductRepository:** Provides methods for accessing and manipulating product data in the database.
**ProductService:** Implements the business logic for managing products, such as creating, updating, and deleting products.