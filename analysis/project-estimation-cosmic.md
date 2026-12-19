# Project Estimation (COSMIC)

TITLE: Development of a/an Android-based app that lets you find, visit, and care for City Strays using React Native, Supabase, Google Maps SDK for the general public
TEAM: CritterCare

## Estimate

```
# Project Estimation (Target)
Stray

## Data List
Data Group
User accounts and roles
Stray profiles
Sighting and care updates
Profile reports
Privacy requests
Care guidance
Sponsor messages

## Process List
Process,Functional Process,Layer,Trigger,User
A. Authenticate account,,,,
  A. Authenticate account: a. Create account,Create account,Back-end,The contributor selects a Google account to create an account.,Contributor
  A. Authenticate account: b. Sign in,Sign in,Back-end,The contributor selects a Google account to sign in.,Contributor
  A. Authenticate account: c. Sign out,Sign out,Front-end (Android),The contributor selects sign-out.,Contributor
  A. Authenticate account: d. Show authentication error,Show authentication error,Front-end (Android),Google Sign-In does not validate the account.,Google Sign-In Service; Contributor
B. Manage accounts and roles,Open account management,Back-end,The administrator opens account management.,Administrator
  B. Manage accounts and roles: e. Edit or deactivate account,Edit or deactivate account,Back-end,The administrator submits an account edit or deactivation.,Administrator
  B. Manage accounts and roles: f. Assign account role,Assign account role,Back-end,"An administrator assigns a permitted role, or a system administrator assigns an elevated role.",Administrator; System Administrator
  B. Manage accounts and roles: g. Recover technical access,Recover technical access,Back-end,The system administrator requests technical-access recovery.,System Administrator
C. Browse directory,Browse directory,,The guest or contributor opens the public directory.,Guest; Contributor
  C. Browse directory: h. Filter listings,Filter listings,,The guest or contributor applies a directory filter.,Guest; Contributor
  C. Browse directory: i. View profile,View profile,,The guest or contributor selects a profile.,Guest; Contributor
D. Submit stray profile,Submit stray profile,Back-end,The contributor submits a new stray profile.,Contributor
  D. Submit stray profile: j. Attach optional photo,Attach optional photo,Back-end,The contributor attaches an optional photo to a profile.,Contributor
E. Submit sighting or care update,Submit sighting or care update,Back-end,The contributor submits a structured sighting or care update for a profile.,Contributor
F. Report profile,Report profile,Back-end,"A guest or contributor submits an inaccuracy, safety, duplicate, or outdated-profile report.",Guest; Contributor
G. Moderate submissions,Open moderation queue,Front-end (Web),The moderator opens the moderation queue.,Moderator; Administrator
  G. Moderate submissions: k. Review submission,Review submission,Front-end (Web),The moderator selects a pending submission for review.,Moderator
  G. Moderate submissions: l. Approve or correct submission,Approve or correct submission,Back-end,The moderator submits an approval or correction.,Moderator
  G. Moderate submissions: m. Hide or archive listing,Hide or archive listing,Back-end,The moderator submits a hide or archive action.,Moderator
H. Manage privacy requests and reports,,,,
  H. Manage privacy requests and reports: n. Request account or data action,Request account or data action,,The user submits an account or personal-data access or deletion request.,Guest; Contributor
  H. Manage privacy requests and reports: o. Process privacy request,Process privacy request,Back-end,The authorized administrator verifies and processes a privacy request.,Administrator; System Administrator
  H. Manage privacy requests and reports: p. View aggregate report,View aggregate report,Back-end,The administrator requests thresholded listing and moderation counts.,Administrator
I. View sponsor message,View sponsor message,,The guest opens a public directory surface.,Guest

## Movement List
Process,Functional Process,Movement,Data Group
  A. Authenticate account: a. Create account,Create account,Entry,User accounts and roles
  A. Authenticate account: a. Create account,Create account,Write,User accounts and roles
  A. Authenticate account: a. Create account,Create account,Exit,User accounts and roles
  A. Authenticate account: b. Sign in,Sign in,Entry,User accounts and roles
  A. Authenticate account: b. Sign in,Sign in,Read,User accounts and roles
  A. Authenticate account: b. Sign in,Sign in,Exit,User accounts and roles
  A. Authenticate account: c. Sign out,Sign out,Entry,User accounts and roles
  A. Authenticate account: c. Sign out,Sign out,Exit,User accounts and roles
  A. Authenticate account: d. Show authentication error,Show authentication error,Entry,User accounts and roles
  A. Authenticate account: d. Show authentication error,Show authentication error,Exit,User accounts and roles
B. Manage accounts and roles,Open account management,Entry,User accounts and roles
B. Manage accounts and roles,Open account management,Read,User accounts and roles
B. Manage accounts and roles,Open account management,Exit,User accounts and roles
  B. Manage accounts and roles: e. Edit or deactivate account,Edit or deactivate account,Entry,User accounts and roles
  B. Manage accounts and roles: e. Edit or deactivate account,Edit or deactivate account,Read,User accounts and roles
  B. Manage accounts and roles: e. Edit or deactivate account,Edit or deactivate account,Write,User accounts and roles
  B. Manage accounts and roles: f. Assign account role,Assign account role,Entry,User accounts and roles
  B. Manage accounts and roles: f. Assign account role,Assign account role,Read,User accounts and roles
  B. Manage accounts and roles: f. Assign account role,Assign account role,Write,User accounts and roles
  B. Manage accounts and roles: g. Recover technical access,Recover technical access,Entry,User accounts and roles
  B. Manage accounts and roles: g. Recover technical access,Recover technical access,Read,User accounts and roles
  B. Manage accounts and roles: g. Recover technical access,Recover technical access,Write,User accounts and roles
C. Browse directory,Browse directory,Entry,Stray profiles
C. Browse directory,Browse directory,Read,Stray profiles
C. Browse directory,Browse directory,Read,Care guidance
C. Browse directory,Browse directory,Exit,Stray profiles
C. Browse directory,Browse directory,Exit,Care guidance
  C. Browse directory: h. Filter listings,Filter listings,Entry,Stray profiles
  C. Browse directory: h. Filter listings,Filter listings,Read,Stray profiles
  C. Browse directory: h. Filter listings,Filter listings,Exit,Stray profiles
  C. Browse directory: i. View profile,View profile,Entry,Stray profiles
  C. Browse directory: i. View profile,View profile,Read,Stray profiles
  C. Browse directory: i. View profile,View profile,Read,Care guidance
  C. Browse directory: i. View profile,View profile,Exit,Stray profiles
  C. Browse directory: i. View profile,View profile,Exit,Care guidance
D. Submit stray profile,Submit stray profile,Entry,Stray profiles
D. Submit stray profile,Submit stray profile,Write,Stray profiles
  D. Submit stray profile: j. Attach optional photo,Attach optional photo,Entry,Stray profiles
  D. Submit stray profile: j. Attach optional photo,Attach optional photo,Write,Stray profiles
E. Submit sighting or care update,Submit sighting or care update,Entry,Sighting and care updates
E. Submit sighting or care update,Submit sighting or care update,Read,Stray profiles
E. Submit sighting or care update,Submit sighting or care update,Write,Sighting and care updates
F. Report profile,Report profile,Entry,Profile reports
F. Report profile,Report profile,Read,Stray profiles
F. Report profile,Report profile,Write,Profile reports
G. Moderate submissions,Open moderation queue,Entry,Stray profiles
G. Moderate submissions,Open moderation queue,Read,Stray profiles
G. Moderate submissions,Open moderation queue,Exit,Stray profiles
  G. Moderate submissions: k. Review submission,Review submission,Entry,Stray profiles
  G. Moderate submissions: k. Review submission,Review submission,Read,Stray profiles
  G. Moderate submissions: k. Review submission,Review submission,Exit,Stray profiles
  G. Moderate submissions: l. Approve or correct submission,Approve or correct submission,Entry,Stray profiles
  G. Moderate submissions: l. Approve or correct submission,Approve or correct submission,Read,Stray profiles
  G. Moderate submissions: l. Approve or correct submission,Approve or correct submission,Write,Stray profiles
  G. Moderate submissions: m. Hide or archive listing,Hide or archive listing,Entry,Stray profiles
  G. Moderate submissions: m. Hide or archive listing,Hide or archive listing,Read,Stray profiles
  G. Moderate submissions: m. Hide or archive listing,Hide or archive listing,Write,Stray profiles
  H. Manage privacy requests and reports: n. Request account or data action,Request account or data action,Entry,Privacy requests
  H. Manage privacy requests and reports: n. Request account or data action,Request account or data action,Write,Privacy requests
  H. Manage privacy requests and reports: o. Process privacy request,Process privacy request,Entry,Privacy requests
  H. Manage privacy requests and reports: o. Process privacy request,Process privacy request,Read,Privacy requests
  H. Manage privacy requests and reports: o. Process privacy request,Process privacy request,Read,User accounts and roles
  H. Manage privacy requests and reports: o. Process privacy request,Process privacy request,Write,Privacy requests
  H. Manage privacy requests and reports: o. Process privacy request,Process privacy request,Write,User accounts and roles
  H. Manage privacy requests and reports: p. View aggregate report,View aggregate report,Entry,Profile reports
  H. Manage privacy requests and reports: p. View aggregate report,View aggregate report,Read,Stray profiles
  H. Manage privacy requests and reports: p. View aggregate report,View aggregate report,Read,Profile reports
  H. Manage privacy requests and reports: p. View aggregate report,View aggregate report,Exit,Stray profiles
  H. Manage privacy requests and reports: p. View aggregate report,View aggregate report,Exit,Profile reports
I. View sponsor message,View sponsor message,Entry,Sponsor messages
I. View sponsor message,View sponsor message,Read,Sponsor messages
I. View sponsor message,View sponsor message,Exit,Sponsor messages
```
