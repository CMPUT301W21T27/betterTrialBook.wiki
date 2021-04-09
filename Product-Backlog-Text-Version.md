# Backlog

Total Story Points Completed: 61 / 61



This is a text version of all the user stories relating to the product. Alternatively, there is a [Product Backlog Project Board](https://github.com/CMPUT301W21T27/betterTrialBook/projects/1). It is a visual compilation of issues/story points that are relevant for the application. 

Each issue has a descriptive title, an issue number, a rationale, an amount of story points (1 to 5, increasing labour), a risk (High, Medium, Low) and a status. These issues are sorted into related categories, and then further sorted within those categories in descending order of risk. There are a total of 61 story points.



### Experiment

US 01.01.01
Owners can publish an experiment with a description, a region, and a minimum number of trials.

Rationale: Without being able to publish experiments, there will be nothing to add trials to. The purpose is to act as a point where experimenters can register trials related to a certain problem (described in the experiment description), as well as view the collective results of all the trials. Publishing an experiment will need to be done first before being able to add trials to the experiment, as well as viewing the experiment.

Story Points: 3

Risk: High

Status: Completed

US 01.02.01
Owners can unpublish an experiment.

Rationale: In case a mistake is made when publishing the experiment, the user should be able to unpublish it so they can publish the proper experiment. This will be related to publishing experiments.

Story Points: 1

Risk: Medium

Status: Completed

US 01.03.01
Owners can end an experiment. This leaves the results available and public but does not allow new results to be added.

Rationale: If the owner does not want more trials to be added, whether this is because they only want data from a certain time frame or otherwise, they need to be able to prevent users from adding trial results. However, the experiment results should still be viewable so that the information gathered from the experiment can be shared. This will be related to adding trials to experiments.

Story Points: 2

Risk: Medium

Status: Completed

US 01.04.01
Owners and experimenters can subscribe to an experiment to bookmark it for easy access.

Rationale: Allowing users to subscribe to an experiment makes it easier for the user to find the experiment again and view or add any new trial results. This will then allow the user to access the experiment through a bookmark. Any user will be able to add trials to an experiment, though, subscriptions are just for an individual user's convenience.

Story Points: 3

Risk: Low

Status: Completed

US 01.05.01
Experimenters can execute trials for an experiment and upload them to the experiment when they have an internet connection.

Rationale: This is how data will be collected for experiments and is important for producing results. Being able to execute trials and upload them separately in the case of being offline is important for encouraging experimenters to record trials no matter where they are or what sort of internet connection they have. Once they are back online, their results can then be uploaded. This is connected to publishing experiments since there needs to be an existing experiment for the experimenter to add trials to.

Story Points: 4

Risk: High

Status: Completed

US 01.08.01
Owners can add users to a blacklist for their experiment, hiding and ignoring their trials for the experiment.

Rationale: In case there are clear indications of bad results such as experimenters maliciously faking data, it is necessary to be able to remove those data entries so that the entire experiment's results are not ruined. This is related to adding trials to an experiment, as it allows the owner to monitor those added entries.

Story Points: 3

Risk: Low

Status: Completed

US 01.09.01
Owners and experimenters can observe statistics (quartiles, median, mean, stdev) about current trials of an experiment.

Rationale: In cases where there are a lot of trials added to an experiment, it will be difficult to get an idea of the overall results of an experiment simply scrolling through those results. Thus, computing statistics for each experiment based on its respective trials will allow users to view details about results quickly and easily. This is related to adding trials to an experiment as each time a new trial is added, these statistics must be recomputed.

Story Points: 2

Risk: Medium

Status: Completed

US 01.06.01
Owners and experimenters can see histograms of the results of trials of an experiment.

Rationale: In cases where there are a lot of trials added to an experiment, it will be difficult to get an idea of the overall results of an experiment simply scrolling through those results. Thus, computing statistics for each experiment based on its respective trials will allow users to view general results quickly and easily. This is related to adding trials to an experiment as each time a new trial is added, these statistics must be recomputed.

Story Points: 4

Risk: Medium

Status: Completed

US 01.07.01
Owners and experimenters can see plots of the results of trials of an experiment over time.

Rationale: In cases where there are a lot of trials added to an experiment, it will be difficult to get an idea of the results over time of an experiment simply scrolling through those results. Thus, computing statistics for each experiment based on its respective trials will allow users to view the results over time quickly and easily, providing insight into how results have changed as time has passed. This is related to adding trials to an experiment as each time a new trial is added, these statistics must be recomputed.

Story Points: 4

Risk: Medium

Status: Completed


### Questions

US 02.01.01
Experimenters can post questions about an experiment.

Rationale: This is important for allowing experimenters to ask for clarifications regarding the experiment, thus ensuring that the results are properly modeling what the owner wanted to find out. These questions can be answered and are thus related to the functionality of answering questions.

Story Points: 3

Risk: Medium

Status: Completed

US 02.02.01
Experimenters and owners can reply to questions about an experiment.

Rationale: This allows users to make clarifications on the experiment so that the results are as accurate as possible for the data being researched. This is related to asking questions, as users can only answer a question if it is first asked.

Story Points: 3

Risk: Medium

Status: Completed

US 02.03.01
Experimenters and owners can browse questions and replies about an experiment.

Rationale: To prevent a large number of repeat questions, if users can browse other questions and replies, there is a chance they can find the answer to the question they are looking for. This will encourage a less crowded and more focused question and answer forum where users can quickly and efficiently find any clarifications they need regarding the experiment. This is related to posting and replying to experiments as all of those questions and answers must be displayed together for an experiment.

Story Points: 3

Risk: Medium

Status: Completed

### QR Codes

US 03.01.01
Experimenters can generate printable QR codes for themselves for a specific experiment's trial result (ex. PASS for a subscribed binomial trial).

Rationale: Generating printable QR codes will allow all users to efficiently obtain QR codes that can be used for other functionalities, like scanning QR codes.

Story Points: 2

Risk: Low

Status: Completed

US 03.02.01
Experimenters can scan QR codes to indicate success or failure, or increment counts for a specific experiment's trials.

Rationale: Scanning a QR code will eliminate the need to search through the app to find the proper experiment to add trials to, making the trial adding process easier and more efficient. This is related to generating QR codes, as these codes need to be linked to the correct experiment.

Story Points: 2

Risk: Low

Status: Completed

US 03.03.01
Experimenters can register an arbitrary bar code (such as one off of their favourite book) to indicate a specific type of result for a trial.

Rationale: This is a convenient solution for those who do not have access to a printer for printing off QR codes. This is related to scanning QR codes, as these bar codes will be scanned to indicate a certain result for a trial.

Story Points: 4

Risk: Low

Status: Completed







### User profile

US 04.01.01
Owners and experimenters can create a profile with a unique username and their desired contact information.

Rationale: Tracking a profile for a user will allow others to see who contributes to their experiments, as well as providing a way to contact them if they have any questions about their results. 

Story Points: 3

Risk: Low

Status: Completed

US 04.02.01
Owners and experimenters can edit the contact information in their profile.

Rationale: In case there are any mistakes in entering contact information, or the contact information changes, the user has the ability to edit their details to provide accurate information for anyone looking at their profile. This is related to creating a user profile, simply providing editing functionality to that.

Story Points: 2

Risk: Low

Status: Completed

US 04.03.01
Owners and experimenters can retrieve and view the profile of a presented username.

Rationale: If there are any questions or concerns about results in an experiment, the owner can select from the list of users that added trials to an experiment and view their contact details, allowing them to contact them about their concerns. This can lead to any confusion being solved as well as better experiment results. This is linked to creating a profile and can only be done for users that have profiles.

Story Points: 2

Risk: Low

Status: Completed

### Searching

US 05.01.01
Experimenters can specify a keyword and search for all experiments containing that keyword that are available.

Rationale: Searching allows users to find experiments that are related to topics that interest them in a quick and efficient manner. This will reduce the chances of certain experiments going unanswered because no one scrolled far enough to find them in the main list. This is related to publishing and unpublishing an experiment, as the list being searched must reflect those changes.

Story Points: 2

Risk: Medium

Status: Completed

US 05.02.01
Experimenters can see the description, owner username, and status of each result returned by a search.

Rationale: These details will provide more information to users browsing the list of experiments, making it easier for users to find the kinds of experiments they would like to take part in. This is related to publishing and unpublishing an experiment, as the list being searched must reflect those changes.

Story Points: 2

Risk: Low

Status: Completed



### Location

US 06.01.01
Owners can specify whether a Geo-location is required for trials of their experiment.

Rationale: This allows certain people to perform more location-based experiments, while also leaving the freedom for people to publish more open experiments that do not have anything to do with location. This is related to publishing an experiment and should take place during that phase.

Story Points: 1

Risk: Medium

Status: Completed

US 06.02.01
Experimenters can add Geo-locations to trials for experiments.

Rationale: This allows the results of the trials to be associated with certain locations as the owner desires. This is related to adding trials to an experiment and should be done at the same time.

Story Points: 1

Risk: Medium

Status: Completed

US 06.03.01
Experimenters will be warned about experiments requiring geo-locations submitted for their trials.

Rationale: This reduces the chance of experimenters performing trials for experiments that require geo-locations when they do not want to provide that information. This is related to adding trials to an experiment and should be done at the same time.

Story Points: 1

Risk: Medium

Status: Completed

US 06.04.01
Experimenters can see a map of geo-locations of each trial (that has a geo-location) for each experiment.

Rationale: Being able to see a map of geo-locations allows users to easily identify where trials are taking place. This can give some insight into the results, depending on where the majority of the geo-locations are. This is related to viewing an experiment and should be accessed from the experiment page.

Story Points: 4

Risk: Medium

Status: Completed
