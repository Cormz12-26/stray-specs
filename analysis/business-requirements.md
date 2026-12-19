# Business Requirements

TITLE: Development of a/an Android-based app that lets you find, visit, and care for City Strays using React Native, Supabase, Google Maps SDK for the general public
TEAM: CritterCare

## Requirements

```
# Requirements Determination
## User Requirements
1. The users can create an account through Google Sign-In, sign in, and sign out securely.
2. The app will allow administrators to manage user accounts and roles, with elevated-role changes restricted to system administrators.
3. The users can browse and filter approved stray-animal profiles in map or list views on Android and the public web experience.
4. The users can submit a stray-animal profile for the pilot city using supported animal types and required record fields, with profile submission limited to signed-in contributors.
5. The users can submit structured sightings and basic care updates for existing profiles as signed-in contributors.
6. The users can report a profile that is inaccurate, unsafe, duplicated, or outdated.
7. The app will let moderators review and manage submissions before publication and administrators manage pilot settings and listing lifecycle.
8. The app will protect contributor and animal-location privacy and support account and data deletion requests.
9. The app will display a clearly labeled community-sponsor message on its public directory surfaces.
---
-1. The app will maintain consistent visual patterns across its Android and web experiences.
-2. The app will define additional performance and availability targets after the pilot's technical needs are known.
-3. The app will provide navigation help and additional language support if pilot users need them.
-4. The app may later add payments, donations, chat, social feeds, gamification, live animal tracking, or complex volunteer scheduling.
-5. The app may later expand to additional cities or add rescue dispatch and veterinary services after separate validation and authorization.
-6. Any future data sharing will require separate privacy review and any legally required consent.
-7. The system will validate identities and enforce access controls in trusted services, and keep service credentials out of client apps and logs.
## Functional Requirements
1. Authentication: The system shall allow the users to create accounts through Google Sign-In, sign in, and sign out securely.
2. Account and Role Management: The system shall allow the users to use accounts, allow administrators to view, edit, deactivate, and assign permitted roles to accounts, default new accounts to the contributor role, let system administrators manage technical access and recovery and grant or revoke elevated roles, and prevent users from promoting themselves.
3. Public Directory: The system shall allow the users to browse and filter approved profiles in map or list views on Android and the public web, including guests without signing in, and show a safe public-area location, last-reviewed date, privacy and contact information, concise locally approved nonmedical care guidance, and the approved urgent-welfare contact without promising animal availability, rescue, or veterinary diagnosis; private addresses, den locations, and exact sensitive coordinates shall not be public.
4. Profile Submission: The system shall allow the users to submit a profile containing the animal type, observation date, short description, and proposed public-area location, with an optional photo, for signed-in contributors only; contributors can edit their own pending submissions.
5. Sighting and Care Updates: The system shall allow the users to submit the approved structured sighting and basic care updates without collecting route history, background location, map-view history, or a public per-user activity feed.
6. Safety and Accuracy Reports: The system shall allow the users to flag a profile as inaccurate, unsafe, duplicated, or outdated, including guests without signing in.
7. Profile Moderation: The system shall allow the users to submit records to a review workflow where moderators can review, approve, correct, hide, and archive profiles and location changes, keep unreviewed submissions unpublished, verify submissions against the pilot's approved definition of a stray, and let administrators manage pilot settings and listing lifecycle; contributors cannot approve public records.
8. Privacy and Deletion: The system shall allow the users to request account and personal-data access or deletion and authorized administrators to process requests under the approved retention schedule and publish the privacy notice, while collecting precise coordinates only when needed for approved operations and restricting them to authorized access.
8. Aggregate Reporting: The system shall allow the users to view listing and moderation counts only as thresholded aggregates for administrators under a threshold set before sharing, without individual-level user trails, and shall not sell or resell personal, contributor, or location data in the MVP.
9. Sponsor Message: The system shall allow the users to view a clearly labeled sponsor message configured by administrators on public directory surfaces without targeting it using personal or precise location data.
```