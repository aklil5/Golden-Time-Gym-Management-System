# System Models

The following UML models translate the requirements into a design. Figure placeholders mark where the StarUML diagrams are to be inserted.

## Use Case Diagram

**_Use case descriptions_**

|**Use case**|**Actors**|**Precondition**|**Main flow**|**Alternate flow**|**Post-condition**|
|---|---|---|---|---|---|
|UC-01 Login|Admin, Cashier, Trainer|Account exists|User enters username and password; system verifies and opens the role menu.|Wrong credentials: error, retry.|Session started|
|UC-02 Register Member|Admin; Member|User logged in|Admin fills the form; system validates and checks duplicates; saves, generates ID, assigns trainer (UC-06).|Invalid or missing data: message, retry.|Member saved, ID issued|
|UC-03 Renew Membership|Admin, Cashier|Member exists|Search member; choose plan; system sets new due date and meal-plan entitlement.|Member inactive: reactivate first.|Membership updated|
|UC-04 Record Payment|Cashier; Member|Member exists|Select member; system shows amount and late fee; choose method; add reference and screenshot; save; PDF receipt.|Missing reference for bank/mobile: rejected.|Payment and receipt stored|
|UC-05 Record Attendance|Admin, Cashier; Member|Member has ID|Enter member ID; system checks status and saves the visit.|Overdue: warning shown; unknown ID: error.|Visit saved|
|UC-06 Assign Trainer|Admin|Active trainer exists|System picks a trainer randomly; admin may change it.|No active trainer: left unassigned.|Assignment saved|
|UC-07 Manage Workout Plan|Trainer; Member|Member assigned to trainer|Trainer creates or edits the plan and saves; plan can be printed.|Member not assigned: access denied.|Plan saved|
|UC-08 Generate Reports|Admin, Cashier|Records exist|Choose report and dates; system summarizes; export PDF.|No data: empty-report message.|Report shown or saved|
|UC-09 Manage Users and Backup|Admin|Admin logged in|Create or disable accounts and roles; run backup or restore.|Invalid backup file: rejected.|Accounts or backup updated|