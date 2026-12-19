# Project Estimation (IFPUG-FPA)

TITLE: Development of a/an Android-based app that lets you find, visit, and care for City Strays using React Native, Supabase, Google Maps SDK for the general public
TEAM: CritterCare

## Estimate

```
# Project Estimation (Target)
Stray

## Data List
Data Group,Function Code,DET,RET
User accounts and roles,ILF,0,0
Stray profiles,ILF,9,1
Sighting and care updates,ILF,0,0
Profile reports,ILF,1,1
Privacy requests,ILF,2,1
Care guidance,ILF,0,0
Sponsor messages,ILF,2,1

## Process List
Process,Function Code,DET,FTR
A. Authenticate account,EI,0,1
  A. Authenticate account: a. Create account,EI,0,1
  A. Authenticate account: b. Sign in,EI,0,1
  A. Authenticate account: c. Sign out,EI,0,1
  A. Authenticate account: d. Show authentication error,EO,0,0
B. Manage accounts and roles,EI,0,1
  B. Manage accounts and roles: e. Edit or deactivate account,EI,0,1
  B. Manage accounts and roles: f. Assign account role,EI,1,1
  B. Manage accounts and roles: g. Recover technical access,EI,0,1
C. Browse directory,EQ,3,2
  C. Browse directory: h. Filter listings,EQ,0,1
  C. Browse directory: i. View profile,EQ,5,2
D. Submit stray profile,EI,5,1
  D. Submit stray profile: j. Attach optional photo,EI,1,1
E. Submit sighting or care update,EI,0,2
F. Report profile,EI,1,2
G. Moderate submissions,EI,0,3
  G. Moderate submissions: k. Review submission,EQ,0,3
  G. Moderate submissions: l. Approve or correct submission,EI,0,2
  G. Moderate submissions: m. Hide or archive listing,EI,1,1
H. Manage privacy requests and reports,EI,0,4
  H. Manage privacy requests and reports: n. Request account or data action,EI,2,2
  H. Manage privacy requests and reports: o. Process privacy request,EI,0,2
  H. Manage privacy requests and reports: p. View aggregate report,EO,2,2
I. View sponsor message,EQ,2,1
```
