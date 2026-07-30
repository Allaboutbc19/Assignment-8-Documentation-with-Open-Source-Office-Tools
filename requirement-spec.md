# Online Cake Shop Requirement Specification

## 1. Purpose
This living document defines the requirements for the Online Cake Shop platform. It is written in Markdown so it can be stored in a repository wiki, searched, reviewed, and versioned.

## 2. Scope
The platform supports product browsing, cake customization, cart management, checkout, payment, order tracking, administration, inventory management, and reporting.

## 3. Functional Requirement Specification

### 3.1 Product Selection
- **FR-001:** The system shall provide product categories for cakes, cupcakes, pastries, and seasonal items.
- **FR-002:** The system shall display product name, image, description, price, and availability for each active product.
- **FR-003:** The system shall allow customers to search and filter active products by category, flavor, price range, and availability.

### 3.2 Cake Customization
- **FR-004:** The system shall allow customers to customize eligible cakes by size, flavor, frosting, and optional message.
- **FR-005:** The system shall update the displayed price when customization options change the total cost.
- **FR-006:** The system shall prevent unsupported customization combinations from being added to the cart.

### 3.3 Cart and Checkout
- **FR-007:** The system shall allow customers to add products to a shopping cart.
- **FR-008:** The system shall allow customers to update quantities or remove items before checkout.
- **FR-009:** The system shall display subtotal, taxes, fees, discounts, and final total before payment.
- **FR-010:** The system shall allow customers to select available pickup or delivery options.

### 3.4 Payment
- **FR-011:** The system shall submit payment information to an approved payment provider for authorization.
- **FR-012:** The system shall display a confirmation only after successful payment authorization.
- **FR-013:** The system shall display a retry message when payment is declined or unavailable.

### 3.5 Order Management
- **FR-014:** The system shall create an order record after successful checkout.
- **FR-015:** The system shall allow authorized staff to update order status.
- **FR-016:** The system shall allow customers to view current order status for submitted orders.

### 3.6 Administration and Reporting
- **FR-017:** The system shall allow authorized administrators to create, update, and deactivate products.
- **FR-018:** The system shall allow authorized administrators to update inventory availability.
- **FR-019:** The system shall provide sales and order summary reports for authorized management users.

## 4. Non-Functional Requirements
- **NFR-001:** The system shall display catalogue search results within 3 seconds for 95% of searches under normal operating load.
- **NFR-002:** A first-time customer shall be able to browse, add one item to cart, and reach checkout in no more than 5 steps.
- **NFR-003:** The system shall restrict administrative functions to authenticated users with administrator roles.
- **NFR-004:** The system shall meet the availability target approved for published ordering hours.

## 5. Traceability
Every requirement should link to a business objective, user story, test case, and UAT result.
