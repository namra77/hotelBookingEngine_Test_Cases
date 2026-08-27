# Hotel Booking Engine — Test Cases

Manual QA testing documentation for the [Hotel Booking Engine](https://github.com/namra77/hotelBookingEngine) project — covering functional, regression, and smoke testing across login, booking, payment, and role-based access modules.

## What's in this repository

- **Test cases** — designed and executed across core modules (authentication, room booking, payment, admin/customer role access)
- **API testing** — manual validation of REST endpoints, request/response payloads, HTTP status codes, and data accuracy
- **Bug reports** — documented defects with clear reproduction steps, expected vs. actual results, and severity ratings
- **SQL validation queries** — used to verify backend data integrity in MySQL after key transactions (e.g. bookings, cancellations, payments)
- **RTM (Requirements Traceability Matrix)** — maps test cases back to requirements to ensure full coverage across the STLC

## Modules Covered

- User Registration & Login (Authentication)
- Room Availability & Search
- Booking Creation & Cancellation
- Payment Processing
- Role-Based Access Control (Admin / Manager / Guest)

## Testing Approach

- **Functional Testing** — verifying each feature works as expected against requirements
- **Regression Testing** — ensuring new changes don't break existing functionality
- **Smoke Testing** — quick checks on critical paths after each build
- **Black Box Testing** — testing based on inputs/outputs without inspecting internal code

## How to Use This Repository

1. Browse the test case files to see coverage by module
2. Refer to the bug/defect reports for known issues, their severity, and reproduction steps
3. SQL scripts can be run against a MySQL instance connected to the Hotel Booking Engine backend to independently verify data integrity

## Related Repository

This test suite covers the backend built here: [hotelBookingEngine](https://github.com/namra77/hotelBookingEngine) (Java, Spring Boot, MySQL)

## Author

Namra Mahmood — [GitHub](https://github.com/namra77)
