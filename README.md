# Agile-LifeLink

## Project Description
A web application that connects blood donors with people who need blood.

## Team Members
- Dnyaneshwari Ghorpade (Team Leader): Creates repository, donor registration
- Sayali Ghule: Admin (approve and delete donors)
- Kashish Kadam: User login (username, password, email)
- Komal Kewat: Search donors by blood group and city
- Aishwarya Harde: Report of available blood groups

## Tools Used
- GitHub
- Agile Board
- Markdown

## Branching Strategy
- feature-DonorRegistration: People who want to donate blood register
- feature-UserLogin: Username, password and email
- feature-SearchDonor: Search donors by blood group and city
- feature-Admin: Approves donors and deletes a donor
- feature-Report: Available blood groups

## Branching Strategy

-feature-Admin: Approves donors and delete a donor

-feature-SearchDonor: Search Donor by blood group & city

-feature-Report: Available Blood Group

-feature-UserLogin: UserName,Password,Email

-feature-DonorRegistration: people register who wants to give blood donation


## Stakeholder Identification 

| Stakeholder | Role and Resposibility |
|---|---|
| Donor | Registers as a blood donor and keeps own details and availability updated. |
| Blood Seeker | Searches for donors by blood group and city and contacts them. |
| Admin | Approves genuine donors and removes fake or duplicate entries. |
| Product Owner | Decides features and priorities of the product backlog. |
| Tester | Checks that each feature works as per its acceptance criteria. |


## User Stories - LifeLink

- US-1 :
       As a donor, I want to register with my blood group and city, so that people in need can find me.
- US-2 :
       As a donor, I want to log in securely, so that my details stay protected.
- US-3 :
       As a blood seeker, I want to search donors by blood group and city, so that I can find a donor quickly.
- US-4 :
       As a blood seeker, I want to view contact details of approved donors, so that I can reach them in an emergency.
- US-5 :
       As a donor, I want to update my availability status, so that I am contacted only when I can donate.
- US-6 :
       As an admin, I want to approve donor registrations, so that only genuine donors are shown.
- US-7 :
       As an admin, I want to delete fake or duplicate donors, so that the data stays reliable.
- US-8 :
       As an admin, I want to view a report of available blood groups, so that I know which blood groups are available.


## Acceptance Criteria ( Given - When - Then )


- US-1 : Donor Registration
- Given : the donor is on the registration page.
- When : valid details are entered.
- Then : a new donor account is created with status Pending.
- US-2 : Donor Login
- Given : the donor has a registered account.
- When : correct email and password are entered.
- Then : the donor is logged in successfully.
- US-3 : Search Blood Donors
- Given : the seeker is on the home page.
- When : blood group and city are selected and Search is clicked.
- Then : a list of matching approved donors is displayed.
- US-4 : View Donor Contact Details
- Given : the seeker has searched for donors.
- When : the seeker opens a donor from the results.
- Then : the donor's name, phone and city are displayed.
- US-5 : Update Donor Availability
- Given : the donor is logged in.
- When : the donor changes status to Not Available.
- Then : the donor no longer appears in search results.
- US-6 : Approve Donor Registration
- Given : a donor has registered and is Pending.
- When : the admin clicks Approve.
- Then : the donor status changes to Approved.
- US-7 : Delete Fake or Duplicate Record
- Given : the admin is logged in.
- When : the admin deletes a donor record.
- Then : the donor is removed from the system.
- US-8 : View Blood Availability Report
- Given : the admin is logged in.
- When : the admin opens the report page.
- Then : the available blood groups are displayed with donor counts.


## Definition of Ready (DoR)

- Clear description is available.
- Acceptance criteria are defined.
- Business value is confirmed.
- Dependencies are identified.
- Estimated by the team.


## Definition of Done (DoD)

- Code is completed and reviewed.
- Acceptance criteria are satisfied.
- Unit testing is completed.
- No critical bugs remain.
- Documentation is updated.
- Feature is deployed to test environment.
