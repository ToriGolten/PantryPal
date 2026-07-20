> # Instruction: Copy this template to your own repo and edit together with your group.

# Activity 1: App Concept and API Proposal

**PROG7314 | Group Worksheet | Maximum 4 students**

## 1. Group and concept

**Group members and student numbers:**  
ST10442085 Victoria Golten  
ST10439539 Megan Jackson  
ST10441363 Kiaan Naidoo  

**Working app name:**  
PantryPal

**Problem to be solved:**  
Families, homeowners, couples and housemates’ struggles to keep up to date with the food stored in their pantries, fridges and freezes. This leads to food expiring before it is used, possible duplication of products, impulse buying, unnecessary spending and possible increased food waste. Without an application like PantryPal, people often rely on their memory, handwritten shopping lists, notes on phones before shopping which results in shopping is not always accurate or it is difficult to show other household members. Thus, it is important to solve this problem, to help household food management. Which will help with money saving, less unnecessary purchases and less food that is wasted. 

**Target users:**  
The main users of PantryPal are families, households and others responsible for buying and managing groceries.

The users need a simple way to see which food is currently at home, know when food is expiring, avoid buying products that they already have, share shopping lists and updates with other household members and identify products that need to be add to a shopping list. 

Therefore, users will use PantryPal while organizing food at home and when shopping. A mobile app is best as it allows users to quickly check their inventory, update amounts and view shopping list anywhere.


## 2. Proposed mobile solution

**Core solution:** What will the app do, and what is the main user journey?  
PantryPal is a mobile food inventory and shopping management app. Allowing the users to create or join households and record the food items they currently have at home. The users will sign in, create or join a household. They can add food items with the product details, name, quantity, category, storage location and expiry date. The app displays the household inventory and highlights any product that is running low, expiring soon or is already expired. Users can also update quantities when food is used and add the product to a shared shopping list.

User Journey:
1.	Sign in using Google Single Sign On
2.	Create or join a household
3.	Add food items
4.	View inventory
5.	Update quantities
6.	Receiving expiry reminders
7.	Add products to shopping list
8.	View food waste 


**Why Android?** Which mobile capabilities make a native app appropriate?  
An Android application is the best option as the users want access to the pantry information when they are in the kitchen or out shopping, therefore a mobile app is the best option as it is portable. 
Android capabilities that support PantryPal include:

- The camera can be used for barcode scanning and product photographs.
- Push notifications can warn users when products are about to expire.
- Push notifications can inform household members when the shopping list is updated.
- Biometric authentication can provide quick and secure access.
- Room database storage can support offline actions.
- WorkManager can synchronise locally stored changes when the device reconnects.
- Internet connectivity allows communication with the hosted REST API.
- Android localisation resources can support English and isiZulu.
- Users can check their pantry inventory while shopping to avoid duplicate purchases.

**Positive impact:** How will the app benefit users, a community, an organisation, or society?  
PantryPal helps users save money, as they are more aware of what food they have already and which products need to be used first. Having expiry reminders and food waste tracking will encourage the users to use the products before it goes off. By having a sharable function, coordination between the family members will be better which will reduce unnecessary purchases as all household users can see their shopping list from anywhere. Another positive is that it will help reduce waste which lessens unnecessary spending and decreases the amount of waste sent to landmines.

## 3. Custom REST API

Explain what the API stores or processes and why it is central to the app.

**API responsibilities and business logic:**  
The API is necessary because it provides one central source of data for all users in a household. Features such as shared household inventories, shopping-list updates, invitations, expiry processing, waste summaries and notifications will depend on the API.
If the API is temporarily unavailable, users will still be able to view previously cached data and perform selected offline actions. However, new changes will not be shared with other household members, invitations will not work, notifications will not be triggered and pending updates will not be synchronised until the API becomes available again.

The PantryPal REST API will act as the central business and data layer of the application.
The API will store household, inventory, shopping-list and food-waste information in a hosted database.

The API will be responsible for:

- Managing user profiles linked to Single Sign-On accounts.
- Creating households, generating invitation codes and managing household members.
- Controlling which users may access or update household data.
- Storing and managing pantry, fridge and freezer inventory items.
- Validating product details, quantities, expiry dates and required fields.
- Calculating whether items are fresh, expiring soon, expired or low in stock.
- Managing the shared shopping list and preventing unnecessary duplicate entries.
- Recording whether food was consumed, donated, expired or wasted.
- Calculating household food-waste summaries and basic insights.
- Processing offline synchronisation requests and triggering relevant notifications.

List at least five proposed endpoints:

| # | Method and route | Purpose |
|---:|---|---|
| 1 | `POST /api/households` | Creates a new household and generates a unique invitation code. |
| 2 | `POST /api/households/join` | Allows a user to join an existing household using an invitation code. |
| 3 | `GET /api/households/{householdId}/inventory` | Retrieves all inventory items belonging to a household. |
| 4 | `POST /api/households/{householdId}/inventory` | Adds a new food item to the household inventory. |
| 5 | `PUT /api/inventory/{itemId}` | Updates an existing item's quantity, expiry date, storage location or other details. |
| 6 | `GET /api/households/{householdId}/inventory/expiring` | Returns products that are expired or due to expire soon. |
| 7 | `POST /api/households/{householdId}/shopping-list/items` | Adds a product to the shared shopping list. |
| 8 | `PATCH /api/shopping-list/items/{itemId}` | Updates an item's quantity or purchased status. |
| 9 | `POST /api/inventory/{itemId}/outcome` | Records whether an item was consumed, donated, expired or wasted. |
| 10 | `GET /api/households/{householdId}/waste-summary` | Returns household food-waste statistics for a selected period. |

## 4. POE feature fit

| Requirement | How it will fit the proposed app |
|---|---|
| Single Sign-On | Users need accounts so that their pantry information, household membership, shopping lists and preferences can be securely linked to them. Users will sign in with Google using Firebase Authentication, and the authenticated account will be connected to a PantryPal user profile in the custom database. |
| Settings — identify at least three | Users will be able to select their language, choose light or dark mode, set how many days before expiry they want to receive a warning, enable or disable notifications, choose a default storage location, select preferred measurement units and enable biometric access. |
| Biometric authentication | After the first successful Single Sign-On, users may enable fingerprint or facial authentication. Biometrics will protect access to the user's household inventory, shopping lists and account information when the app is reopened on the device. |
| Offline action and synchronisation | Users will be able to view cached inventory information, add products, update quantities and modify shopping-list items while offline. Changes will be stored in Room and synchronised using WorkManager when connectivity returns. |
| Real-time notification | Firebase Cloud Messaging will send expiry reminders, low-stock alerts, household invitation notifications and updates when another household member changes the shopping list. |
| Two South African languages | PantryPal will support English and Afrikaans. These are appropriate because English is widely used in South African applications, while Afrikaans is one of the most widely spoken home languages in South Africa. |

## 5. Five user-defined features

| # | Feature | Purpose and user value |
|---:|---|---|
| 1 | Household food inventory | Users can add, view, edit and remove products stored in the pantry, fridge and freezer. This provides a central record of what food is available at home. |
| 2 | Expiry-date tracking | The app will classify products as fresh, expiring soon or expired. Users will receive reminders so that they can use food before it spoils. |
| 3 | Shared household management | Multiple users can join the same household and manage a shared inventory. This improves coordination between family members, couples or housemates. |
| 4 | Smart shared shopping list | Users can manually add products to a shopping list or add low-stock items directly from the inventory. Household members can see updates and mark products as purchased. |
| 5 | Food-waste tracking and insights | When removing an item, users can record whether it was consumed, donated or wasted. The app will display summaries showing the household's most frequently wasted categories and changes over time. |

## 6. Comparable Android apps

This is not the formal research report. Identify three suitable apps that could later be compared with your concept.

| App | Google Play Store link | Why it is comparable |
|---|---|---|
| NoWaste: Food Inventory Lists | https://play.google.com/store/apps/details?id=com.khcreations.nowaste | NoWaste tracks food stored in the fridge, freezer and pantry. It includes shopping lists, device synchronisation and tools intended to reduce unnecessary purchases and food waste. |
| KitchenPal: Pantry Inventory | https://play.google.com/store/apps/details?id=fr.icuisto.icuisto | KitchenPal combines pantry tracking, expiry dates, barcode scanning, shared grocery lists and household synchronisation. |
| BEEP — Expiry Date Tracking | https://play.google.com/store/apps/details?id=com.bgpworks.beep | BEEP focuses on barcode-based expiry management and reminder notifications. It is comparable to PantryPal's expiry tracking and product capture features. |

## 7. Feasibility and approval

**Proposed technology:** Android stack, API technology, database, hosting, authentication and key SDKs.  

### Android application

- Kotlin
- Jetpack Compose
- Material 3
- MVVM architecture
- Navigation Compose
- Retrofit for REST API communication
- Room database for offline storage
- WorkManager for data synchronisation
- DataStore for app settings
- AndroidX Biometric for fingerprint or facial authentication

### REST API

- ASP.NET Core Web API
- C#
- Entity Framework Core
- DTOs
- Service classes
- Firebase token validation
- Swagger/OpenAPI
- xUnit testing

### Database and storage

- Azure SQL Database or PostgreSQL
- Azure Blob Storage for product images
- Room database for cached and pending offline data

### Hosting

- Azure App Service
- Azure SQL Database
- Azure Blob Storage
- GitHub Education credits where available

An alternative hosting option would be Render or DigitalOcean.

### Authentication and notifications

- Firebase Authentication
- Google SSO
- Firebase Cloud Messaging
- AndroidX Biometric

### Development and DevOps

- GitHub
- Feature branches
- Pull requests
- GitHub Actions
- Automated unit tests
- GitHub Issues or GitHub Projects

**Three main risks and how they will be reduced:**  

1. **Offline synchronisation conflicts**  
   Two household members may update the same product while one device is offline. This risk will be reduced by storing an `updatedAt` timestamp and version number for each item. The API will detect outdated updates and apply a documented conflict strategy.

2. **Maintaining accurate inventory**  
   Users may forget to update pantry items after using or buying food, resulting in inaccurate information. This risk will be reduced by making inventory updates quick and simple and allowing all household members to keep the inventory up to date.

3. **Manual product entry may discourage regular use**  
   Entering every grocery item manually could become repetitive. The app will use short forms, default values, saved categories and recently used products. Barcode scanning may be added as an optional enhancement.

**Scope check:** What will be removed first if the project becomes too large?  

If the project scope becomes too large, the first feature to be simplified will be the food-waste insights. Instead of detailed summaries and trends, the app will simply record whether food was consumed, donated or wasted.
If further scope reduction is required, the shared household functionality can initially be limited to a single household with basic member access, rather than more advanced collaboration features.

## 8. Reflection

**Why is this app worth building?**  
PantryPal is worth building because it addresses the common household problems of food waste, unnecessary spending and poor coordination between household members.

**Why is the API important to the solution?**  
The API provides a central source of household data and allows multiple users to share the same inventory and shopping list. It also performs expiry calculations, manages household access, produces waste summaries and processes synchronised updates.

**Which feature will be the most technically challenging?**  
Offline synchronisation will be the most technically challenging because the app must store changes locally and correctly update the server when internet access returns.

**Which feature provides the most value to users?**  
Expiry-date tracking provides the most value because it helps users identify which food should be used first, reducing both waste and unnecessary spending.

**What would be removed first if the project became too large?**  
Barcode scanning and automatic product lookup would be removed first. Users would still be able to add products manually.

**How is PantryPal different from similar applications?**  
PantryPal will combine shared household inventory management, expiry tracking, a collaborative shopping list, offline synchronisation and food-waste insights in a simple application designed for South African households. It will also include English and isiZulu support.

### Lecturer decision

- [ ] Approved
- [ ] Approved with changes
- [ ] Revise and resubmit

**Conditions or comments:**  
