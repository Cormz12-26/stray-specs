# Use Case Model

TITLE: Development of a/an Android-based app that lets you find, visit, and care for City Strays using React Native, Supabase, Google Maps SDK for the general public
TEAM: CritterCare

## Diagram

```
# Use case diagram
## Use cases
A. Authenticate account
    a. Create account
    b. Sign in
    c. Sign out
    d. Show authentication error
B. Manage accounts and roles
    e. Edit or deactivate account
    f. Assign account role
    g. Recover technical access
C. Browse directory
    h. Filter listings
    i. View profile
D. Submit stray profile
    j. Attach optional photo
E. Submit sighting or care update
F. Report profile
G. Moderate submissions
    k. Review submission
    l. Approve or correct submission
    m. Hide or archive listing
H. Manage privacy requests and reports
    n. Request account or data action
    o. Process privacy request
    p. View aggregate report
I. View sponsor message

## Actors
1. Guest
2. Contributor
3. Moderator
4. Administrator
5. System Administrator
6. Google Sign-In Service

## Generalizations

## Communications
1 -> {A, C, F, I}
2 -> {A, C, D, E, F, H, I}
3 -> G
4 -> B
5 -> B
A <- 6
G <- 4
H <- {4, 5}
I <- 4

## Relationships
a <- A
b <- A
c <- A
d <- A
e <- B
f <- B
g <- B
h <- C
i <- C
j <- D
G -> k
l <- G
m <- G
n <- H
o <- H
p <- H

## Specifications
A:
- pre-condition: The user can open the account screen.
- post-condition: The account session reflects the selected authentication action.
- exception: If Google Sign-In does not validate the account, then show an authentication error on the account screen.
B:
- pre-condition: An authorized administrator is signed in.
- post-condition: The permitted account or role change is saved.
- exception: If the administrator attempts an unauthorized role change, then show an access error on the account-management screen.
C:
- pre-condition: The public directory is available.
- post-condition: The user sees approved profiles and their safe public information.
- exception: If no profile matches the selected filter, then show an empty result on the directory screen.
D:
- pre-condition: A contributor is signed in and the pilot accepts submissions.
- post-condition: The new profile is stored for moderator review and is not public.
- exception: If a required field is invalid, then show the field error on the submission form.
E:
- pre-condition: A contributor is signed in and the profile is available.
- post-condition: The structured sighting or care update is attached to the profile.
- exception: If the update contains unsupported information, then show a validation error on the update form.
F:
- pre-condition: The user can view the profile being reported.
- post-condition: The report is available for moderator review.
- exception: If the profile is no longer available, then show a report-submission error on the report form.
G:
- pre-condition: A moderator is signed in and a submission is awaiting review.
- post-condition: The profile has the resulting review status and only approved information is public.
- exception: If the submission changes while it is being reviewed, then show the current submission on the moderation queue.
H:
- pre-condition: The user can identify the account or data concerned, or an administrator is authorized to view aggregate reports.
- post-condition: The request is processed under the approved retention schedule or the permitted aggregate report is displayed.
- exception: If the user's identity cannot be verified for a data request, then show a verification error without disclosing the data.
I:
- pre-condition: A sponsor message is configured and a public directory surface is open.
- post-condition: The clearly labeled sponsor message is displayed without personal or precise-location targeting.
- exception: If no sponsor message is configured, then omit the sponsor message from the public directory surface.

## Basic flow
A:
1. The user selects account creation or sign-in. -> The system opens Google Sign-In.
2. The user selects a Google account. -> The system validates the account and creates a contributor session.
3. The contributor selects sign-out. -> The system ends the session.
B:
1. The administrator opens account management. -> The system shows accounts and roles the administrator may manage.
2. The administrator edits an account or assigns a permitted role. -> The system checks the administrator's permissions.
3. The system administrator changes an elevated role or restores technical access when authorized. -> The system saves the permitted change.
C:
1. The user opens the directory. -> The system shows approved profiles in a map or list.
2. The user filters or selects a profile. -> The system shows matching profiles or the selected profile's safe location, last-reviewed date, care guidance, and contact information.
D:
1. The contributor opens the profile form. -> The system shows the supported fields for the pilot.
2. The contributor enters the animal type, observation date, description, and proposed public-area location. -> The system validates the fields.
3. The contributor adds an optional photo and submits the form. -> The system stores the profile as pending review.
E:
1. The contributor opens an approved profile. -> The system shows available update fields.
2. The contributor submits a structured sighting or care update. -> The system associates the update with the profile.
F:
1. The user selects the report action on a profile. -> The system shows report reasons.
2. The user selects an inaccuracy, safety, duplicate, or outdated reason and submits it. -> The system sends the report to moderator review.
G:
1. The moderator opens the moderation queue. -> The system shows pending submissions and location changes.
2. The moderator reviews a submission against the pilot's approved criteria. -> The system shows the record and review actions.
3. The moderator approves, corrects, hides, or archives the record. -> The system saves the resulting status and publishes only approved information.
H:
1. The user opens the privacy area and requests account or personal-data access or deletion. -> The system records the request for authorized processing.
2. The authorized administrator verifies the request and applies the retention schedule. -> The system processes the request without exposing unrelated data.
3. The administrator opens aggregate reporting. -> The system displays only thresholded listing and moderation counts.
I:
1. The user opens a public directory surface. -> The system displays the configured, clearly labeled sponsor message without personal or precise-location targeting.
```
```