---
name: hcm-playbook
description: >-
  Build a free Human Capital Management (HCM) module on Semantius. Use for
  requests to build an HCM, HRIS, employee records or core HR system, in any
  wording. Typical entities: Employee, Department, Job Title, Location,
  Emergency Contact, Compensation Record, Time Off Balance, Time Off Request,
  Time Off Type, Holiday, Employee Document, Job Change, Time Off Policy, Time
  Off Policy Assignment, Bank Account, Tax Withholding Election, Onboarding,
  Onboarding Step, Pay Period, Payroll Input, Pay Code, Time Off Balance
  Entry, Benefit Enrollment, Benefit Plan, Covered Dependent, Dependent, Time
  Off Accrual Tier, Pay Statement, Pay Statement Line, Payroll Run, Recurring
  Pay Item, Time Entry, Timesheet, Checklist Template, Checklist Template
  Step, Company Policy, Policy Acknowledgment. Agent-first system of record:
  entities, relationships, roles, permissions, rules and business logic, from
  a data model driven by metadata.
---

# HCM Playbook

Build a Human Capital Management (HCM) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Employee records. Entities: Employee, Department, Job Title, Location.
  Enums: Employment Type.
- Emergency contacts. Entities: Emergency Contact.
- Pay records. Entities: Compensation Record. Enums: Pay Change Reason.
- Time off balances. Entities: Time Off Balance, Time Off Request, Time Off
  Type.
- Time off requests. Entities: Time Off Request, Time Off Type.
- Company holidays. Entities: Holiday, Location.
- Employee documents. Entities: Employee Document. Enums: Document Type.
- Job history. Entities: Job Change, Department, Job Title, Location. Enums:
  Job Change Reason.
- Time off policies. Entities: Time Off Policy, Time Off Policy Assignment,
  Time Off Balance, Time Off Request, Time Off Type.
- Bank and tax details. Entities: Bank Account, Tax Withholding Election.
- Onboarding. Entities: Onboarding, Onboarding Step.

**Common:**

- Payroll preparation. Entities: Pay Period, Payroll Input, Compensation
  Record, Pay Code.
- Time off balance history. Entities: Time Off Balance, Time Off Balance
  Entry, Time Off Type.
- Benefits enrollment. Entities: Benefit Enrollment, Benefit Plan, Covered
  Dependent, Dependent. Enums: Benefit Type.
- Time off by length of service. Entities: Time Off Accrual Tier, Time Off
  Balance, Time Off Policy, Time Off Policy Assignment, Time Off Request, Time
  Off Type.
- Payroll runs. Entities: Pay Statement, Pay Statement Line, Payroll Run,
  Bank Account, Compensation Record, Pay Code, Pay Period, Recurring Pay Item,
  Tax Withholding Election, Time Entry, Timesheet.
- Onboarding templates. Entities: Checklist Template, Checklist Template
  Step, Onboarding, Onboarding Step.
- Policy acknowledgments. Entities: Company Policy, Policy Acknowledgment.
- Time tracking. Entities: Time Entry, Timesheet.

**Also available:**

- Applicant tracking. Entities: Candidate, Job Application, Job Opening,
  Department, Job Title, Location. Enums: Candidate Source, Employment Type,
  Hiring Stage, Rejection Reason.
- Benefit costs by coverage level. Entities: Benefit Enrollment, Benefit
  Plan, Benefit Plan Rate. Enums: Benefit Type.
- Work eligibility checks (Form I-9). Entities: Work Eligibility Check.
- Recurring allowances and deductions. Entities: Recurring Pay Item, Pay
  Code.
- Equal opportunity data. Entities: EEO Self-Identification, Job Title.
  Enums: EEO Job Category.
- Bonuses and one-time pay. Entities: Bonus. Enums: Bonus Type.
- Offboarding. Entities: Offboarding, Offboarding Step. Enums: Leaving
  Reason.
- Open enrollment. Entities: Benefit Enrollment, Enrollment Period, Benefit
  Plan, Covered Dependent, Dependent. Enums: Benefit Type.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Performance reviews. Entities: Performance Review, Review Cycle.
- Application questions. Entities: Application Answer, Application
  Question, Candidate, Job Application, Job Opening.
- Benefit changes after life events. Entities: Benefit Enrollment, Benefit
  Plan, Covered Dependent, Dependent, Life Event.
- Health coverage offers (ACA). Entities: Benefit Plan, Health Coverage
  Offer.
- Job offers. Entities: Candidate, Job Application, Job Offer, Job
  Opening.
- Review questionnaires. Entities: Performance Review, Review Answer,
  Review Cycle, Review Question, Review Template.
- Offboarding templates. Entities: Checklist Template, Checklist Template
  Step, Offboarding, Offboarding Step.
- Job postings. Entities: Job Opening, Job Posting.
- Benefit beneficiaries. Entities: Beneficiary, Benefit Plan.
- Company announcements. Entities: Announcement.
- Goals. Entities: Goal.
- Interviews. Entities: Candidate, Interview, Interview Feedback, Job
  Application, Job Opening.
- Licenses and certifications. Entities: Certification, Employee
  Certification.
- Work schedules. Entities: Work Schedule.
- Benefit provider contacts. Entities: Benefit Plan, Benefit Provider.
- Disciplinary actions. Entities: Disciplinary Action.
- Training. Entities: Course, Training Assignment.
- Equipment assignment. Entities: Equipment, Equipment Assignment.
- Background checks. Entities: Background Check, Candidate.
- Leave of absence cases. Entities: Leave Case.
- Meal and rest breaks. Entities: Break Policy.
- Break records. Entities: Break, Break Policy.
- Contractors. Entities: Contractor, Contractor Engagement.
- Education history. Entities: Education Record.
- Employee surveys. Entities: Survey, Survey Answer, Survey Question,
  Survey Response.
- Hiring requests. Entities: Department, Hiring Request, Job Title.
- Pay grades and ranges. Entities: Job Title, Pay Grade.
- Several legal employers. Entities: Legal Entity.
- Several pay schedules. Entities: Pay Period, Pay Schedule.
- Exit interviews. Entities: Exit Interview.
- Extra pay for shifts. Entities: Shift Differential.
- Additional managers. Entities: Reporting Relationship.
- Bonus plans. Entities: Bonus, Bonus Plan.
- Competencies. Entities: Competency, Competency Rating, Job Title.
- Development plans. Entities: Development Action, Development Plan.
- Employee recognition. Entities: Recognition.
- Employee referrals. Entities: Candidate, Employee Referral, Job Opening.
- Holiday calendars by employee group. Entities: Holiday, Holiday
  Calendar, Location.
- Improvement plans. Entities: Performance Improvement Plan.
- Interview scorecards. Entities: Candidate, Interview, Interview
  Feedback, Job Application, Job Opening, Scorecard Criterion, Scorecard
  Rating, Scorecard Template.
- Job levels and families. Entities: Job Family, Job Level, Job Title.
- Labor cost allocation. Entities: Cost Center, Labor Allocation.
- Leave taken in single days or hours. Entities: Leave Case, Leave Usage.
- One-on-one meetings. Entities: One-on-One Meeting.
- Pay reviews. Entities: Compensation Record, Pay Proposal, Pay Review
  Cycle.
- Peer feedback. Entities: Peer Feedback.
- Position management. Entities: Department, Job Title, Position.
- Published shift schedules. Entities: Location, Shift, Shift Schedule.
- Shift scheduling. Entities: Location, Shift.
- Time by project. Entities: Project, Time Entry.
- Workplace injuries. Entities: Location, Workplace Injury.
- Continued health coverage (COBRA). Entities: Benefit Enrollment, Benefit
  Plan, COBRA Case, Covered Dependent, Dependent.
- Talent pools. Entities: Candidate, Talent Pool, Talent Pool Member.
- Skills. Entities: Employee Skill, Skill.
- Accommodation requests. Entities: Accommodation Request.
- Candidate assessments. Entities: Candidate, Candidate Assessment.
- Employee relations cases. Entities: Case Participant, Employee Relations
  Case.
- Headcount planning. Entities: Department, Headcount Plan, Job Title,
  Planned Hire.
- HR help requests. Entities: HR Request.
- Key results. Entities: Goal, Key Result.
- Learning paths. Entities: Course, Learning Path, Learning Path Course,
  Training Assignment.
- Market pay comparison. Entities: Compensation Record, Job Title, Pay
  Benchmark.
- Open shifts. Entities: Location, Shift, Shift Claim.
- Overtime requests. Entities: Overtime Request.
- Several jobs per employee. Entities: Department, Job Assignment, Job
  Title.
- Succession planning. Entities: Succession Plan, Successor.
- Talent reviews. Entities: Talent Assessment, Talent Review.
- Teams across departments. Entities: Team, Team Member.
- Training sessions. Entities: Course, Training Attendance, Training
  Session.
- Union membership. Entities: Union Membership.
- Visa sponsorship. Entities: Visa Case.
- Equity grants. Entities: Equity Grant.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Payroll processing (Cost Center, Employee, Legal Entity, Location)
- IT access and device management (Department, Employee, Location)
- Expense management (Cost Center, Department, Employee, Legal Entity)
- Accounting (Cost Center, Department, Employee, Equipment, Legal Entity,
  Location, Project)
- Equity management
- Insurance and retirement plan administration
- Security compliance management

Similar products: BambooHR, HiBob, Paylocity, Rippling, UKG Ready, ADP
Workforce Now, Paycor.

**Notes (modeling facts the build applies):**

- A Benefit Enrollment also holds the choice for a coming plan year, with
  the date submitted and a status such as chosen, declined or active.
- Employee records the Social Security number, home address and the date the
  hire was reported to the state (new hire reporting and wage record laws).

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `hcm` ("Human Capital Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Performance reviews, Application questions, Benefit changes after life
   events, Health coverage offers (ACA), Job offers and 67 more. Just ask if
   you want to see the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Payroll preparation, Time off
   balance history, Benefits enrollment, Time off by length of service,
   Payroll runs, Onboarding templates, Policy acknowledgments, Time
   tracking), and apply any feature choices already named in the request.
   Also available features (Applicant tracking, Benefit costs by coverage
   level, Work eligibility checks (Form I-9), Recurring allowances and
   deductions, Equal opportunity data, Bonuses and one-time pay,
   Offboarding, Open enrollment) are included only when the request or
   questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Human Capital Management" with slug `hcm`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.
