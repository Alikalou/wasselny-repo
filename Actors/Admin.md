📌 Documentation structure follows the [Actor Template](./README.md).

## Actor: Super Admin

### 1. Who is the actor?
The Super Admin is the system owner and main controller of the platform.  
He descides about his app data (multiple routes for the same two cities, prices of routes, etc.), performs administrative actions (CRUD), and monitors all transportation operations (Database records).

---

### 2. Why does he use the system?
The Super Admin uses the system to digitally manage and control the transportation business instead of handling it manually.

His goals are to:
- Facilitate and organize transportation services
- Monitor trips and users efficiently
- Maximize profit
- Minimize operational costs
- Ensure compliance and service quality

---

### 3. High-Level Actions

#### Manage Routes & Prices
- Create, edit, and delete routes  
- Set trip prices  
- Set pickup-from-home fees  

#### Manage Drivers
- Create driver accounts  
- Approve driver membership requests  
- View and control driver accounts  
- Monitor ratings and complaints  
- Freeze or activate driver accounts  
- Monitor driver balances and payments  

#### Manage Passengers
- View passenger accounts  
- Suspend or activate accounts  
- View booking history  

#### Monitor Trips
- View all trips (ongoing, completed, cancelled)  
- View full trip and passenger details (including ID)  
- Receive alerts for unconfirmed or cancelled trips  

#### Financial Control
- Set commission percentage for drivers  
- Track driver earnings  
- Freeze accounts if balance is unpaid  

#### Notifications & Promotions
- Send notifications to drivers or passengers  
- Create discount coupons  

#### Contact & Support
- View Contact Us requests  

---

### 4. Level of Authority
- Full system authority  
- Access to all system data  
- Can modify system configuration and user accounts  

---

### 5. Important Constraints
- Must comply with legal requirements (e.g., storing passenger ID data)  
- Financial and operational decisions directly affect system stability  
- Responsible for maintaining data accuracy and service integrity  
