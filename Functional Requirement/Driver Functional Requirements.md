## View Booked Passengers List

### Description:

The system shall allow the driver to view the list of passengers who have booked on a specific trip **before** its departure.

### Input:

- **Trip ID**: The unique identifier of the trip for which the booked passengers need to be viewed.

### Output:

* **List of Bookings**: A collection of bookings associated with the trip, including the following details for each booking:
    * **Booking ID** (Unique ID for the booking).
    * **Passenger Name** (The passenger's name).
    * **Pick-up Location** (Optional).

### Acceptance Criteria:

* The Trip **ID** must match an existing trip record in the system.
* The driver shall see only valid bookings that are associated with the specified trip.
* The list must reflect the most up-to-date bookings at the time of viewing.

### Exception Handling:

* If any of the bookings have been canceled or modified, show a notice indicating that the list is outdated, or that booking statuses have changed.

### Business Rules:

* Only confirmed bookings should be visible to the driver.
* The list should update in real time or at periodic intervals to reflect any changes in the bookings (e.g., cancellations, additions).

## Boarding the Passengers

### Description:
The system shall allow the driver to board passengers upon their arrival at the trip's departure point. The boarding is done by, but is not limited to, scanning a QR code.

### Input:
- **Trip ID**: This is the unique identifier for the trip.
- **Booking ID**: This is the unique identifier for the passenger's booking.
- **Passenger ID**: This is the unique identifier for the passenger.

### Output:
- The **Booking Status** is updated to **Boarded** to indicate that the passenger has boarded.

### Acceptance Criteria:
- The **Booking ID** should be correct.
- The **Passenger ID** should be correct.
- The **Booking** should be part of a trip.
- The **Passenger** shall be part of the booking.
- The system should successfully update the booking status to **completed** upon boarding.

### Exception Handling:
- If the boarding process does not work through QR code scanning, the driver shall be able to manually enter the **Booking ID** to complete the process.

### Business Rules:
- Both manual and QR scanning methods for boarding passengers should be available to the driver.


## Confirm or Edit Passenger ID

### Description:
The system shall allow the driver to confirm or edit the Passenger ID for scheduled trips. This will enable the driver to verify the passenger's identity and make any necessary adjustments to the booking details before departure.

### Inputs:
- **Booking ID**: The unique identifier for the booking associated with the passenger.
- **Passenger ID**: The unique identifier for the passenger (to be confirmed or edited).

### Outputs:
- **Updated Passenger ID**: The system will confirm or update the passenger’s ID, depending on the action taken by the driver.

### Acceptance Criteria:
- The **Booking ID** must be valid and associated with a passenger.
- The system must allow the driver to view and either confirm or edit the **Passenger ID** associated with the booking.
- If the **Passenger ID** is edited, the system must update the booking record accordingly.

### Exception Handling:
- If the **Passenger ID** entered does not match the booking details, the system shall display a validation error and prevent the update.
- If the booking ID is invalid or does not exist, the system shall notify the driver with an appropriate error message.

### Business Rules:
- The driver should be able to confirm the **Passenger ID** directly if it matches the booking information.
- If the driver needs to edit the **Passenger ID**, they must provide valid information, and the system will update the booking record accordingly.
- Ensure that only a **Passenger ID** is indeed part of a trip booking.


## Trip Cancellation Request

### Description:
The system shall allow the driver to send a cancelation request to the admin. The request shall contain the reason of cancelation along with the trip details sent to the admin.

### Inputs:
- **Trip ID**: The unique identifier for the scheduled trip to be canceled.
- **Driver ID**: The unique identifier for the driver requesting the cancellation.
- **Cancellation Reason**: The reason for canceling the trip.

### Outputs:
- **Notification**: A notification will be sent to the admin about the cancellation request.
- **Cancellation Request**: A cancellation request containing the trip details, the reason of cancellation and the driver name.

### Acceptance Criteria:
- The **Trip ID** must be valid and correspond to a **scheduled** trip.
- The driver must provide a **Cancellation Reason**.
- The system will update the trip status to "canceled" only if the driver is allowed to cancel the trip.

### Exception Handling:
- If the **Trip ID** does not exist or is invalid, the system shall notify the driver of the error.
- If no **Cancellation Reason** is provided, the system will prompt the driver to provide one before sending the request.

### Business Rules:
- **Passenger Notification**: The system must send a notification to the admin, informing him of the trip cancellation request.
- **Cancellation Reason**: A reason must be provided for each cancellation, and they should be logged for review.


## View Past Trips - Passengers count and Total Money Made

### Description:
The system shall allow the driver to view details of past trips, including the total count of the passengers who were on the trip and the total money made from the trip.

### Inputs:
- **Driver ID**: The unique identifier for the driver requesting past trip information.

### Outputs:
- **Past Trip Details**: The system will display a list of past trips, including:
    - **Passenger Total count**: The count of all passengers from each trip.
    - **Total Money Made**: The total revenue earned by the driver from the trip.

### Acceptance Criteria:
- The system must display all **past trips** associated with the **Driver ID** that occured before **X days**.
- The **Passenger total number** for each trip must be shown.
- The **Total Money Made** from each trip must be displayed.

### Exception Handling:
- If there are no past trips for the driver, the system shall display a message indicating that no trips are available.
- If the **Driver ID** is invalid, the system shall return an error indicating that the driver does not exist.

### Business Rules:
- **Total Money Made** should include all earnings from the trip, including any fees and charges, and should be retrieved from the trip's booking data.
- **Sorting**: Allow the driver to sort past trips relative to their date or their total passenger count.


## View for Driver Profile

### Description:
The system shall allow the driver to view their profile, which include personal and vehicle details, as well as financial information. These details are displayed in a read-only format and cannot be edited by the driver.

### Inputs:
- **Driver ID**: The unique identifier for the driver requesting to view their profile settings.

### Outputs:
- **Driver Profile Details**: The system will display the following details the driver:
    - **Driver ID**
    - **Driver Name**
    - **Driver Photo (if available)**
    - **Driver's License Number**
    - **Driver's License Issue Date**
    - **Car Details**
    - **Documents**
    - **Phone Number**
    - **Total to Be Paid**

### Acceptance Criteria:
- The system must display all **profile details** related to the driver.
- The **Driver ID** must be validated to ensure that the correct driver's information is shown.
- All fields must be displayed in a **read-only** mode, meaning the driver cannot modify any of the displayed details.

### Exception Handling:
- If the **Driver ID** is invalid, the system shall return an error indicating that the driver does not exist or their details cannot be retrieved.
- If any field (e.g., photo, license details, or car details) is unavailable, the system shall display a placeholder message such as “Not available.”

### Business Rules:
- **Read-Only Access**: Drivers cannot edit any of the details shown in their profile. If updates are necessary, they must contact the admin.
- **Accurate Financial Information**: The **Total to Be Paid** field should reflect the most recent balance.
- **Driver Information Updates**: Any updates to a driver's profile, such as license renewal or car changes, must be handled by the admin and will not be allowed from the driver’s side.