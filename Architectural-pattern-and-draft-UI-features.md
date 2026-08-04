
# Architectural Pattern

## Figure 1 — NSU Companion 3-Tier Layered Client–Server Architecture

<p align="center">
 
<img width="1090" height="962" alt="b2c7efea-bae8-4d87-928c-4449e74de76a" src="https://github.com/user-attachments/assets/b20f5f7c-4d0c-46ec-86ee-be0f2e3ac8b6" />

</p>

---

## Project Decisions

| Category | Choice |
|----------|--------|
| Frontend | React.js |
| Backend | Node.js + Express.js |
| Database | PostgreSQL |
| API Documentation | Swagger (OpenAPI) |
| Project Documentation | GitHub Wiki |
| Version Control | GitHub |
| Project Management | Trello |
| Coding Standard | Airbnb JavaScript Style Guide |
| Formatting | ESLint + Prettier |
| Payment | SSLCommerz Sandbox |
| Notifications | Firebase Cloud Messaging (FCM) |

---

# UI Design

## Login

<p align="center">
  
<img width="418" height="816" alt="a4335a06-ef65-4bf6-9267-4e613e63aac0" src="https://github.com/user-attachments/assets/67784ed1-cc7b-4452-a36b-da6a5a27c74a" />

</p>

**Features**
- Email
- Password
- Login
- Register
- Forgot Password

---

## Student Home

<p align="center">
  
<img width="400" height="846" alt="77fd64cc-2abb-44e6-8896-5420c2083757" src="https://github.com/user-attachments/assets/7c161436-5bbf-4500-8564-71577d465a1f" />

</p>

**Features**
- Search
- Categories
- Featured Items
- Stalls
- Bottom Navigation

---

## Digital Menu

<p align="center">
  
<img width="418" height="886" alt="e94aa6df-7aa5-42a8-be58-5a6b30556f93" src="https://github.com/user-attachments/assets/b0033535-7879-4593-91b0-d50a08ef7c2f" />

</p>

**Features**
- Food image
- Price
- Preparation time
- Availability
- Add to Cart

---

## Cart

<p align="center">
  
<img width="414" height="830" alt="7ec99316-c0b1-40a8-9814-c1e3682c9f41" src="https://github.com/user-attachments/assets/fb4e6e1b-00a1-4a57-80a2-6f68af4fbedb" />

</p>

**Features**
- Selected items
- Quantity
- Pickup time
- Checkout

---

## Payment

<p align="center">
  
<img width="406" height="856" alt="c06a2b58-dfa8-46c0-a2d3-d8ad7483f207" src="https://github.com/user-attachments/assets/2d0a296a-1732-4982-b66d-877acfc55970" />

</p>

**Features**
- Order summary
- SSLCommerz Sandbox payment

---

## Order Tracking

<p align="center">
  
<img width="400" height="876" alt="687e94c6-1a98-41ef-867a-afef3cfb354f" src="https://github.com/user-attachments/assets/52a24f77-575b-46d0-880b-2634f017687a" />

</p>

**Features**
- Token
- Countdown
- Status (Received → Preparing → Ready → Collected)

---

## Vendor Dashboard

<p align="center">
  
<img width="404" height="860" alt="55f8d304-7ab7-40b6-8e5b-3d3d26c4952b" src="https://github.com/user-attachments/assets/a9b733ed-b9b3-4958-9cc7-ea469c4ac339" />

</p>

**Features**
- Orders
- Revenue
- Manage Menu
- Analytics

---

## Menu Management

<p align="center">
  
<img width="430" height="852" alt="5821cd1d-c5a9-4318-ae72-8ca614573047" src="https://github.com/user-attachments/assets/4e67c920-fb95-4945-a081-15e8d4891298" />

</p>

**Features**
- Add/Edit/Delete items
- Toggle availability

---

## Sales Analytics

<p align="center">
  
<img width="430" height="862" alt="503b7367-f8f3-4f93-bd04-36e3e2555b9f" src="https://github.com/user-attachments/assets/5b1fd4ef-cf99-4fc7-a4f7-e8f6d266921c" />

</p>

**Features**
- Daily sales
- Weekly sales
- Monthly sales
- Best-selling items

---

## Admin Dashboard

<p align="center">
  
<img width="456" height="876" alt="8c7c990f-d560-4e19-ae94-813271bf4aa1" src="https://github.com/user-attachments/assets/7f6701fc-758d-408c-aca6-43a4ff2540c8" />

</p>

**Features**
- Users
- Vendors
- Orders
- Failed Payments
- Reports