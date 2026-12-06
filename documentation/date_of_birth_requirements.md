# Date of Birth Field Requirements

## 1. Task

A new `dateOfBirth` field will replace the `is_adult` field, as specified in the task. The `is_adult` field is currently absent from the "Register User" request in Postman.

## 2. Field Description

| Attribute | Requirement |
| --- | --- |
| Field name | dateOfBirth |
| Data type | String |
| Format | YYYY-MM-DD |
| Required | Yes |
| Purpose | Store the user's exact date of birth |
| Replaces | Adult-status indicator mentioned in the business requirement |

## 3. Registration Request

**Method:** POST

**Endpoint:** `/auth/register`

**Content-Type:** `application/json`

Example of the updated request body:

```
{
  "email": "newuser@example.com",
  "password": "SecurePass123!",
  "firstName": "New",
  "lastName": "User",
  "phone": "+1-555-000-0000",
  "dateOfBirth": "1999-03-15"
}
```

## 4. Validation Rules

The maximum age of 120 years is proposed and requires business confirmation.

| Validation scenario | Expected API Behavior |
| --- | --- |
| Missing field | Reject request, return 400 Bad Request |
| Empty value | Reject request, return 400 Bad Request |
| Invalid format | Reject request, return 400 Bad Request |
| Invalid calendar date | Reject request, return 400 Bad Request |
| Future date | Reject request, return 400 Bad Request |
| Age exceeds 120 years | Reject request, return 400 Bad Request |
| Under 18 | Clarifications are required from the business side |

## 5. Error Messages

| Validation Scenario | Error Message |
| --- | --- |
| Missing date of birth | Date of birth is required. |
| Empty date of birth | Date of birth cannot be empty. |
| Invalid date format | Invalid date format. Please use YYYY-MM-DD. |
| Invalid calendar date | Invalid date of birth. Please enter a correct date of birth. |
| Future date | Date of birth cannot be in the future. |
| Age exceeds 120 years | Age cannot exceed 120 years. Please enter a valid date of birth. |

## 6. Expected API Behavior

- The registration request must include the required `dateOfBirth` field in `YYYY-MM-DD` format.
- The API must check that the date of birth is provided, is not empty, follows the `YYYY-MM-DD` format, is a valid calendar date, and is not in the future. The user's age must be calculated in completed years based on the registration date and must not exceed 120 years.
- If all registration data is valid, the API must create a new user and return `201 Created`.
- If `dateOfBirth` is missing, empty, incorrectly formatted, invalid, in the future, or indicates an age over 120 years, the API must reject the request and return `400 Bad Request`.
- The API must return the corresponding error message described in Section 5.
- The system must not create a user account if the date of birth fails validation.

## 7. Response Examples

**7.1. Missing field**

HTTP Status: `400 Bad Request`

```
{
  "code": "VALIDATION_ERROR",
  "message": "Date of birth is required."
}
```

**7.2. Empty value**

HTTP Status: `400 Bad Request`

```
{
  "code": "VALIDATION_ERROR",
  "message": "Date of birth cannot be empty."
}
```

**7.3. Invalid format**

HTTP Status: `400 Bad Request`

```
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid date format. Please use YYYY-MM-DD."
}
```

**7.4. Invalid calendar date**

HTTP Status: `400 Bad Request`

```
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid date of birth. Please enter a correct date of birth."
}
```

**7.5. Future date**

HTTP Status: `400 Bad Request`

```
{
  "code": "VALIDATION_ERROR",
  "message": "Date of birth cannot be in the future."
}
```

**7.6. Age exceeds 120 years**

HTTP Status: `400 Bad Request`

```
{
  "code": "VALIDATION_ERROR",
  "message": "Age cannot exceed 120 years. Please enter a valid date of birth."
}
```

**7.7. Under 18**

The expected response depends on business clarification.

## 8. Open Questions

The following points require confirmation from the business:

- Should users be at least 18 years old to register?
- Is 120 years an acceptable maximum age for registration?
