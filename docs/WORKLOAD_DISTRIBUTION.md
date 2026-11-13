# Safari Booking System - team workload

**Course: SE1020 Object Oriented Programming**

The six components follow the Safari Booking System workload. Java class counts do not measure effort: booking rules and transactions are complex even though that module has fewer classes. Each component includes a business flow, Java code, relevant UI, documentation, and tests.

| Component | Main module | Additional features in this website |
|---|---|---|---|
| 01 | Users and customers | Administrator accounts, login/logout, passwords, session protection, customer profile and shared administrator website identity. |
| 02 | Safaris and packages | Destinations, catalogue seed, package cards and public search/filter. |
| 03 | Bookings and reservations | Availability, date/guest changes, cancellation, booking dashboard, quick booking, pickup place and saved cost breakdown. |
| 04 | Guides and vehicles | Guide schedules, vehicle availability, registration number and private owner CRUD, driver assignment and real `resources.txt` file CRUD. |
| 05 | Payments and receipts | Cash collection, campus-only card demo, personal payment history, recorded payment dates, cost summaries, receipt view and text file reports. |
| 06 | Reviews and feedback | Customer/administrator feedback, authenticated identity, contact inbox, immediate publication, staff replies, deletion and clearly labeled fictional examples. |

The [project map](SYSTEM_MAP.md) lists the Java and UI paths for each component. Shared files such as `src/components/admin/managers.tsx`, `src/components/client/forms.tsx`, `src/components/client/BookingWizard.tsx`, `src/components/client/cards.tsx` and `src/components/client/sections.tsx` contain multiple responsibilities. Edit only the relevant function and have affected component owners review changes.

Cross-module review should check session/booking ownership, schedule conflicts, booking/payment state, and catalogue/review presentation. Security configuration, database schema, responsive navigation and CI need additional review.

The project uses H2 SQL for most records and actual file read/write for guides; SQL snapshot reports are secondary exports. This distinction is reflected in the module guides and viva examples.

The table assigns component ownership for development, testing, documentation, and demonstration preparation. Cross-module changes should be reviewed by affected contributors.
