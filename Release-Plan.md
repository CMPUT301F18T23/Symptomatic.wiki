## Symptomatic Release Plan

Notes: 
* Must have a working prototype with about half of the requirements implemented for part 4. There must be some server connectivity at this point. 
* In order to release a proper prototype for part 4 we must ensure that we implement the main tasks that connect patients with their care providers (such as "add patients")
* A possible strategy is to implement riskier tasks earlier, such as adding geo locations, and mapping photos to body locations. 
  - These riskier tasks can be implemented as soon as we implement a problem list that we can add records to. Thus, we should get these simple tasks out of the way quickly. 
  - More comprehensive/time consuming tasks can be divided into teams of 2 or 3 members
  - Internal timelines should be created for each task depending on the number of members assigned to that task and the tasks complexity. 
* Tasks that rely heavily on the completion of other tasks, such as searching for problems or records near a body-location, can be implemented later on (part 5) once we have successfully completed the relied upon task.
* Project part 5 contains additional objectives, such as _preparing a product promotional video._
  - We must keep this in mind when planning out our time management. 
* We must prioritize time for testing prior to releases. Testing should be done early to ensure that we finish on schedule. 
* ** The release plan is subject to change based on user requirements and task complexity. 


*******


_Use Cases and the User Stories that they cover:_
- [ ] --> Incomplete Task
- [X] --> Completed Task

**Release 1 (project part 4) (20/11/18):**

- [ ] CreateAccount
  - [ ] US 03.01.01
  - [ ] US 03.01.01
  - [ ] US 03.01.03
- [ ] Login
- [ ] AddProblem
  - [ ] US 01.01.01
  - [ ] US 01.01.02
  - [ ] US 01.01.03
- [ ] ViewProblemList
  - [ ] US 01.02.01 
- [ ] PatientAddsRecord 
  - [ ] US 02.02.01
  - [ ] US 02.03.01
  - [ ] US 02.04.01
  - [ ] US 02.05.01
  - [ ] US 02.06.01
  - [ ] US 02.08.01
  - [ ] US 02.08.01
  - [ ] US 09.01.01
  - [ ] US 09.01.02
- [ ] SaveDate
- [ ] SyncData
- [ ] CheckConnectivity
- [ ] MakePhotoConsistent
 - [ ] US 02.09.01
- [ ] AddPhotoToRecord
- [ ] ViewPhotos
- [ ] ViewRecordsOfProblems 
  - [ ] US 02.01.01
- [ ] ViewGeolocation
  - [ ] US 10.01.01
- [ ] ViewPatients
  - [ ] US 06.01.01
  - [ ] US 07.01.01
- [ ] AddPatient
  - [ ] US 07.01.01
- [ ] ViewPatientProblems
- [ ] AddBodyLocationToRecord


*******
**Release 2 (project part 5) (3/12/18):**
- [ ] PatientSearchesRecordsOrProblems
- [ ] CareProviderSearchesRecordsOrProblems
- [ ] SearchByKeyword
  - [ ] US 04.01.01
- [ ] SearchByGeoLocation
  - [ ] US 04.02.01
- [ ] SearchByBodyLocation
  - [ ] US 04.02.01
- [ ] EditContactInfo
  - [ ] US 03.02.01
- [ ] EditProblem
  - [ ] US 01.03.01
- [ ] DeleteProblem
  - [ ] US 01.04.01
- [ ] SlideShowMode
  - [ ] US 02.10.01
- [ ] ViewProfile
  - [ ] US 03.03.01
- [ ] CareProviderAddsComment
  - [ ] US 07.01.01
- [ ] ViewMap