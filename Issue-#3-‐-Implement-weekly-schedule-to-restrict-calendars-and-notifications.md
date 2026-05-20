## Issue Description & Requirements

As it is expected from a robust attendance manager and also very convenient from a user's point of view, the application should include a schedule validation to prevent marking errors and notification fatigue.

Before implementing this fix, the user journey was inconvenient as the calendar allowed users to mark attendance in random days, even if no classes were held, which frequently led to incorrect data entry. Furthermore, the background service responsible for reminders (AttendanceReminderWorker) triggered notifications every single day, including weekends, causing unnecessary notification spam and user annoyance.

[Image 1 - Screenshot of the old app](https://i.imgur.com/FqVtRy4.gif)


The main benefit of our solution is that the app no longer allows invalid inputs in the calendar or spams the user on days off. In fact, our new version makes it possible to define the specific days of the week during the subject creation, optimizing both the calendar interactions and the background notification workers, as you can see in the screenshots below.

<img src="https://i.imgur.com/bNY6THI.gif" width="400">


## Changes to the source code files
To resolve this issue, the implementation was divided into three main components:

* Model: In SubjectEntity.kt, a new val daysOfWeek: String? = null property was added to store the weekly schedule (e.g., "2,4,6" for Monday, Wednesday, and Friday). The database schema was updated to version 6 to accommodate this change.

* ViewModel & Validation: In CalendarViewModel.kt, the logic responsible for processing calendar clicks was updated. It now retrieves the daysOfWeek string and validates if the selected date corresponds to a class day using java.util.Calendar. If the date is invalid, the attendance marking is blocked, and an informational message is shown to the user.

* Background Worker: The AttendanceReminderWorker.kt class was refactored. Before constructing a notification, the doWork() method now queries the repository to check if the current day matches any of the registered subjects' schedules. If no classes are found for the current day (e.g., Saturday), the worker returns Result.success() immediately, silently aborting the notification process.

## Design of the fix

The design of this fix relies on a sequence of checks that ensure the application's behavior is consistent with the user's defined schedule. By introducing a constraint in both the UI (calendar clicks) and the background logic (notification worker), we effectively eliminate the two main sources of user dissatisfaction.

![Image 3 - UML Sequence Diagram showing the validation flow for calendar clicks and notification triggering](https://uml.planttext.com/plantuml/png/TLNlRzCm4Ftkl-AKBqkaBcBZnuU98aOPg89IjAwh44B89DVMgsjNjjCj8FvtpdRIDjtuKYNEktTtxzwvRwtZnbLhoUnAg0qtV0tMrHBfruZYwCk8FupGMhx0YVYDSFRo6MEySDh0rA9X17AY41kk72G3Bb6Lt4mAWwWWdGwp1BY5wV1ftAt0-v4kKGRKxQYBcbI_xh1mrxZHLb32Eg3er9zqePVEUK9Lu16QFZn6pxHPZRYYbWoaazewNCSwPwF_qww5Aj7uK3GH71wx0L-q4tDHS2Uqcg2hDW4PJXdhzw5j70PI52kuvLAK0GpzFcDUK3XzGtB1HKHOe4yS28EGOhx8UzG_4TGP8n11RqS4fLoEkyeEbbmjCBLHjs7P2u4z6gl_clcnYQsd8gKPHL9yeoQHBD0rWh-hX-MU96CjvhJDTqsT6GKD_4evuMf8gIexdiyGL_talFUYzoh965EQqXcnM3hGSvyN3fg-eBUp7BvoOp7sw3JSyItFAoTatef5gFCSFgA3zvVVVeu__9nTNNtgoW5zECi8zpo7mH99MJ67axCJ41Q4Wk_9UTA3v8N_UPNyOCGAlZ0oiYHIdvY0NyOt9BKjbbXM4aie9BUMogg95o3A5IP3Ld2xIKx5rHQLooTBVN-ZkNKfcQ29tN4bMU288mjJle3tmcuaLHw2O1rNZA4aATgAE6ozLazMqXYRYAeD4RfqxzKua9YoXRMZcrH5GQcEMvfkWlpqd8wuMOLXP5udLcB7DUJXTxnOBOmctU7GxiTcdWNsk2IKeTJ-CSreuNOAqsspe1qyC6QpKwm9EpRefPIDwUoO6asxtjpb-YoiUzrnvvl6YNfBW2O9D5RXKaBZTkiTwNGqL3lXd18F5UrGoEZVqWCVUfcNt0xyY6wQo9Ojvwg6F-rhlb-GlD3ASQ5i6f9byFV8aqUCVPAgmZ2qlJ91VEhMalCUNrI7eqbzEdnmqH8nRcz4xzpE9AC97vKmvtGS6BfBlPDz8aWm9slWlpJTYMe16wE3sxoH3cOwYvU8hQJBRJGaZVB0QQqDtb8W_Hlz0m00)

The logic is designed to be lightweight. The AttendanceReminderWorker performs a single query to the database, and the calendar validation is executed locally in the ViewModel, ensuring no performance degradation. The use of a simple string format ("2,4,6") for the days of the week avoids the overhead of complex database converters, keeping the architecture simple and maintainable as requested by the project scope.

## Submit the fix

After the solution was successfully implemented, it was tested on an Android device by attempting to mark attendance on weekends and verifying that no notifications were fired on those days. The pull request [#3](https://github.com/DP-Hridayan/Driftly/pull/42) was published to the project's GitHub repository.