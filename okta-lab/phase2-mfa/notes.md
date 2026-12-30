# Phase 2: MFA and the Sign-In Policy

## What I built
- `LAB-MFA-Enrollment`: requires lab users to set up Okta Verify
- `LAB-IT-App-Policy`: allows IT Support with two factors at every sign-in
- The catch-all rule in that policy is set to Denied

![Enrollment policy](04-enrollment-policy.png)
![App policy rules](05-app-policy-rules.png)

## How I proved it
- Jordan was made to set up Okta Verify at first sign-in

## What broke
Nothing broke

## Known lab shortcuts
- I cleared the phishing-resistant requirement so an Okta Verify push would work. A production environment would keep the phising-resistant requirement enabled
  to maintain security and mitigate identity compromises. 

## Why it matters
The enrollment policy decides which sign-in methods a user has to set up, for example Okta Verify. The app sign-in policy decides who can open a specific app and what they have to prove each time. 
MFA set up doesn't get you in on its own.
