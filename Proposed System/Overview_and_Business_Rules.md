# Overview and Business Rules

The proposed system is a Python application with an SQLite database that runs on the gym’s computer and works offline. Staff register members, record payments and attendance, and view reports; trainers manage workout plans. The system follows these business rules

- 3- and 6-month plans include a meal plan (the entitlement is recorded).
- Late fee: 50 ETB when 2 days late, plus 50 ETB for each further day until paid (50 × (days late − 1), for days late ≥ 2).
- A unique member ID is generated at registration; lost IDs are reissued and recorded.
- A trainer is assigned randomly from active trainers; the administrator can change it.
- Bank and mobile payments need a reference number and the receipt screenshot attached.
- Payments are never deleted; wrong payments are voided with a reason.