# Add room/location detail to Subject registration (#1)

## Issue Description & Requirements

As it is implemented by most scheduling applications and also very convenient from a university student's point of view, the subject registration in the app should include a room or location option. Although a placeholder for this field existed in the data model, it was not being utilized or exposed to the user.

Before implementing this fix, the user journey of checking where a class takes place was inconvenient. When looking at the home screen, students could only see the subject's name. To find the specific building or room number, they would have to rely on external notes, physical paper schedules, or switch to a different application.

![Screenshot of the old AddSubjectDialog without the room field](https://i.imgur.com/0jGcktx.jpeg)

The main benefit of our solution will be that Driftly does not force you to memorize your class locations or use secondary apps. In fact, our new version makes it possible to simply input the room during creation and see it directly on the subject card later on, as you can see in the screenshots below.

![Screenshot of the new AddSubjectDialog with the room field](https://i.imgur.com/xjb0BQe.jpeg)

## Changes to the source code files
To resolve this issue, changes were required across all layers of the application's architecture:


* Database & Core: In SubjectDatabase.kt, the database version was incremented to 4. The DatabaseModule.kt was configured to use .fallbackToDestructiveMigration() to ensure the schema is properly recreated for the new version. Both SubjectDao.kt and SubjectRepositoryImpl.kt were updated to handle the persistence and retrieval of the room string.

* ViewModel: In HomeViewModel.kt, a new state for the room and a corresponding onRoomChange function were added. The addSubject and updateSubject methods were modified to ensure the room value is passed to the repository.

* User Interface: The strings.xml file received a new "Room" string resource for internationalization. The AddSubjectDialog.kt and EditSubjectDialog.kt were updated to include an OutlinedTextField for the room. Finally, SubjectCardStyles.kt (covering both CardStyleA and CardStyleB) was modified to conditionally display the room name if the field is not empty.


## Design of the fix

The design follows a standard MVVM (Model-View-ViewModel) flow to ensure data integrity and a reactive UI. The SubjectEntity holds the room data, which is managed as a state in the HomeViewModel. When the user types in the dialog, the ViewModel updates this state, and upon clicking "Save", the data is persisted via Room.

![UML Class Diagram](https://uml.planttext.com/plantuml/png/fLN1ZjCm4BtxAqOzjR0j5qvL5NQtMKGFHMY3k28tcQO6nuvifqk1_NScQTBQJIgjs1mIQ-RPxtdcsRcrZXjN5PAnagS_UOumMcg347F7H_270JsfvDP2Kcr-OEeUb1Fk08l5SH15BQX-teB8vh1IpelOuxGv9Cu8bNiPetNHXJyqyMVMV8HoQBOynOupvZfaKHQDQvFZCuElSEBXgpBZ3Zjyg_4652-m4t0JofduUeBzruNPS8k1e3qQAxIQm_jJS3e5wmpHvWSQdy9RBkM6AlrLnqZvAdLYZskH4v8M67Uypru_ObrmeU0TF6AfhN3Q7BhEz2frXWJw_hy0zRjVX3FDgYYbHpNj-aqjctlj6zZM5uCMbMls3UDFki19QBWwz4tWqrfd679yFqfTLzGAYGcjWH-bVbeSjKS37hkEqEgHCCiTLpcEZsdVEZpBkh9TTnGLSy0mTwUfiU1IvtHcbhgWmjMYeyX3FcJ2lH3QmfRSP2y29UuWqLv00s-SK7V13a_X-q5JVkPxaJUz2vksv19LnasI6aH5l0aQsfBuFS3SMcNroZk3P5sUpJTq-eBRW7atoMmM3ISlN3sjokdVg6_vAt1zvgmD7xhNIteBzHnIImicihur-XZV4tMsDuSD668systIo6rxvjLdA1Lsc36b7O8H-Sw1tlQjns9XIyaF5jmEmU4l1rkZ2nZLnsu46wHZsQJQfZUNqemH1TGhCtPBG_f1_GC0)

The logic ensures that the "Room" field remains optional. If a user leaves it blank, the UI automatically adjusts to hide the label, maintaining the clean aesthetic of the original design. The use of destructive migration was a strategic choice for this stage of development to simplify the schema update process while adding new persistent fields.

## Submit the fix
After the solution was successfully implemented, it was tested on my physical Android device to verify data persistence and UI responsiveness across different card styles. The pull request [#37](https://github.com/DP-Hridayan/Driftly/pull/37) was published to the project's GitHub repository.