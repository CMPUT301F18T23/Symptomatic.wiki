## Symptomatic Release Plan

Overview: 

* The strategy is to implement riskier tasks earlier, such as adding geo locations, and mapping photos to body locations. 
  - These riskier tasks can be implemented as soon as we implement a problem list that we can add records to. Thus, we should get these simple tasks out of the way quickly. 
  - More comprehensive/time consuming tasks can be divided into teams of 2 or 3 members
  - Internal timelines should be created for each task depending on the number of members assigned to that task and the tasks complexity. 
* Tasks that rely heavily on the completion of other tasks, such as searching for problems or records near a body-location, can be implemented later on (part 5) once we have successfully completed the relied upon task.
* Must have a working prototype with about half of the requirements implemented for part 4. There must be some server connectivity at this point. 
* In order to release a proper prototype for part 4 we must ensure that we implement the main tasks that connect patients with their care providers (such as "add patients"). This ensures potential use from our prototype. 
* Project part 5 contains additional objectives, such as _preparing a product promotional video._
  - We must keep this in mind when planning out our time management. 
* We must prioritize time for testing prior to releases. Testing should be done early to ensure that we finish on schedule. 
* ** The release plan is subject to change based on user requirements and task complexity. 


*******


# **Release 1 (project part 4) (20/11/18):**

Deliverables/Goals: 
- Must have server connectivity for this release.
  - Syncing and saving user data.
  - User login functions.
- Develop the separate user functions needed for patients and care providers. 
- ** Get small tasks out of the way early to start developing and testing more complex tasks.
  - Have to be able to add records to problems in order to start testing photo addition/geo-location.
- Get photo functionality fully incorporated in this release 
  - Making photos consistent 
  - Adding photos to records 
  - Slideshow mode saved for part 5
- Implement adding body location to photos with cutout doll 
- If all goes well, start implementing geolocation before this release deadline.
- *** Must make time for integration and functional testing throughout 

Delegation of tasks:
- Note: More comprehensive/time consuming tasks are comprised of 2 members.
- Nick:
  - User login and creating accounts
  - User records functionality
  - User problem functionality 
- Ryan: 
  - Server connectivity (saving and syncing data)
  - Adding body location to records 
- Helen:
  - Photo functionality such as making photos consistent and adding photos to records. 
- Ahzam:
  - User problems functionality
  - Care provider functionality 
- Aaron:
  - Server connectivity (saving and syncing data)
  - Adding body location to records 
- Amy: 
  -  Photo functionality such as making photos consistent and adding photos to records. 


**_Use Cases and the User Stories that they cover for this release:_**
- [ ] --> Incomplete Task
- [X] --> Completed Task

Note: The Use cases are listed in terms of priority: High priority use cases at the top, low priority at the bottom. (besides testing)

- [X] Login--Ryan & Nick
- [X] CreateAccount--Ryan & Nick
  - [X] US 03.01.01
  - [X] US 03.01.02
  - [X] US 03.01.03
- [X] AddProblem--Nick
  - [X] US 01.01.01
  - [X] US 01.01.02
  - [X] US 01.01.03
- [X] EditOrDeleteProblem--Nick
  - [X] US 01.03.01
  - [X] US 01.04.01
  - [X] US 08.01.01
- [X] ViewProblemList--Nick
  - [X] US 01.02.01 
- [X] PatientAddsRecord--Nick & Amy & Helen
  - [X] US 01.05.01
  - [X] US 02.02.01
  - [X] US 02.05.01
  - [X] US 02.06.01
  - [X] US 02.08.01
  - [X] US 09.01.02
  - [X] US 11.05.01
  - [X] US 11.06.01
  - [X] US 11.07.01
  - [X] US 11.09.01
- [X] SaveDate--Ryan & Aaron
- [X] SyncData--Ryan & Aaron
  - [X] US 08.01.01
- [X] CheckConnectivity--Ryan & Aaron
- [X] AddPhotoToRecord--Amy & Helen
  - [X] US 09.03.01
- [X] ViewRecordsOfProblems--Nick
  - [X] US 02.01.01
- [X] ViewPatients--Ahzam
  - [X] US 06.01.01
  - [X] US 07.01.01
- [X] AddPatient--Ahzam
  - [X] US 07.01.01
  - [X] US 03.06.01
- [X] ViewPatientProblems--Ahzam
  - [X] US 07.01.02
- [X] Integration testing--Entire group 
  - This will be a continuous process throughout the development. 
- [X] Functional testing--Entire group 
  - This will be a continuous process throughout the development. 


*******
# **Release 2 (project part 5) (3/12/18):**



Deliverables/Goals: 
- Incomplete tasks have been pushed forward from project part 4.
- Finish any possible underlying issues from project part 4.
- Finish photo functionality. 
- Finish geolocation functionality.
- Finish  Search functions. 
- Finish small tasks that were not key to project part 4 functionality.
  - Such as caregiver commenting on patient record. 
- Prepare product promotional view. 
- Prepare product demonstration. 
- If all is completed, work on "Wow Factor" functions.
- *** Must make time for integration and functional testing throughout.

Delegation of tasks:
- Note: More comprehensive/time consuming tasks are comprised of 2 members.
- Nick:
  - Geolocation and map functionality.
- Ryan: 
  - Slideshow mode.
  - Viewing user profiles.

- Helen:
  - Search functionality.
- Ahzam:
  - Geolocation and map functionality.
- Aaron:
  - User contact info.
  - Care provider adds comment.
  - Deleting/editing problems.  
- Amy: 
  - Search functionality.

**_Use Cases and the User Stories that they cover for this release:_**

Note: The Use cases are listed in terms of priority: High priority use cases at the top, low priority at the bottom. (besides testing)

- [X] PatientAddsRecord--Nick & Amy & Helen
  - [X] US 02.04.01
  - [X] US 09.01.02
- [X] EditOrDeleteRecord--Nick & Amy & Helen
  - [X] US 08.01.01
- [X] ViewPhotos--Amy & Helen
  - [X] 09.02.01
- [X] AddFrontBodyLocationToRecord--Ryan & Aaron 
  - [X] US 11.01.01
  - [X] US 11.02.01
  - [X] US 11.04.01
  - [X] US 11.05.01
  - [X] US 11.06.01
  - [X] US 11.07.01
- [X] AddBackBodyLocationToRecord--Ryan & Aaron 
  - [X] US 11.01.01
  - [X] US 11.02.01
  - [X] US 11.04.01
  - [X] US 11.05.01
  - [X] US 11.06.01
  - [X] US 11.07.01
- [X] AddGeolocationToRecord--Nick 
  - [X] US 02.03.01
- [X] ViewGeolocation--Nick & Ahzam
  - [X] US 10.01.01
  - [X] US 10.02.01
- [X] ViewMap--Nick & Ahzam
  - [X] US 10.03.01
- [X] ViewProfile--Nick & Ahzam
  - [X] US 03.03.01
- [X] CareProviderAddsComment--Ahzam
  - [X] US 07.01.03
- [X] EditContactInfo--Nick
  - [X] US 03.02.01
- [X] SlideShowMode--Amy & Helen
  - [X] US 02.10.01
- [X] Login--Ahzam & Ryan
  - [X] US 03.04.01
  - [X] US 03.05.01
  - [X] US 03.07.01
- [X] ViewQRCode--Ahzam
  - [X] US 03.06.01
  - [X] US 03.07.01
- [X] Integration testing--Entire group 
  - This will be a continuous process throughout the development. 
- [X] Functional testing--Entire group  
  - This will be a continuous process throughout the development. 



*******

- [X] Wow Factors: 
   - [X] Paper Doll view for body parts