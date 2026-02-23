# Registration Requirements

## Registration Process
The system supports a registration process for creating accounts **regardless of whether it is automatic (self-registration) or manual (admin-created).**

### Client Registration Data
A Client account must include:
- **Full name**
- **Email**
- **Password**
- **Gender**
- **Nationality status** (Syrian or Foreigner)
- **Identification document**
  - **National ID** (for Syrians) **or**
  - **Passport** (for foreigners)
- **City of residence**
- **Date of birth**

#### Validation Rules
- Email address **shall** be unique across all accounts.
- Password **shall** meet security requirements.
- National ID / Passport number **shall** be unique per passenger account.
- Date of birth MUST be a valid date in the past.


### Driver Registration Data
A driver account includes **all Client registration data**, plus:
- **Driver license number**
- **Vehicle license number**

#### Validation Rules
- Email address **shall** be unique across all accounts.
- Password **shall** meet security requirements.
- National ID / Passport number **shall** be unique per passenger account.
- Date of birth **shall** be a valid date in the past.
- Driver license number **shall** be unique per passenger account.

> Note: Driver accounts is created by the admin rather than by himself, but the required registration data remains the same.

> Note: The Driver password is not as secured as we think since it is created by us.

## Admin Account Creation

### Description
Admin accounts SHALL NOT be registered.

The initial Super Admin account SHALL be created during system deployment by the system owner or development team.

Additional Admin accounts MAY be created by an existing Super Admin through the admin dashboard.

### Validation Rules
- Admin email MUST be unique.
- Only a Super Admin SHALL be permitted to create additional Admin accounts.
