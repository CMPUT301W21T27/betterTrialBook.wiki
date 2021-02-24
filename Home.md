### **Backlog**

*** Format ***
> Story Number: Story

> Rationale: Describe rationale, why is it important and what is the purpose or functionality being discussed. Is it related to other features.

> Story Points / Estimate: How big is this story

> Risk: Rank risk Low, Medium, High. High means it needs to be done, and done right.

> Status: In progress? Done?

> Aside from user story, rationale, story points, and and risk level, should the backlog contain anything else?
You should consider associating tasks or sub tasks to the story.

*** Format ***


### Experiment

US 01.01.01
As an owner, I want to publish an experiment with a description, a region, and a minimum number of trials.

Rationale: Without being able to publish experiments, there will be nothing to add trials to. The purpose is to act as a point where experimenters can register trials related to a certain problem (described in the experiment description), as well as view the collective results of all the trials. Publishing an experiment will be related to adding trials to the published experiment, as well as viewing the experiment.

Story Points: 3

Risk: High

Status: TODO

US 01.02.01
As an owner, I want to unpublish an experiment.

Rationale: In case a mistake is made when publishing the experiment, the user should be able to unpublish it so they can publish the proper experiment. This will be related to publishing experiments.

Story Points: 3

Risk: Medium

Status: TODO

US 01.03.01
As an owner, I want to end an experiment. This leaves the results available and public but does not allow new results to be added.

Rationale: If the owner does not want more trials to be added, whether this is because they only want data from a certain time frame or otherwise, they need to be able to prevent users from adding trial results. However, the experiment results should still be viewable so that the information gathered from the experiment can be shared. This will be related to adding trials to experiments.

Story Points: 2

Risk: Medium

Status: TODO

US 01.04.01
As an owner or experimenter, I want to subscribe to an experiment to participate in it.

Rationale: Allowing users to subscribe to an experiment makes it easier for the user to find the experiment again and view or add any new trial results. This will then allow the user to access the experiment through a bookmark. Any user will be able to add trials to an experiment, though, subscriptions are just for an individual user's convenience.

Story Points: 4

Risk: Low

Status: TODO

US 01.05.01
As an experimenter, I want to be able to execute trials for an experiment and upload them to the experiment.

Rationale: This is how data will be collected for experiments and is important for producing results. This is connected to publishing experiments since there needs to be an existing experiment for the experimenter to add trials to.

Story Points: 4

Risk: High

Status: TODO

US 01.08.01
As an owner, I want to ignore certain experimenters results.

Rationale: In case there are clear indications of bad results such as experimenters maliciously faking data, it is necessary to be able to remove those data entries so that the entire experiment's results are not ruined. This is related to adding trials to an experiment, as it allows the owner to monitor those added entries.

Story Points: 4

Risk: Low

Status: TODO

US 01.09.01
As an owner or experimenter, I want to observe statistics (quartiles, median, mean, stdev) about a current trials.

Rationale: In cases where there are a lot of trials added to an experiment, it will be difficult to get an idea of the overall results of an experiment simply scrolling through those results. Thus, computing statistics for each experiment based on its respective trials will allow users to view details about results quickly and easily. This is related to adding trials to an experiment as each time a new trial is added, these statistics must be recomputed.

Story Points: 5

Risk: Medium

Status: TODO

US 01.06.01
As an owner or experimenter, I want to see histograms of the results of trials.

Rationale: In cases where there are a lot of trials added to an experiment, it will be difficult to get an idea of the overall results of an experiment simply scrolling through those results. Thus, computing statistics for each experiment based on its respective trials will allow users to view general results quickly and easily. This is related to adding trials to an experiment as each time a new trial is added, these statistics must be recomputed.

Story Points: 5

Risk: Medium

Status: TODO

US 01.07.01
As an owner or experimenter, I want to see plots of the results of trials over time.

Rationale: In cases where there are a lot of trials added to an experiment, it will be difficult to get an idea of the results over time of an experiment simply scrolling through those results. Thus, computing statistics for each experiment based on its respective trials will allow users to view the results over time quickly and easily, providing insight into how results have changed as time has passed. This is related to adding trials to an experiment as each time a new trial is added, these statistics must be recomputed.

Story Points: 5

Risk: Medium

Status: TODO


### Questions

US 02.01.01
As an experimenter, I want to ask a question about an experiment.

Rationale: This is important for allowing experimenters to ask for clarifications regarding the experiment, thus ensuring that the results are properly modeling what the owner wanted to find out. These questions can be answered and are thus related to the functionality of answering questions.

Story Points: 4

Risk: Medium

Status: TODO

US 02.02.01
As an experimenter or owner, I want to ask to reply to questions about an experiment.

Rationale: This allows users to make clarifications on the experiment so that the results are as accurate as possible for the data being researched. This is related to asking questions, as users can only answer a question if it is first asked.

Story Points: 4

Risk: Medium

Status: TODO

US 02.03.01
As an experimenter or owner, I want to browse questions and replies about an experiment.

Rationale: To prevent a large number of repeat questions, if users can browse other questions and replies, there is a chance they can find the answer to the question they are looking for. This will encourage a less crowded and more focused question and answer forum where users can quickly and efficiently find any clarifications they need regarding the experiment. This is related to posting and replying to experiments as all of those questions and answers must be displayed together for an experiment.

Story Points: 3

Risk: Medium

Status: TODO

### QR Codes

US 03.01.01
As an experimenter, I want to be able to generate QR codes that I can print for a specific experiment and trial result (for instance PASS for a binomial trial I subscribed to).

Rationale: Generating printable QR codes will allow all users to efficiently obtain QR codes that can be used for other functionalities, like scanning QR codes.

Story Points: 2

Risk: Low

Status: TODO

US 03.02.01
As an experimenter, I want to be able scan QR codes to indicate success or failure, or increment counts for trials I subscribed to.

Rationale: Scanning a QR code will eliminate the need to search through the app to find the proper experiment to add trials to, making the trial adding process easier and more efficient. This is related to generating QR codes, as these codes need to be linked to the correct experiment.

Story Points: 4

Risk: Low

Status: TODO

US 03.03.01
As an experimenter, I want to be able to register an arbitrary bar code (such as one off of your favourite book) to act a specific experiment result for a trial.

Rationale: This is a convenient solution for those who do not have access to a printer for printing off QR codes. This is related to scanning QR codes, as these bar codes will be scanned to indicate a certain result for a trial.

Story Points: 3

Risk: Low

Status: TODO







### User profile

US 04.01.01
As an owner or experimenter, I want a profile with a unique username and my contact information.

Rationale: 

Story Points: 

Risk: 

Status: TODO

US 04.02.01
As an owner or experimenter, I want to edit the contact information in my profile.

Rationale: 

Story Points: 

Risk: 

Status: TODO

US 04.03.01
As an owner or experimenter, I want to retrieve and show the profile of a presented username.

Rationale: 

Story Points: 

Risk: 

Status: TODO

### Searching

US 05.01.01
As an experimenter, I want to specify a keyword, and search for all experiments that are available.

Rationale: 

Story Points: 

Risk: 

Status: TODO

US 05.02.01
As an experimenter, I want search results to show each experiment with its description, owner username, and status.

Rationale: 

Story Points: 

Risk: 

Status: TODO



### Location

US 06.01.01
As an owner, I want to specify a Geo-location is required or not for trials.

Rationale: 

Story Points: 

Risk: 

Status: TODO

US 06.02.01
As an experimenter, I want to add Geo-location to experimental trials that need it.

Rationale: 

Story Points: 

Risk: 

Status: TODO

US 06.03.01
As an experimenter, I want to be warned about geo-location trials.

Rationale: 

Story Points: 

Risk: 

Status: TODO

US 06.04.01
As an experimenter, I want to see a map of geo-locations of a geo-location enabled expirement.

Rationale: 

Story Points: 

Risk: 

Status: TODO
