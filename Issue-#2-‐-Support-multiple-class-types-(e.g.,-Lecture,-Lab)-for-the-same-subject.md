# **Support multiple class types (Lecture vs. Lab) (#2)**

## Issue Description & Requirements

As it is required by most university academic systems and also very convenient from an information systems student's point of view, the application should include a way to separate different components of the same subject, such as theoretical lectures and practical labs.

Before implementing this fix, the user journey of tracking attendance was inaccurate and frustrating. The application assumed each subject was a single, indivisible entity. If a student needed to track absences for a practical class separately from a theoretical one, they were forced to combine them into a unified subject, which resulted in a merged and unrealistic attendance percentage.

![Image 1 - Screenshot of the old AddSubjectDialog forcing a single entity without type selection](https://i.imgur.com/xjb0BQe.jpeg)

The main benefit of our solution is that the app no longer forces users to mix their attendance records. In fact, our new version makes it possible to select the specific class type directly during registration. This generates independent blocks for the same subject, separating the attendance mathematics perfectly, as you can see in the screenshots below.

![Image 2 - Screenshot of the new AddSubjectDialog showing the Class Type selection chips/radio buttons](https://i.imgur.com/Bv5wMr2.jpeg)

## Changes to the source code files

To resolve this issue, the following changes were made across the application's layers:

* Database & Core: In SubjectEntity.kt, a new classType: String? = null attribute was added. To handle this schema change without losing user data, the version in SubjectDatabase.kt was incremented to 5, and a specific MIGRATION_4_5 was implemented in Migrations.kt to add the new column.

* Data Access Layer: SubjectDao.kt and SubjectRepository.kt were updated to include classType in queries. This allows the system to distinguish between subjects with the same name but different types (e.g., "Mathematics" - Theoretical vs. "Mathematics" - Practical).

* ViewModel: In HomeViewModel.kt, the UI state and logic were updated to handle the selection and saving of the classType.

* User Interface: AddSubjectDialog.kt and EditSubjectDialog.kt now include selection chips for choosing between "Theory" and "Practical". SubjectCard.kt was updated to display this type alongside the subject name for clear visual distinction.

## Design of the fix

The design elegantly reuses the existing architecture. By including classType as part of the unique identification of a subject in the business logic (and updating isSubjectExists to check for both name and type), the system naturally supports separate attendance tracking for different components of the same course without requiring changes to the core attendance calculation logic.

![Image 4 - UML Object/State Diagram showing the creation flow resulting in distinct database IDs](https://uml.planttext.com/plantuml/png/fLJ1Zjem4BtdAqPKQW0jLU5Mj4BR9R12gb1BbbvA3oOPY4kmKzjP5bNzzuxja2PTAbLgE636RzwyUJFXJXkcJ7dC0ttWec2A7K5dB9KdBlQmOxd6nirH2fbaIXxnnPMIfKWJgGGg6BvjiXbc47u4GCyzImvxXvpANAhRsuWPjcKQ9nDuDH_QZyT9bQAwWddddk1d41XkSeIut7x3nC1K8JDS2fZdyWJTY6l31SKlkR28T2y8GbXhqhSGHMdWWOGKWPVNQSIxwqMl0qp3Ub79hZ1LiJ64qraSRiJZkK3wyPYXLEVGfJY6uJyaVLGiCJnXUIDlPFiAuOFSywIjxZFBUUeRV4rOqchFBjEZMpgvhehEdia7tHNiY3TWgB3lwrE9wjnCU42QcZqjyGJlIoC7YyWXxNaHULdEsU4OVBl1b_vN60mcbuxzbuiuUXZ3DEV90SAOFM4O-A2zzfnqlq9TvcJCKXgOsvq8gYkBybNSM34bS5mc2MfT2ncDeRQmhMNajOp-JulTeTqExBHwJLrrqQlIwdLROQ5Gep1-Q6HbRAtMbu7MG1U6hlO3qq3Xl1fJT0-jvM_DU2QCEezfhM6u4OF1HYnfoDJdBBwic7VGCRNClCuo-WjBtQyZ-hDxknb24fFY-yo0tDMxvTUIvJGh3PfOmMuXNV0TzFj9phIs1Vfzu1fIiXeLkVKcGBBUCbQyMscCF5hY5wK1PayeuCHD1YR3tqMWG_exDmHOIShTLykjgQvjb4fkCM4bcKyGcramhg2xT6-96xZLL0h-lSIce3iwsZ_ANm00)

When a user creates "CES" with the type "Lecture", Room assigns it a unique Primary Key (e.g., id = 1). If the user then creates "CES" with the type "Lab", it receives a new Primary Key (e.g., id = 2). Because the AttendanceEntity links records using the subjectId foreign key, the attendance markings and percentage calculations are naturally isolated for each component. The ViewModel handles the state seamlessly, ensuring the UI remains reactive.

## Submit the fix

After the solution was successfully implemented, it was tested on an Android device to confirm that marking an absence in a theoretical class did not affect the attendance percentage of its practical counterpart. The pull request [#40](https://github.com/DP-Hridayan/Driftly/pull/40) was published to the project's GitHub repository.