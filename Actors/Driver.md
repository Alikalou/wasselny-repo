📌 Documentation structure follows the [Actor Template](./README.md).

## Actor: Driver

### 1. Who is the actor?
The Driver is a service provider who operates transportation trips between cities.

He traditionally manages passengers manually (paper records or memory).  
The system helps him digitize his work.

---

### 2. Why does he use the system?
The Driver uses the system to:
- Reduce waiting time at gathering points
- Attract more passengers
- Manage his trips digitally instead of manually
- Monitor earnings and financial obligations
- Organize passenger confirmations

He expects the system to simplify operations and increase efficiency.

---

### 3. High-Level Actions

The Driver can:

- View past trips  
  - See passenger names for each trip  
  - See total revenue generated from each trip  

- View booked passengers for upcoming trips  

- Confirm passenger arrival  
    

- Request trip cancellation  
  - Provide a reason for cancellation  

- View personal information (view-only)  

- View total amount owed to the Admin  

> ⚠ **Pending Decision**
> Should the driver be allowed to edit passenger ID information?
> (Waiting for management confirmation.)


---

### 4. Level of Authority
- Operational-level authority  
- Can view trips info assigned to him only  
- Cannot access other drivers' data  
- Cannot access system configuration settings  
- Cannot manage routes, pricing, or commissions  

---

### 5. Important Constraints
- Cannot create routes or modify system pricing  
- Cannot change commission percentages  
- Trip cancellation may be restricted (limited cancellations allowed)  
- Account may be frozen if financial balance is unpaid  
