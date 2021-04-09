## Part 3

### Yash
- Created the forum activities (View/post questions and replies)
- Worked on fetching + deserializing trials
- Helped setup code to use emulator during testing
- Worked on UML Class diagram

### Nibras
- Debugged a major issue where Firestore was found to be asynchronous and found a solution using callbacks to ensure data is retrieved and used correctly 
- Generated unique ID for each user to be stored across persistent runs of the app on a device
- Connected several activities and onClickListeners together
- Added all owner functionality/visibility (only owners see publish/unpublish/end/start; closed experiments don't allow further trials)
- Added search results filter (unpublished only visible to owners) and owner username displaying
- Added reusable confirmation fragment 

### Terence
- Create Initial Screen Display and the search result display.
- Create search by keyword function to search related experiments in the Database 
- Helped with the Screen Display design for Sign-Up Screen
- Create the Mock Up and re-work the Story Board Sequence (Adjust the feedback)
- Generally change the screen display design to be consistent with Story Board and Mock Up

### Natasha
- User class
- ContactInfo class
- UserDAL class
- [US 04.01.01 Owners and experimenters can create a profile with a unique username and their desired contact information.](https://github.com/CMPUT301W21T27/betterTrialBook/issues/16)
- [US 04.02.01 Owners and experimenters can edit the contact information in their profile.](https://github.com/CMPUT301W21T27/betterTrialBook/issues/17)
- [US 04.03.01 Owners and experimenters can retrieve and view the profile of a presented username.](https://github.com/CMPUT301W21T27/betterTrialBook/issues/18)
- Create unit tests for User class
- Create UI tests for for ProfileView and Signup Activities
- Added a firebase emulator for ProfileView and Signup UI tests

### Chris
- Created the Firestore
- Worked on creating and publishing an experiment onto the Firestore
- Wrote the UI tests for creating and publishing an experiment
- Worked on unpublishing experiments from the Firestore

### Shasta
- Worked on creating and publishing an experiment (Experiment class, ExperimentInfo class, )
- Worked on adding trials to an experiment (CustomTrialList, Trial class and subclasses)
- Wrote unit tests for experiment classes and trial classes
- Created wiki pages for Part 3 deliverables


## Part 4

### Yash
- Created the QR Scanner activity
- Allow users to generate a QR code for a given trial, stored in Firebase
- Allow users to add new trials to experiment after scanning a QR Code

### Nibras
- Added experimenter subscription feature and automatic display of subscribed experiments
- Added owner blacklist feature and real-time updates
- Feedback Incorporated: Display all published experiments by default for a user
- Feedback Incorporated: Add an edit/delete feature for owned experiments
- Ensured all classes and non-override functions were fully commented and formatted for proper Javadoc generation

### Terence
- Create Statistic class for statistic information calculation
- Create Test Unit related to the statistic information calculation
- Add functionality and layout for the Histogram
- Add functionality and layout for the Line Graph 
- Updated User Interface Mock-Up (Current Version :2)

### Natasha
- General De-bugging
- Updated Signup, ProfileView, ExperimentAdd UI tests 
- Created ViewExperimenterProfile and Stats UI tests
- Touched up the UI to fit on any screen size and to be rotation compatible (landscape mode)
- Created Warning fragment for experiments that require geolocations
- Updated Story Board Sequence (Current Version: 3)

### Chris
- Added the functionality for the app to find your location, as well as selecting different geolocations if the user wants to.
- Helped work on storing the locations of markers on the map.
- Created the UI tests for geolocation.
- Changed the display of the app, such as the font of the words, the coloring for the app, and the background for the app.

### Shasta
- Worked on polishing and adapting Trial classes to correctly fit the requirements
- Added the functionality to select a geolocation for a trial, enforcing it if the experiment requires it
- Added option to view all geolocations for trials of an experiment
- Unit tests for geolocation and updated the previous ones for Trials
- Updated documentation and comments for various classes
- Updated parts of the wiki for part 4 deliverables
- Updated the UML to reflect new changes to the project design

