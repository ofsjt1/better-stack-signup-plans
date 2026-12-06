# Better Stack sign up: what the free plan includes, do you need a credit card, and when does $34 a month pay off? (Free vs pay-as-you-go comparison)

Better Stack's free plan costs $0 and includes 10 monitors and heartbeats, checks every 3 minutes with email alerts, one status page, and up to 10 team members. Paid starts at **$34 per responder per month** on monthly billing, or **$29 per responder per month** if you pay for a year, and that is the step where checks drop to 30 seconds and phone/SMS alerting, on-call schedules and SSO appear.

What follows is the full plan comparison, the sign-up flow step by step (including one option most people skip past), and the specific numbers that tell you whether you need to pay at all.

> **Quick pick:** a side project, a first look at the product, or plain uptime checks → **Free, $0**. You need 30-second checks, phone or SMS pages, on-call rotations, private status pages, or SSO → **Pay as you go, $34/responder monthly or $29 annual**. 👉 [Create a free Better Stack account](https://betterstack.com/users/sign-up?ref=b-kaxc)

## The plans, side by side

Two plans carry a public price. Enterprise exists but has no published price; Better Stack shows custom data locations for enterprise accounts and asks you to contact sales, so there is no number to put in a table.

| Plan | Core limits and differences | Price | Billing | Get started |
| --- | --- | --- | --- | --- |
| **Free** | 10 monitors and heartbeats; 3-minute checks with email alerts; 1 status page; up to 10 team members; 3 GB ingested logs per month kept 3 days; 2B ingested metric data points kept 30 days; Slack integration; 2-month incident history | $0 | Monthly, ongoing | [Start free](https://betterstack.com/users/sign-up?ref=b-kaxc) |
| **Pay as you go** | Everything in Free, plus 30-second checks, unlimited phone/SMS/push/webhook alerts, 30 GB logs per month kept 7 days, on-call calendar with scheduling and escalations, Slack-based incident management, AI incident silencing, transaction checks, private and customizable status pages with 1,000 subscribers, reporting and analytics, call routing, SSO and SCIM, RBAC with team-level isolation | $34 per responder/month (monthly billing); $29 per responder/month (annual billing) | Per responder license | [Start with pay as you go](https://betterstack.com/pricing?ref=b-kaxc) |

The billing unit is the part people get wrong. Pay as you go is priced **per responder**, and a responder is a person who gets paged and handles incidents. Team members with telemetry-only access are free and unlimited on the paid plan, so an analyst who only reads dashboards adds nothing to the bill. Free caps the whole workspace at 10 team members.

## What actually happens when you open /users/sign-up

The form lives at `betterstack.com/users/sign-up` and asks for very little. Type your email, tick the box agreeing to the Terms of Service and Privacy Policy, and you are in.

**1. You may be offered an existing team.** If your email domain already has a Better Stack workspace, the page shows: "There's an existing team associated with this domain. Join them by signing up below!" You then either join that team or click "Sign up for a new account instead." Pick the first option if a colleague already set the company up. It puts you in the same workspace with the same monitors and billing, instead of creating a second account that someone has to merge or pay for later. Anyone signing up with a work address should read that line before typing anything.

**2. Sign-in is a magic link, not a password.** The page offers "Send me a magic link," so your first sign-in and every later one arrive as an email link. Nothing to store, nothing to reset. The tradeoff is real: you need access to that inbox each time you log in, and shared team inboxes get awkward.

**3. Two cookie choices come before the form.** Deny, Accept required, or Accept all. Required cookies handle authentication; accepting all also covers personalized ads. Denying or accepting only what is required still lets you create the account.

**4. Onboarding is longer than the sign-up form.** A hands-on review published in October 2026 recorded six onboarding screens after the email link: first name, last name, company, company size, role, and how you heard about Better Stack, followed by use-case, integrations, theme and invite screens. A phone screen asking where you can be called can be skipped with "Continue without a test call." Phone numbers are only needed if you later want call alerts. The same review reported the whole run from signup page to a second saved monitor took about eight minutes of active work, plus a wait for the first email to arrive. Hand-clicking will differ, and Better Stack does not publish a signup time of its own.

**5. The plan screen defaults to the paid plan.** In that same review, the Pay as you go card ($29 per responder) was preselected on load and the button read "Continue with a 60-day money-back guarantee." Clicking the Free card first changed the button to plain "Continue." If you only want the free tier, select Free before you continue.

**6. No payment field on the sign-up form.** Better Stack's sign-up page asks for an email address and agreement to the terms; nothing there requests card details. The October review confirmed no card form appeared after choosing Free, and third-party deal listings state the free plan needs no credit card. Better Stack's own pricing page does not use the phrase "no credit card required," so treat the absence of a card prompt as what it is: nothing is charged at signup, and you can verify the current flow before you commit.

**7. Clean the sample data out.** The review also found a pre-built `google.com` monitor and an open "Sample incident" already sitting in the new dashboard, with the status page pre-filled from that monitor. Delete both before you judge your incident counts or share the status page with anyone.

👉 [Set up your first 10 free monitors](https://betterstack.com/users/sign-up?ref=b-kaxc)

## Where free stops and paid starts

The free tier is not a trial and does not expire, but three limits decide most upgrade questions.

**Check frequency.** Free checks run every 3 minutes. Paid runs every 30 seconds. If a three-minute blind spot is acceptable for a blog or an internal tool, free is fine. For a checkout flow or an API with an SLA, six times the resolution is the whole reason to pay.

**How you get woken up.** Free sends email. Paid adds unlimited phone calls, SMS, push notifications and webhooks, plus on-call calendars with escalation policies. Email alerting fails quietly at 3 a.m.; a phone call does not. This single difference pushes most production teams onto the paid plan.

**How far back you can look.** Free keeps 3 GB of logs per month for 3 days. Paid keeps 30 GB for 7 days. A three-day window means a Friday incident is gone by Monday, which is exactly when you sit down to write the postmortem. Metrics are the same on both plans: 2B ingested data points, 30 days.

Beyond those, paid adds private and customizable status pages with 1,000 subscribers, transaction checks, AI incident silencing, reporting and analytics, call routing, SSO with SCIM, and role-based access with team-level isolation. Free lists one status page but does not state a subscriber allowance.

One caution on the free tier: third-party breakdowns credit it with extras like 100,000 monthly error-tracking exceptions and session replays. Better Stack's own plan card does not list those, so do not choose the plan on that basis without checking inside the account.

## The money: $34 against $29, and the 60-day guarantee

Annual billing saves **$5 per responder per month**, or $60 per responder per year. Three responders on monthly billing cost $102 a month; on annual billing, $87 a month. Better Stack frames the annual discount as roughly two months free, which matches the $34 to $29 drop.

All plans carry a **60-day money-back guarantee**, which matters most if you prepay annually. Sixty days is enough to run a real on-call rotation and find out whether the alerting and status pages fit how your team works, and to get the money back if they do not.

There is no public coupon to hunt for. The verified discount is the annual rate, and stacking a code on top of it is not something Better Stack documents anywhere.

👉 [Check the current per-responder price](https://betterstack.com/pricing?ref=b-kaxc)

## Compliance answers that decide deals

Better Stack states **SOC 2 Type 2** compliance. Data is stored by default in EU regions, in GDPR-compliant DIN ISO/IEC 27001-certified data centers, and a Data Processing Agreement is published. Payment details never touch Better Stack's servers; Stripe processes transactions as a PCI Service Provider Level 1. Data is encrypted at rest with AES-256 and in transit over HTTPS/TLS, and the company runs third-party penetration tests, code reviews, static analysis and dependency scanning, with penetration test reports available to enterprise customers.

**Better Stack is not HIPAA compliant.** That is stated plainly in its FAQ, and it is a hard stop if you handle protected health information. The company invites you to contact them if HIPAA matters to you, but do that before you build a workflow on the platform, not after.

## Questions people ask before signing up

**Does the free plan expire or turn into a paid plan on its own?** No. It is a $0 monthly plan, not a trial with a countdown. What can happen is that the plan screen preselects Pay as you go during onboarding, so choose Free deliberately.

**Can I join my company's existing workspace?** Yes, if your email domain is already associated with a team, the sign-up page offers to add you to it. Otherwise use "Sign up for a new account instead."

**Can I add teammates without paying?** On the paid plan, telemetry-only team members are unlimited and free. Anyone who needs to be paged, take on-call shifts, or manage incidents is a responder and is billed. On free, the workspace stops at 10 members.

**Is the free plan enough for real monitoring?** It is enough to know whether a site is up, within three minutes, with email as the only channel and logs that disappear after three days. That covers personal projects. It does not cover anything where a missed page costs money.

## Which plan to pick

- Only need uptime checks and a public status page, and email is an acceptable alert channel → **Free**. Stay there until a three-minute gap or a 3-day log window actually costs you something.
- Need phone or SMS pages, on-call rotations, 30-second checks, longer log retention, or SSO → **Pay as you go**, annual billing if you are confident you will keep it past two months.
- Handle patient data → neither plan today; talk to Better Stack about HIPAA first.

Before you pay, count your responders rather than your headcount, and confirm you are on the annual rate rather than the monthly one if you chose yearly billing. Those two numbers set your actual bill.

👉 [Create your Better Stack account](https://betterstack.com/users/sign-up?ref=b-kaxc)
