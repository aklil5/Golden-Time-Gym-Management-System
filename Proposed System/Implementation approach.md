# Implementation Approach

## Selected Development Lifecycle: Incremental Model (with Agile practices)

In the incremental model, the system is not built all at once. It is built in small working parts called **increments**. Each increment is designed, coded, tested and shown to the gym staff before the next one starts. Short demos, a simple task board and quick feedback (Agile practices) keep each increment small and on track.

---

## Why This Lifecycle Was Selected

1. **The requirements are clear and stable.** The SRS already lists 23 functional requirements, 8 non-functional requirements and 9 use cases for one gym. We know what to build, so we do not need a lifecycle made for unclear requirements.

2. **The gym wants easy data entry.** Appendix A says the gym expects "easy tracking and easy data insertion". Screens can only be judged by real users. With increments, the staff try each part early and we can fix problems before the system is finished.

3. **The project follows fixed stages.** SRS 1.8 says the work is done in the stages requirements, design, implementation and testing. Increments fit inside these stages and keep the documents a course project needs.

4. **The risky parts can be done early.** Late-fee calculation, PDF receipts, storing receipt screenshots and backup are the hardest parts. Building them in the first increments removes surprises at the end.

5. **The team and the system are small.** One gym, one computer, a small team. A simple process with light planning is enough. Full Scrum or Spiral would add work without adding value.

6. **The system must be able to grow.** SRS 3.6 plans for later additions (online payment, member portal, class scheduling). Building in separate, tested parts makes later additions easier.

**Why not Waterfall?** Waterfall shows the finished system only at the end. If a screen or rule is wrong, it is found too late and is expensive to fix.

---

## How It Helps the Implementation of the Gym Management System

The system is built in this order. The most important and most risky work comes first.

| Increment | What is built | Requirements | What the gym can use |
|---|---|---|---|
| 1. Members and access | Login with roles, member registration with photo, search, deactivate, lost-ID reissue, trainer records and random trainer assignment | FR-01 to FR-06, FR-17, FR-18 | Members are in the system instead of the books |
| 2. Membership and payments | 1-, 3-, 6-month plans, due dates, member status, due and overdue lists, payments, late fee, PDF receipt, voiding | FR-07 to FR-14 | The paper tick table is replaced |
| 3. Attendance | Check-in by member ID with an overdue warning, attendance history | FR-15, FR-16 | Attendance is tracked for the first time |
| 4. Workout plans | Trainers see assigned members and create and print workout plans | FR-19, FR-20 | Trainer work is recorded |
| 5. Reports and backup | Income, membership, overdue and attendance reports in PDF, backup and restore | FR-21 to FR-23 | Reports and safe data |
| 6. Final testing and hand-over | Performance, usability, security and offline tests, user training, installation | All non-functional requirements | A checked system ready for daily use |

**What this gives the project**

- **Early value.** After Increment 2 the gym already has its most important functions: payments, late fees and receipts.
- **Early feedback.** The staff see a working part after every increment and can ask for changes while they are still cheap.
- **Less risk.** Money rules and backup are built and tested first, not squeezed in at the end.
- **Easier testing.** Each increment is tested on its own. Every requirement (FR-01 to FR-23) is covered by exactly one increment and has a test case.
- **Controlled changes.** If the gym asks for a change, it is added to a later increment and the SRS is updated, so the project does not lose control.
- **A working system at all times.** If time runs short, the finished increments can still be used, and only the last, less important reports are delayed.
