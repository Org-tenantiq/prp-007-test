# Requirements Specification

_Generated 2026-12-10T10:43:14Z_

## 1. Feature Goal

### 1.1 Summary

The platform will provide a simple, city-limited e-commerce storefront that allows a retail business owner to create, edit and publish product listings with price and stock so customers can browse and purchase items online. Customers will be able to add products to a shopping cart, complete a checkout flow that collects delivery details and captures payment, and produce paid orders the retailer receives. Compared with today — when small independent retailers have no online sales channel and fulfilment is unmanaged — the end state is that paid online orders are recorded in an owner-facing admin console where the retailer can view incoming orders, record delivery instructions and mark orders accepted or fulfilled while arranging local delivery themselves.

## 2. Business Justification

### 2.1 Value and impact

- Provide an online sales channel so small independent retailers can receive paid online orders and arrange fulfilment locally, enabling retailers who currently sell only in-person to access online customers (BRD: Problem 1 and Journey 1 summary).
- Reduce the risk of failed deliveries for retailers who arrange local fulfilment themselves by recording order and delivery details in the admin console and supporting a retailer-arranged handoff workflow. _Evidence: BRD : Problem 2 (b0010, b0012, b0019)_
- **Fit with existing features**: This feature set implements the BRD's key capabilities — catalog creation and management so customers can browse items online, shopping cart and checkout to collect delivery and payment details, an owner admin console to view and manage orders, and local-delivery support where the retailer arranges handoff. _Evidence: BRD : Key Features (b0014, b0019, b0035, b0041)_
- **Problem solved**: Retail business owners who currently lack a structured online storefront and a handoff for local delivery cannot accept paid online orders and reliably fulfil them; this product provides an online storefront, order capture, and delivery-handoff recording so those owners can receive and fulfil paid orders.

### 2.2 Integrations

- **External payment providers**: Named in the actors section.

### 2.3 Problems solved

- **Retail business owner** _Evidence: BRD (b0010, b0018, b0028, b0030, b0039)_
  - Receive paid online orders and arrange fulfilment locally.
  - Key constraint: handles fulfilment themselves and requires a simple admin UI to view and manage orders.
- **Customer (buyer)** _Evidence: BRD Journey 1 trigger and steps (b0024, b0027)_
  - Browse catalog, add items to cart, complete checkout and payment to purchase items.
  - Key constraint: completes payment at checkout to trigger order processing.

### 2.4 KPIs

| KPI | Baseline | Target | Evidence |
| --- | --- | --- | --- |
| avg-monthly-orders |  | for average monthly online orders per retailer is not yet confirmed; the Retail business owner will confirm the target | _Evidence: BRD (b0032, b0033)_ |
| Assume the retailer arranges and executes local delivery themselves rather than platform-managed shipping; the platform records delivery instructions and contact details and supports a retailer-arranged handoff workflow (INPUT; Basis |  |  |  |
| Assume the day-to-day user of the admin console is the retail business owner rather than broader store staff (INPUT; Basis |  |  |  |

## 3. Feature Scope

### 3.1 User-visible behaviour

#### Scope summary

- This feature provides a simple e-commerce storefront and retailer admin experience so a retail business owner can list products, receive paid orders from customers in a single named city, and arrange local delivery themselves. The platform exposes a customer-facing catalog and shopping cart, a checkout flow that collects delivery details and captures payment, and an owner-facing admin console where the retail business owner can view incoming orders and update order status so they can manage fulfilment locally.
- The feature is scoped for a single-city launch: storefront visibility and order acceptance are limited to one named city or local region for launch.

### 3.2 Core workflows

#### Catalog creation and management

1. Retail owner creates or edits and publishes a product listing

#### Shopping cart

1. Shopping cart

#### Checkout flow and payments

1. Customer checkout and payment
2. Owner configures payment providers

#### Owner admin console

1. Owner manage incoming orders
2. Owner manage product catalog
3. Owner reporting and refunds

#### Local-delivery support

1. Retail owner manages retailer-arranged local delivery handoff

#### City-limited launch

1. Select and save launch city
2. Browse storefront limited to launch city
3. Place order constrained by launch city

### 3.3 Success criteria

- Platform records paid online orders and enables the retail business owner to mark those orders as accepted and fulfilled (observable in the admin console and order records) (Basis: BRD Key Features and Journey, blocks b0014, b0016, b0018, b0028–b0030).
- Storefront and product listings are present and browseable by customers within the named launch city so customers can add items to a shopping cart and complete checkout and payment (Basis: BRD Key Features and Journey, blocks b0014, b0015, b0016, b0026–b0027).
- The platform records delivery instructions and contact details with each order so the retail business owner can arrange retailer-managed local delivery (Basis: BRD Key Features, block b0019; Journey, blocks b0028, b0030).
- Average monthly online orders per retailer is tracked by the platform using platform order counts per retailer (Basis: BRD Success Criteria, blocks b0032–b0033).

### 3.4 Out of scope

- Managed shipping and carrier integrations; fulfilment and local delivery are arranged by the retailer rather than handled by the platform at launch (Basis: BRD Scope, block b0042).
- Multi-city or national launch; the product will not support broader geographic scale at launch (Basis: BRD Scope, block b0044).
- Advanced marketplace features such as multi-vendor storefronts and vendor commissions (Basis: BRD Scope, block b0045).
- A full-featured admin for large teams and broad staff management features; day-to-day users are the retail business owners themselves at launch (Basis: BRD Scope, block b0046).

### 3.5 UX notes

- Admin UI: The owner-facing admin console provides an interface where the retail business owner can view incoming orders with customer and delivery details and mark orders as accepted or fulfilled (Basis: BRD Key Features and Journey, blocks b0018, b0028–b0030). This admin UI is the primary interface for fulfilment status updates.
- Checkout flow: The customer-facing checkout collects delivery details and captures payment so customers complete paid orders (Basis: BRD Key Features, blocks b0016–b0017).

## 4. Functional Requirements

### 4.1 Requirements summary

| ID | Requirement | AI tag |
| --- | --- | --- |
| FR-001 | Allow a retail business owner to create a product listing | DETERMINISTIC |
| FR-002 | Validate that a listing's required fields are present and reject the… | DETERMINISTIC |
| FR-003 | Surface an error to the retail business owner when a save or publish… | DETERMINISTIC |
| FR-004 | Allow a Customer to add a product to their shopping cart and set the… | DETERMINISTIC |
| FR-005 | Display the Customer's current cart contents, quantities and… | DETERMINISTIC |
| FR-006 | Prevent adding or increasing an item's quantity in the cart beyond… | DETERMINISTIC |
| FR-007 | Report an error and preserve the cart state when an update operation… | DETERMINISTIC |
| FR-008 | Collect delivery details from the Customer during checkout so the… | DETERMINISTIC |
| FR-009 | Capture payment during checkout | DETERMINISTIC |
| FR-010 | Accept online payments during the checkout process | DETERMINISTIC |
| FR-011 | Accept online payments during checkout | DETERMINISTIC |
| FR-012 | Process payments during checkout | DETERMINISTIC |
| FR-013 | Integrate with external payment provider(s) so captured payments can… | DETERMINISTIC |
| FR-014 | Allow the Retail business owner to view incoming orders in the admin… | DETERMINISTIC |
| FR-015 | Allow the Retail business owner to create, update and remove catalog… | DETERMINISTIC |
| FR-016 | Send a notification to the Retail business owner when a new order is… | DETERMINISTIC |
| FR-017 | Prevent invalid order state transitions by validating requested… | DETERMINISTIC |
| FR-018 | Handle notification delivery failures by retrying delivery and, if… | DETERMINISTIC |
| FR-019 | Provide basic sales and order reports to the Retail business owner… | DETERMINISTIC |
| FR-020 | Allow the Retail business owner to initiate and record refunds… | DETERMINISTIC |
| FR-021 | Record delivery instructions and recipient contact details on the… | DETERMINISTIC |
| FR-022 | Allow the retail owner to attach handoff details including time… | DETERMINISTIC |
| FR-023 | Prevent confirmation of the order for local delivery if required… | DETERMINISTIC |
| FR-024 | Mark the order as pending and notify the retail owner | DETERMINISTIC |
| FR-025 | Record that delivery is the retailer's responsibility and not… | DETERMINISTIC |
| FR-026 | Restrict storefront visibility and any city-specific rules to the… | DETERMINISTIC |
| FR-027 | Allow the Retail business owner to select and save a single named… | DETERMINISTIC |
| FR-028 | Prevent the Customer from placing an order | DETERMINISTIC |
| FR-029 | Show an error and prevent saving the launch city selection | DETERMINISTIC |

### 4.2 Catalog creation and management

#### FR-001: Allow a retail business owner to create a product listing

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD states retailers can create and manage a simple product catalog with listings (Key Features, block b0014)
- **Obligations**:
  - **FR-001.B1** [INPUT] System MUST allow a retail business owner to create a product listing. _Evidence: BRD Key Features (b0014)_

#### FR-002: Validate that a listing's required fields are present and reject the…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD describes catalog management and implies listings include price and stock fields that must be provided (Key Features, block b0014)
- **Obligations**:
  - **FR-002.B1** [INPUT] System MUST validate that a listing's required fields are present and reject the create or update request if they are missing. _Evidence: BRD Key Features (b0014)_

#### FR-003: Surface an error to the retail business owner when a save or publish…

- **AI tag**: DETERMINISTIC
- **Priority**: SHOULD
- **Basis**: The BRD lists catalog creation and management in scope and notes the platform should support saving and publishing listings (Scope, block b0036)
- **Obligations**:
  - **FR-003.B1** [INPUT] System MUST surface an error to the retail business owner when a save or publish operation fails. _Evidence: BRD Scope (b0036)_

### 4.3 Shopping cart

#### FR-004: Allow a Customer to add a product to their shopping cart and set the…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD says customers can add products to a cart and review selections (Key Features, block b0015)
- **Obligations**:
  - **FR-004.B1** [INPUT] System MUST allow a Customer to add a product to their shopping cart and set the desired quantity. _Evidence: BRD Key Features (b0015)_

#### FR-005: Display the Customer's current cart contents, quantities and…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD places customer shopping cart and checkout flow in scope and states customers can review their selections (Scope, block b0037)
- **Obligations**:
  - **FR-005.B1** [INPUT] System MUST display the Customer's current cart contents, quantities and line-item totals for review. _Evidence: BRD Scope (b0037)_

#### FR-006: Prevent adding or increasing an item's quantity in the cart beyond…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD says customers can add products to a cart and implies stock is part of product listings (Key Features, block b0015)
- **Obligations**:
  - **FR-006.B1** [INPUT] System MUST prevent adding or increasing an item's quantity in the cart beyond the available stock and report the constraint to the Customer. _Evidence: BRD Key Features (b0015)_

#### FR-007: Report an error and preserve the cart state when an update operation…

- **AI tag**: DETERMINISTIC
- **Priority**: SHOULD
- **Basis**: The BRD places shopping cart and checkout flow in scope and describes cart review and updates (Scope, block b0037)
- **Obligations**:
  - **FR-007.B1** [INPUT] System MUST report an error and preserve the cart state when an update operation fails due to a service or persistence error. _Evidence: BRD Scope (b0037)_

### 4.4 Checkout flow and payments

#### FR-008: Collect delivery details from the Customer during checkout so the…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD states customers can complete an order through a checkout flow that collects delivery details and payment
- **Obligations**:
  - **FR-008.B1** [INPUT] System MUST collect delivery details from the Customer during checkout so the order has delivery information recorded _Evidence: BRD Key Features (b0016)_

#### FR-009: Capture payment during checkout

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD lists payment capture as part of the scope for checkout and payment capture
- **Obligations**:
  - **FR-009.B1** [INPUT] System MUST capture payment during checkout. _Evidence: BRD Scope (b0038)_

#### FR-010: Accept online payments during the checkout process

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD says retailers can accept online payments during checkout so orders can be paid for on the platform
- **Obligations**:
  - **FR-010.B1** [INPUT] System MUST accept online payments during the checkout process _Evidence: BRD Key Features (b0017)_

#### FR-011: Accept online payments during checkout

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD describes accepting online payments and implies standard payment handling, including validating payment details and handling payment instruments
- **Obligations**:
  - **FR-011.B1** [INPUT] System MUST accept online payments during checkout. _Evidence: BRD Key Features (b0017)_

#### FR-012: Process payments during checkout

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD says the platform accepts online payments and implies handling of payment outcomes; it specifies that payment should be supported during checkout
- **Obligations**:
  - **FR-012.B1** [INPUT] System MUST process payments during checkout. _Evidence: BRD Key Features (b0017)_

#### FR-013: Integrate with external payment provider(s) so captured payments can…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD requires integration with payment providers but leaves exact provider selection to the owner; integrating with external provider(s) is inferred as necessary to process captured payments. Confirmed by the product owner during the inferred review (block o-FR-013)
- **Obligations**:
  - **FR-013.B1** [INFERRED] System MUST integrate with external payment provider(s) so captured payments can be processed

### 4.5 Owner admin console

#### FR-014: Allow the Retail business owner to view incoming orders in the admin…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD describes an Owner admin console where owners can view incoming orders and manage orders and the Scope mentions the admin console for owners
- **Obligations**:
  - **FR-014.B1** [INPUT] System MUST allow the Retail business owner to view incoming orders in the admin console. _Evidence: BRD Key Features / Scope (b0018, b0039)_

#### FR-015: Allow the Retail business owner to create, update and remove catalog…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD says retailers can create and manage a simple product catalog so customers can browse available items online
- **Obligations**:
  - **FR-015.B1** [INPUT] System MUST allow the Retail business owner to create, update and remove catalog items and their basic data. _Evidence: BRD Key Features (b0018)_

#### FR-016: Send a notification to the Retail business owner when a new order is…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The order fulfilment journey implies the owner is alerted to new orders; the BRD describes the owner receiving an order notification in the journey, so a notification to the owner is inferred to meet that expectation. Confirmed by the product owner during the inferred review (block o-FR-016)
- **Obligations**:
  - **FR-016.B1** [INFERRED] System MUST send a notification to the Retail business owner when a new order is received so the owner is alerted to incoming orders.

#### FR-017: Prevent invalid order state transitions by validating requested…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD describes the Owner admin console for managing orders and implies the console enforces sensible order state management
- **Obligations**:
  - **FR-017.B1** [INPUT] When the Retail business owner changes an order's status, System MUST prevent invalid order state transitions by validating requested status changes and rejecting ones that would produce an invalid state (for example moving a fulfilled order back to pending). _Evidence: BRD Key Features (b0018)_

#### FR-018: Handle notification delivery failures by retrying delivery and, if…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: Handling notification delivery failures is inferred as necessary operational behaviour to ensure the owner can act on new orders when notifications fail; the BRD's journey expectation that the owner is alerted to orders supports this inference. Confirmed by the product owner during the inferred review (block o-FR-018)
- **Obligations**:
  - **FR-018.B1** [INFERRED] System MUST handle notification delivery failures by retrying delivery and, if retries fail, surfacing an actionable error to the Retail business owner.

#### FR-019: Provide basic sales and order reports to the Retail business owner…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The plan and owner answers specify that basic reports (sales and orders) are included at launch; the BRD does not include a dedicated block that states these reports, so the requirement is inferred from the planned admin scope. Confirmed by the product owner during the inferred review (block o-FR-019)
- **Obligations**:
  - **FR-019.B1** [INFERRED] System MUST provide basic sales and order reports to the Retail business owner in the admin console.

#### FR-020: Allow the Retail business owner to initiate and record refunds…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The plan and owner answers indicate refund flows are included at launch; the BRD does not include a block that formalises refunds, so supporting refund flows in the admin console is inferred from the planned scope. Confirmed by the product owner during the inferred review (block o-FR-020)
- **Obligations**:
  - **FR-020.B1** [INFERRED] System MUST allow the Retail business owner to initiate and record refunds against orders in the admin console.

### 4.6 Local-delivery support

#### FR-021: Record delivery instructions and recipient contact details on the…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD says the platform records delivery instructions and contact details so the retailer can arrange local delivery (Key Features, block b0019)
- **Obligations**:
  - **FR-021.B1** [INPUT] When retailer-arranged local delivery is selected, System MUST record delivery instructions and recipient contact details on the order. _Evidence: BRD Key Features (b0019)_

#### FR-022: Allow the retail owner to attach handoff details including time…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD lists support for retailer-arranged local delivery handoffs and handoff details in Scope (block b0040)
- **Obligations**:
  - **FR-022.B1** [INPUT] When the retail owner marks an order for retailer-arranged local delivery, System MUST allow the retail owner to attach handoff details including time, pickup point and contact to the order. _Evidence: BRD Scope (b0040)_

#### FR-023: Prevent confirmation of the order for local delivery if required…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD states the platform records delivery instructions and contact details so the retailer can arrange local delivery (Key Features, block b0019)
- **Obligations**:
  - **FR-023.B1** [INPUT] When an order is being confirmed for retailer-arranged local delivery, System MUST prevent confirmation of the order for local delivery if required delivery contact details are missing. _Evidence: BRD Key Features (b0019)_

#### FR-024: Mark the order as pending and notify the retail owner

- **AI tag**: DETERMINISTIC
- **Priority**: SHOULD
- **Basis**: The BRD lists support for retailer-arranged local delivery handoffs in Scope and indicates the owner arranges fulfilment (block b0040)
- **Obligations**:
  - **FR-024.B1** [INPUT] When required delivery or handoff information is missing or incomplete, System MUST mark the order as pending and notify the retail owner. _Evidence: BRD Scope (b0040)_

#### FR-025: Record that delivery is the retailer's responsibility and not…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: Managed shipping and carrier integrations are out of scope in the BRD (Scope, block b0043), so the retailer is responsible for arranging and executing local delivery; the system must reflect that responsibility. Confirmed by the product owner during the inferred review (block o-FR-025)
- **Obligations**:
  - **FR-025.B1** [INFERRED] System MUST record that delivery is the retailer's responsibility and not provide managed carrier fulfilment for the order. _Evidence: BRD Scope (b0043)_

### 4.7 City-limited launch

#### FR-026: Restrict storefront visibility and any city-specific rules to the…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD says the platform can restrict storefront visibility and order acceptance to a single named city for launch
- **Obligations**:
  - **FR-026.B1** [INPUT] System MUST restrict storefront visibility and any city-specific rules to the owner-selected named launch city. _Evidence: BRD Key Features (b0020)_

#### FR-027: Allow the Retail business owner to select and save a single named…

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The owner must be able to choose the launch city for the stated single-city restriction; the BRD describes the owner selecting a single named city but provides no block for the save action, so storing the selection is inferred to enable the feature. Confirmed by the product owner during the inferred review (block o-FR-027)
- **Obligations**:
  - **FR-027.B1** [INFERRED] System MUST allow the Retail business owner to select and save a single named launch city for the storefront.

#### FR-028: Prevent the Customer from placing an order

- **AI tag**: DETERMINISTIC
- **Priority**: MUST
- **Basis**: The BRD states that storefront visibility and order acceptance are restricted to a single named launch city for launch
- **Obligations**:
  - **FR-028.B1** [INPUT] When the Customer's delivery address or chosen pickup location is outside the selected launch city, System MUST prevent the Customer from placing an order. _Evidence: BRD Key Features (b0020)_

#### FR-029: Show an error and prevent saving the launch city selection

- **AI tag**: DETERMINISTIC
- **Priority**: SHOULD
- **Basis**: The BRD describes the platform's single-city launch restriction and owner selection of a named city, implying invalid or multi-city inputs must be rejected
- **Obligations**:
  - **FR-029.B1** [INPUT] When the Retail business owner attempts to set multiple launch cities or provides an invalid city identifier, System MUST show an error and prevent saving the launch city selection. _Evidence: BRD Key Features (b0020)_

## 5. Use Case Analysis

### 5.1 Actors & System Boundary

#### Primary actors

- **Retail business owner**: The retailer role that creates and publishes product listings, receives incoming orders with customer and delivery details, reviews orders in the admin console, marks orders accepted and fulfilled, and arranges local delivery. (Basis: BRD Journey 1, blocks b0023, b0025, b0028–b0030)
- **Customer (buyer)**: The person who browses the storefront, adds products to the shopping cart, completes checkout and payment, and provides delivery details. (Basis: BRD Key Features and Journey 1, blocks b0014–b0016, b0024, b0027)
- **Customer**

#### System actors

- **External payment providers**: Third-party payment services that the platform interacts with during checkout to capture payments; provider selection is left open in the BRD. (Basis: BRD Key Features and Scope, blocks b0017, b0038)

### 5.2 System Context Diagram

- **People**: Retail business owner, Customer (buyer), Customer
- **External systems**: External payment providers

### 5.3 Use Case Specifications

#### 5.3.1 Catalog creation and management

##### UC-001: Retail owner creates or edits and publishes a product listing

- **Actors**: Retail business owner
- **Parent requirements**: FR-001, FR-002, FR-003
- **Goal**: Create, edit, publish a product listing and handle validation or save failures
- **Preconditions**: The retail business owner has access to the owner admin console and is ready to create or edit listings.
- **Success scenario**:
  1. Retail business owner opens the owner admin console and starts creating or editing a product listing
  2. Retail business owner enters a title, description, price and stock for the product
     - **2a** (exception) The entered price or stock is invalid; the system rejects the save or publish request, shows validation errors and leaves the user's entered listing data intact so the owner can correct it.
  3. Retail business owner requests the system to save or publish the product listing
     - **3a** (exception) The save or publish operation fails due to a system error; the system surfaces an error and preserves the user's entered listing data so the owner can retry.
  4. The system validates the entered price and stock and rejects the request if validation fails showing the validation errors
  5. If validation passes, the system saves the listing and, on publish request, marks the listing as published and visible in the storefront
- **Postconditions**: A saved product listing exists in the catalog; if published, the listing is visible in the storefront limited by launch scope.
- **Source**: INPUT
- **Basis**: The BRD describes catalog creation and management and scope for catalog listings (Key Features, block b0014; Scope, block b0036)

_Evidence: BRD Key Features / Scope (b0014, b0036)_

#### 5.3.2 Shopping cart

##### UC-002: Shopping cart

- **Actors**: Customer
- **Parent requirements**: FR-004, FR-005, FR-006, FR-007
- **Goal**: Enable a Customer to add, update or remove items in the shopping cart, review the cart contents, and handle stock validation or update failures.
- **Preconditions**: The Customer has an active session and a shopping cart exists for that session.
- **Success scenario**:
  1. The Customer browses the catalog and chooses a product to add to the cart.
  2. The Customer adds the chosen product to their shopping cart and sets the desired quantity.
     - **2a** (exception) the Customer attempts to set a quantity that exceeds available stock
       - **2a1** The System rejects the requested increase and reports the stock constraint to the Customer (stock validation fails).
  3. The System shows the updated cart contents, quantities and line-item totals for the Customer to review.
  4. The Customer updates item quantities or removes items as needed.
     - **4a** (exception) an update operation fails due to a service or persistence error
       - **4a1** The System reports an error and preserves the existing cart state (update operation fails).
  5. If the Customer proceeds to checkout the cart contents are used to start the checkout flow.
- **Postconditions**: The shopping cart reflects the Customer's last successful additions, updates or removals and any rejected changes due to stock limits or update failures have not been applied.
- **Source**: INPUT
- **Basis**: The BRD describes that customers can add products to a cart and review selections (Key Features, block b0015) and that customer shopping cart and checkout flow are in scope (Scope, block b0037)

_Evidence: BRD Key Features; Scope (b0015, b0037)_

#### 5.3.3 Checkout flow and payments

##### UC-003: Customer checkout and payment

- **Actors**: Customer (buyer)
- **Parent requirements**: FR-008, FR-009, FR-011, FR-010, FR-012, FR-013
- **Goal**: Customer completes a paid order by providing delivery and payment details and confirming payment
- **Preconditions**: The Customer has items in the shopping cart and the System is able to start a checkout session.
- **Success scenario**:
  1. The Customer reviews the shopping cart and proceeds to checkout.
  2. The Customer enters delivery details.
  3. The Customer provides payment details.
     - **3a** (exception) the Customer provides invalid payment details
       - **3a1** The System reports the validation failure and allows the Customer to correct the details or choose an alternative payment method (exception).
  4. The System validates the payment details and tokenises or verifies the payment instrument.
  5. The Customer confirms payment.
  6. The System captures payment and records the order as paid.
     - **6a** (exception) payment capture fails due to a payment provider error
       - **6a1** The System informs the Customer, preserves the cart, and offers retry or an alternative payment method (exception).
- **Postconditions**: An order exists with payment captured and order state recorded as paid, or the cart remains preserved if payment failed.
- **Source**: INPUT
- **Basis**: The BRD describes a checkout flow that collects delivery details and payment and that the platform accepts online payments and captures payment during checkout

_Evidence: BRD Key Features / Scope (b0016, b0017, b0038)_

##### UC-004: Owner configures payment providers

- **Actors**: Retail business owner
- **Parent requirements**: FR-013
- **Goal**: Retail business owner configures which payment providers the shop will use at launch and saves the configuration
- **Preconditions**: The Retail business owner is authenticated and authorised to manage shop settings.
- **Success scenario**:
  1. The Retail business owner opens the payment provider configuration area.
  2. The Retail business owner selects one or more payment providers to enable for the shop.
     - **2a** (exception) the Retail business owner selects a provider that is unsupported
       - **2a1** The System informs the owner that the selection is not supported and prevents saving (exception).
  3. The Retail business owner enters provider credentials or configuration details.
     - **3a** (exception) the Retail business owner provides invalid provider credentials
       - **3a1** The System rejects the credentials, reports the validation failure, and does not save the provider configuration (exception).
  4. The Retail business owner saves the payment provider configuration.
  5. The System records the configured providers for use during checkout.
- **Postconditions**: The shop's payment provider configuration is recorded for use during customer checkout.
- **Source**: INFERRED
- **Basis**: The BRD does not name specific provider blocks for configuration at launch; provider choice and concrete integrations are left to the owner, so a configuration use case is inferred to implement provider selection. Confirmed by the product owner during the inferred review (block o-UC-004)

#### 5.3.4 Owner admin console

##### UC-005: Owner manage incoming orders

- **Actors**: Retail business owner
- **Parent requirements**: FR-014, FR-016, FR-017, FR-018
- **Goal**: Owner views incoming orders and marks them accepted or fulfilled.
- **Preconditions**: An order with completed checkout and payment exists in the system and the owner is signed in to the admin console.
- **Success scenario**:
  1. The Retail business owner views the list of incoming orders in the admin console.
     - **1a** (exception) the system fails to deliver the new-order notification to the owner
       - **1a1** The system surfaces an actionable delivery error to the owner and preserves the order in the incoming list so the owner can view it manually.
  2. The owner selects an order to view its details including customer and delivery information.
  3. The owner marks the order as accepted.
     - **3a** (exception) the owner attempts an invalid state change (for example moving a fulfilled order back to pending)
       - **3a1** The system rejects the change and reports the validation failure to the owner.
  4. The owner arranges fulfilment (retailer-arranged delivery) and then marks the order as fulfilled.
- **Postconditions**: The order is recorded with the updated status (accepted or fulfilled) and the system retains a record of any validation or notification errors surfaced to the owner.
- **Source**: INPUT
- **Basis**: The BRD describes the Owner admin console capability to view incoming orders and mark orders as fulfilled

_Evidence: BRD Key Features (b0018)_

##### UC-006: Owner manage product catalog

- **Actors**: Retail business owner
- **Parent requirements**: FR-015
- **Goal**: Owner creates, edits and removes product catalog items.
- **Preconditions**: The owner is authenticated in the admin console and the catalog management feature is enabled for the store.
- **Success scenario**:
  1. The Retail business owner opens the catalog management area in the admin console.
  2. The owner creates a new product listing by entering the item's basic data (title, price, stock).
     - **2a** (exception) the owner provides invalid item data (for example missing required fields)
       - **2a1** The system rejects the create or update and shows validation feedback to the owner.
  3. The owner edits an existing product's basic data and saves the changes.
  4. The owner removes a product from the catalog when desired.
- **Postconditions**: The catalog reflects the created, updated or removed product items and any validation failures are recorded.
- **Source**: INPUT
- **Basis**: The BRD says retailers can create and manage a simple product catalog so customers can browse available items online

_Evidence: BRD Key Features (b0018)_

##### UC-007: Owner reporting and refunds

- **Actors**: Retail business owner
- **Parent requirements**: FR-019, FR-020
- **Goal**: Owner runs basic sales/order reports and issues refunds when required.
- **Preconditions**: The owner is authenticated in the admin console and there are orders and sales data available for reporting.
- **Success scenario**:
  1. The Retail business owner opens the reports area in the admin console.
  2. The owner requests a sales or orders report for the available date range.
  3. The system generates the requested report and shows it to the owner.
     - **3a** (exception) report generation fails (for example due to a data or generation error)
       - **3a1** The system reports the failure to the owner and provides an option to retry.
  4. If needed, the owner selects an order and initiates a refund flow in the admin console.
     - **4a** (exception) a refund validation fails (for example the order is ineligible)
       - **4a1** The system rejects the refund request and reports the reason to the owner.
- **Postconditions**: The requested report is available to the owner and any completed refunds are recorded against the affected orders.
- **Source**: INFERRED
- **Basis**: The plan specifies that basic reports and refund flows are included at launch; the BRD does not include a block that states these features, so this use case is inferred from the planned admin scope. Confirmed by the product owner during the inferred review (block o-UC-007)

#### 5.3.5 Local-delivery support

##### UC-008: Retail owner manages retailer-arranged local delivery handoff

- **Actors**: Retail business owner (supporting: Customer)
- **Parent requirements**: FR-021, FR-022, FR-023, FR-024, FR-025
- **Goal**: Retail owner records delivery instructions and handoff details and handles missing or invalid delivery information so the retailer can arrange local delivery.
- **Preconditions**: An order exists that is paid and waiting for fulfillment and retailer-arranged local delivery has been selected.
- **Success scenario**:
  1. Customer completes checkout and payment and selects retailer-arranged local delivery.
  2. The system makes the paid order available to the retail owner in the Owner admin console.
  3. The retail owner marks the order for retailer-arranged local delivery and enters delivery instructions and recipient contact details and, where applicable, handoff details (time and pickup point).
     - **3a** (exception) the retail owner enters delivery contact details that fail validation
       - **3a1** The system rejects the entry, keeps the order pending and notifies the retail owner that details are invalid.
  4. The system validates that required delivery contact details are present.
     - **4a** (exception) validation times out or an external dependency fails
       - **4a1** The system marks the order pending and notifies the retail owner that validation failed.
  5. If validation passes, the system records the delivery instructions, recipient contact details and any handoff details on the order and marks the order as ready for retailer fulfilment.
  6. If validation fails or information is incomplete, the system marks the order as pending and notifies the retail owner to supply the missing or corrected information.
- **Postconditions**: Either the order is recorded as ready for retailer fulfilment with delivery and handoff details stored, or the order is marked pending with a notification to the retail owner requesting missing or corrected information.
- **Source**: INPUT
- **Basis**: The BRD describes support for retailer-arranged local-delivery handoff and recording delivery details (Key Features, block b0019) and lists support for retailer-arranged local delivery handoffs in Scope (block b0040)

_Evidence: BRD Key Features / Scope (b0019, b0040)_

#### 5.3.6 City-limited launch

##### UC-009: Select and save launch city

- **Actors**: Retail business owner
- **Parent requirements**: FR-027, FR-026, FR-029
- **Goal**: Retail owner selects and saves a single named launch city for the storefront, and receives an error if the input is invalid or attempts are made to set multiple cities.
- **Preconditions**: The Retail business owner is authenticated and has an editable storefront.
- **Success scenario**:
  1. The Retail business owner chooses a named city for the storefront launch.
  2. The Retail business owner submits the chosen city to save it as the storefront's launch city.
     - **2a** (exception) the owner attempts to set more than one city in a single save
       - **2a1** The System rejects the request, shows an error indicating only one city may be set, and does not save any change.
  3. The System validates the submitted city identifier.
     - **3a** (exception) the city identifier is invalid
       - **3a1** The System rejects the save, shows an error to the owner, and does not change the saved launch city.
  4. The System saves the chosen city as the single launch city for the storefront and confirms success to the owner.
- **Postconditions**: The storefront has a single named launch city saved, or the previously saved city remains unchanged if validation failed.
- **Source**: INPUT
- **Basis**: The BRD specifies that the platform restricts storefront visibility and order acceptance to a single named city for launch

_Evidence: BRD Key Features (b0020)_

##### UC-010: Browse storefront limited to launch city

- **Actors**: Customer (buyer)
- **Parent requirements**: FR-026
- **Goal**: Customer browses the storefront limited to the launch city and sees content and availability specific to that city.
- **Preconditions**: The storefront has a single named launch city configured.
- **Success scenario**:
  1. A Customer navigates to the storefront.
  2. The System determines the storefront's launch city and filters storefront visibility and content for that city.
     - **2a** (exception) the System cannot determine storefront locale due to missing configuration
       - **2a1** The System shows a notice that the store is unavailable and prevents browsing of city-specific availability.
  3. The System shows product availability and localized content relevant to the launch city to the Customer.
- **Postconditions**: The Customer sees storefront content and availability filtered for the configured launch city.
- **Source**: INPUT
- **Basis**: The BRD specifies the platform can restrict storefront visibility and order acceptance to a single named city for launch

_Evidence: BRD Key Features (b0020)_

##### UC-011: Place order constrained by launch city

- **Actors**: Customer (buyer)
- **Parent requirements**: FR-028, FR-026
- **Goal**: Customer places an order only when the delivery address or chosen pickup location is within the configured launch city; otherwise the Customer is blocked and notified.
- **Preconditions**: The storefront has a single named launch city configured and the Customer has items in the cart ready for checkout.
- **Success scenario**:
  1. A Customer proceeds to checkout with selected products.
  2. The Customer enters a delivery address or selects a pickup location.
     - **2a** (exception) the Customer enters an address the System cannot validate
       - **2a1** The System requests the Customer to correct the address and does not proceed to order placement.
  3. The System checks whether the entered delivery address or pickup location is within the storefront's configured launch city.
     - **3a** (exception) the delivery address or pickup location is outside the configured launch city
       - **3a1** The System rejects the order placement, shows an explanatory message that orders are not accepted outside the launch city, and prevents completion of checkout.
  4. If the address or pickup location is within the launch city, the System allows the checkout to proceed to payment and order placement.
- **Postconditions**: An order is placed only if the delivery address or pickup location is within the launch city; otherwise no order is created and the Customer is informed.
- **Source**: INPUT
- **Basis**: The BRD states that storefront visibility and order acceptance are restricted to a single named launch city for launch

_Evidence: BRD Key Features (b0020)_

## 6. Risks & Mitigations

| ID | Risk | Likelihood | Impact | Mitigation | Evidence |
| --- | --- | --- | --- | --- | --- |
| R-001 | orders fail because retailers must arrange local delivery themselves and may lack a structured handoff |  |  | Require the admin console to record delivery instructions and contact details and provide a clear order status workflow the owner uses to mark orders accepted and fulfilled. |  |

## 7. Constraints

- **C-001** Launch limited to a single named city or local region as the platform's storefront visibility and order acceptance scope for initial launch. Rationale: the BRD limits geographic scope to one named city for launch (b0041). _Evidence: BRD : Scope (b0041)_
- **C-002** Managed shipping and carrier integrations are out of scope at launch; fulfilment and local delivery are arranged by the retailer. Rationale: the BRD explicitly excludes platform-managed shipping and carrier integrations at launch (b0043). _Evidence: BRD : Scope (b0043)_
- **C-003** Multi-city or national launch is out of scope at launch; broader geographic scale is deferred. Rationale: the BRD restricts launch to one named city and defers multi-city expansion (b0044). _Evidence: BRD : Scope (b0044)_
- **C-004** Advanced marketplace features (multi-vendor storefronts, vendor commissions) are out of scope at launch. Rationale: the BRD targets single-retailer storefronts and excludes marketplace features (b0045). _Evidence: BRD : Scope (b0045)_
- **C-005** Full-featured admin for large teams is out of scope; day-to-day users are retail business owners and broader staff-management features are deferred. Rationale: the BRD describes the day-to-day user as the retail business owner and defers broader staff management (b0039, b0046). _Evidence: BRD : Scope (b0039, b0046)_

## 8. Assumptions

- **A-001** The retailer arranges and executes local delivery themselves rather than platform-managed shipping. Basis: The BRD states the platform records delivery details and supports a retailer-arranged handoff. _Evidence: BRD : Key Features (b0019, b0026)_
- **A-002** The day-to-day user is the retail business owner rather than store staff. Basis: The BRD describes day-to-day users as retail business owners and defers broader staff-management features. _Evidence: BRD : Scope (b0039, b0046)_
- **A-003** The owner will select the single named city for launch before release. Basis: The BRD asks which exact named city will be used for launch but does not record an answer (unit pack question blocks referencing launch city).
- **A-004** A numeric KPI target for "Average monthly online orders per retailer" is required but not yet provided by the owner. Basis: The BRD records the KPI and states "Target: To be confirmed". _Evidence: BRD : Success Criteria (b0033)_

## 9. AI Triage

| Tag | Requirements |
| --- | --- |
| Deterministic | 29 |
| AI candidate | 0 |
| Hybrid | 0 |
| Unclear | 0 |

- **DETERMINISTIC**: 29 requirements across Catalog creation and management, Shopping cart, Checkout flow and payments, Owner admin console and 2 more

## 10. Glossary

- **Average monthly online orders per retailer**: Platform order counts per retailer averaged monthly; target to be confirmed.

## 11. Traceability Matrix

| Requirement | Module | Priority | Use cases | BRD blocks | Source |
| --- | --- | --- | --- | --- | --- |
| FR-001 | Catalog creation and management | MUST | UC-001 | b0014 | INPUT |
| FR-002 | Catalog creation and management | MUST | UC-001 | b0014 | INPUT |
| FR-003 | Catalog creation and management | SHOULD | UC-001 | b0036 | INPUT |
| FR-004 | Shopping cart | MUST | UC-002 | b0015 | INPUT |
| FR-005 | Shopping cart | MUST | UC-002 | b0037 | INPUT |
| FR-006 | Shopping cart | MUST | UC-002 | b0015 | INPUT |
| FR-007 | Shopping cart | SHOULD | UC-002 | b0037 | INPUT |
| FR-008 | Checkout flow and payments | MUST | UC-003 | b0016 | INPUT |
| FR-009 | Checkout flow and payments | MUST | UC-003 | b0038 | INPUT |
| FR-010 | Checkout flow and payments | MUST | UC-003 | b0017 | INPUT |
| FR-011 | Checkout flow and payments | MUST | UC-003 | b0017 | INPUT |
| FR-012 | Checkout flow and payments | MUST | UC-003 | b0017 | INPUT |
| FR-013 | Checkout flow and payments | MUST | UC-003, UC-004 | none | INFERRED |
| FR-014 | Owner admin console | MUST | UC-005 | b0018, b0039 | INPUT |
| FR-015 | Owner admin console | MUST | UC-006 | b0018 | INPUT |
| FR-016 | Owner admin console | MUST | UC-005 | none | INFERRED |
| FR-017 | Owner admin console | MUST | UC-005 | b0018 | INPUT |
| FR-018 | Owner admin console | MUST | UC-005 | none | INFERRED |
| FR-019 | Owner admin console | MUST | UC-007 | none | INFERRED |
| FR-020 | Owner admin console | MUST | UC-007 | none | INFERRED |
| FR-021 | Local-delivery support | MUST | UC-008 | b0019 | INPUT |
| FR-022 | Local-delivery support | MUST | UC-008 | b0040 | INPUT |
| FR-023 | Local-delivery support | MUST | UC-008 | b0019 | INPUT |
| FR-024 | Local-delivery support | SHOULD | UC-008 | b0040 | INPUT |
| FR-025 | Local-delivery support | MUST | UC-008 | none | INFERRED |
| FR-026 | City-limited launch | MUST | UC-009, UC-010, UC-011 | b0020 | INPUT |
| FR-027 | City-limited launch | MUST | UC-009 | none | INFERRED |
| FR-028 | City-limited launch | MUST | UC-011 | b0020 | INPUT |
| FR-029 | City-limited launch | SHOULD | UC-009 | b0020 | INPUT |

## 12. Open Issues

- Part of the BRD could not be turned into requirements, so nothing from it is in the spec yet. 18 spans, by section: Description: "A simple e-commerce platform for small independent retailers without a web..."; Problem 1: No online sales channel: "Problem 1: No online sales channel", "**Who is affected:** Small independent retailers without a web store", "**Impact:** These retailers can only sell in-person at a shop or local...", "**How this product solves it:** Provide a simple e-commerce platform with..."; Problem 2: Unmanaged local fulfilment: "Problem 2: Unmanaged local fulfilment", "**Who is affected:** Retail business owners who handle fulfilment themselves", "**How this product solves it:** Record order and delivery details in the..."; Journey 1: Receive and fulfill an online order: "**Trigger:** A customer completes checkout and payment", "Owner creates a simple product listing in the catalog with price and stock.", "Owner publishes the storefront limited to the named city.", "Owner arranges local delivery and updates the order status to fulfilled.", "**Outcome:** The retailer receives a paid online order and arranges local..."; Scope: "Managed shipping and carrier integrations (Fulfilment and local delivery are...", "Multi-city or national launch (The owner specified launch in one named city...", "Advanced marketplace features (multi-vendor storefront, vendor commissions)...", "Full featured admin for large teams (Day-to-day users are the retail business..."; Assumptions & Open Questions: "#; Item; Risk / Impact; Owner 1; Question: Which exact named city will we...". (open (not decided, nobody was asked): The spec does not say which reading holds until the owner decides.)
- Failed section "Catalog creation and management": blocking finding criterion.judge.FR-002:F2 at FR-002: FR-002:F2: criterion F2: Is each INPUT requirement supported by the BRD passage its Basis cites? Judge INFERRED requirements under F7, not here. Expected: The cited block states what the requirement says, with its actor, quantity and condition. is unsupported (The cited BRD text does not state required fields (price, stock) or that the system must reject create/update when they are missing.)
- Failed section "Catalog creation and management": blocking finding criterion.judge.FR-003:F2 at FR-003: FR-003:F2: criterion F2: Is each INPUT requirement supported by the BRD passage its Basis cites? Judge INFERRED requirements under F7, not here. Expected: The cited block states what the requirement says, with its actor, quantity and condition. is unsupported (The cited BRD scope text does not mention save or publish operations or that the system must surface errors for those failures.)
- Failed section "Shopping cart": blocking finding criterion.judge.FR-004:F2 at FR-004: FR-004:F2: criterion F2: Is each INPUT requirement supported by the BRD passage its Basis cites? Judge INFERRED requirements under F7, not here. Expected: The cited block states what the requirement says, with its actor, quantity and condition. is unsupported (The cited BRD text (b0015) says customers can add products to a cart and review selections but does not state the ability to set a desired quantity.)
- Failed section "Shopping cart": blocking finding criterion.judge.FR-005:F2 at FR-005: FR-005:F2: criterion F2: Is each INPUT requirement supported by the BRD passage its Basis cites? Judge INFERRED requirements under F7, not here. Expected: The cited block states what the requirement says, with its actor, quantity and condition. is unsupported (The cited BRD passages (b0037 / b0015) place cart and checkout in scope and mention review but do not state display of quantities and line-item totals.)
- Failed section "Shopping cart": blocking finding criterion.judge.FR-006:F2 at FR-006: FR-006:F2: criterion F2: Is each INPUT requirement supported by the BRD passage its Basis cites? Judge INFERRED requirements under F7, not here. Expected: The cited block states what the requirement says, with its actor, quantity and condition. is unsupported (The cited BRD text (b0015) mentions adding products to a cart but does not state stock validation or reporting constraints to the customer.)
- Failed section "Shopping cart": blocking finding criterion.judge.FR-007:F2 at FR-007: FR-007:F2: criterion F2: Is each INPUT requirement supported by the BRD passage its Basis cites? Judge INFERRED requirements under F7, not here. Expected: The cited block states what the requirement says, with its actor, quantity and condition. is unsupported (The cited BRD passages (b0037) place cart updates in scope but do not state error-reporting or cart-preservation behavior on service or persistence failures.)
- Failed section "Local-delivery support": blocking finding criterion.judge.FR-022:F2 at FR-022: FR-022:F2: criterion F2: Is each INPUT requirement supported by the BRD passage its Basis cites? Judge INFERRED requirements under F7, not here. Expected: The cited block states what the requirement says, with its actor, quantity and condition. is unsupported (The cited BRD block (b0040) only notes support for handoffs; it does not state the system must allow attaching handoff details or list time/pickup/contact.)
- Failed section "Local-delivery support": blocking finding criterion.judge.FR-023:F2 at FR-023: FR-023:F2: criterion F2: Is each INPUT requirement supported by the BRD passage its Basis cites? Judge INFERRED requirements under F7, not here. Expected: The cited block states what the requirement says, with its actor, quantity and condition. is unsupported (The cited BRD block (b0019) says the platform records delivery instructions and contact details but does not state the system prevents confirmation when those details are missing.)
- Failed section "Local-delivery support": blocking finding criterion.judge.FR-024:F2 at FR-024: FR-024:F2: criterion F2: Is each INPUT requirement supported by the BRD passage its Basis cites? Judge INFERRED requirements under F7, not here. Expected: The cited block states what the requirement says, with its actor, quantity and condition. is unsupported (The cited BRD block (b0040) lists support for handoffs but does not say the system will mark orders pending or notify the retail owner when information is missing.)
- Failed section "Local-delivery support": blocking finding criterion.judge.FR-025:F1 at FR-025: FR-025:F1: criterion F1: Does each requirement describe one observable behaviour of the system? Expected: One observable system response per requirement. is contradicted (The requirement asserts two separate observable behaviours (record responsibility AND not provide managed carrier fulfilment) in one statement; it should contain a single observable behaviour.)
- Failed section "City-limited launch": blocking finding criterion.judge.FR-028:F2 at FR-028: FR-028:F2: criterion F2: Is each INPUT requirement supported by the BRD passage its Basis cites? Judge INFERRED requirements under F7, not here. Expected: The cited block states what the requirement says, with its actor, quantity and condition. is unsupported (The cited BRD block restricts order acceptance to a single named city but does not mention delivery address or pickup-location checks; the specific condition (address or pickup outside the city) is not stated in the BRD block.)
- Failed section "City-limited launch": blocking finding criterion.judge.FR-029:F2 at FR-029: FR-029:F2: criterion F2: Is each INPUT requirement supported by the BRD passage its Basis cites? Judge INFERRED requirements under F7, not here. Expected: The cited block states what the requirement says, with its actor, quantity and condition. is unsupported (The BRD block states a single named city restriction and owner selection but does not mention invalid city identifiers or multi-city input attempts; those specifics are not present in the cited BRD text.)
- The numeric target that defines success for average monthly online orders per retailer is not provided; the owner must confirm the target.
- The exact named city or local region for the launch is not specified in the BRD; the owner must state which city to restrict storefront visibility and order acceptance to.
- The BRD defers payment provider selection and leaves provider choice open; the spec must be instructed whether specific payment providers must be supported at launch or if provider-agnostic integration hooks are acceptable.

_Evidence: BRD question (a-q-brainstorm-domain-, -market, a-q-checkout-, -payments-provider-selection)_

## References

### Sources

- BRD (version 1)

### BRD references

- BRD : Problem 2: b0010, b0012, b0019
- BRD : Key Features: b0014, b0019, b0035, b0041, b0026
- BRD: b0010, b0018, b0028, b0030, b0039, b0032, b0033
- BRD Journey 1 trigger and steps: b0024, b0027
- BRD Key Features: b0014, b0015, b0016, b0017, b0018, b0019, b0020
- BRD Scope: b0036, b0037, b0038, b0040, b0043
- BRD Key Features / Scope: b0018, b0039, b0014, b0036, b0016, b0017, b0038, b0019, b0040
- BRD Key Features; Scope: b0015, b0037
- BRD : Scope: b0041, b0043, b0044, b0045, b0039, b0046
- BRD : Success Criteria: b0033
- BRD question: a-q-brainstorm-domain-, -market, a-q-checkout-, -payments-provider-selection
