---
name: hcm-playbook
description: >-
  Build a free Human Capital Management (HCM) module on Semantius. Also use
  for requests to build HRIS, employee records or core HR systems, in any
  wording. Typical entities: Employees, Departments, Jobs, Locations, Time Off
  Requests, Time Off Balances, Time Off Types, Emergency Contacts, Pay Rates,
  Onboardings, Onboarding Tasks, Offboardings, Offboarding Tasks, Performance
  Reviews, Review Cycles, I-9 Forms, Job Changes, Benefit Enrollments, Benefit
  Plans, Dependents, Benefit Plan Rates, Covered Dependents, Company Policies,
  Policy Acknowledgments, Time Entries, Timesheets, Pay Periods, Checklist
  Template Steps, Checklist Templates, Holidays, Leaves of Absence,
  Candidates, Job Applications, Job Openings. Agent-first system of record:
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

- Employee records. Keep one record per employee with personal details,
  department, location, job and manager. Entities: Employees, Departments,
  Jobs, Locations. Enums: Employment Status, Employment Type.
- Time off. Let employees request vacation, sick and other time off, have it
  approved and see what is left. Entities: Time Off Requests, Time Off
  Balances, Time Off Types.
- Emergency contacts. Keep whom to call for each employee in an emergency.
  Entities: Emergency Contacts. Enums: Relationship.
- Pay rates. Record each employee's pay rate with its effective date and the
  reason it changed. Entities: Pay Rates. Enums: Pay Change Reason.
- Onboarding. Bring a new hire from accepted offer through the first weeks,
  with start date, owner and progress. Entities: Onboardings, Onboarding
  Tasks.
- Offboarding. Handle a departure: notice, last day, reason, rehire
  eligibility, final pay and returned property. Entities: Offboardings,
  Offboarding Tasks. Enums: Termination Reason.
- Performance reviews. Run review rounds in which the employee and the
  manager assess the work of a period and give an overall rating. Entities:
  Performance Reviews, Review Cycles. Enums: Performance Rating.
- I-9 forms. Verify and reverify the right to work of each new hire and keep
  the proof. Entities: I-9 Forms.

**Common:**

- Job changes. Record each promotion, transfer or manager change with its
  effective date and reason. Entities: Job Changes, Departments, Jobs,
  Locations. Enums: Job Change Reason.
- Benefits enrollment. Keep the benefit plans and who is enrolled, with
  dependents, coverage level and cost. Entities: Benefit Enrollments, Benefit
  Plans, Dependents, Benefit Plan Rates, Covered Dependents. Enums: Benefit
  Type, Coverage Level, Relationship.
- Policy acknowledgments. Publish policies and the handbook and record who
  has read and signed which version. Entities: Company Policies, Policy
  Acknowledgments.
- Time tracking. Record hours worked and approve timesheets for the pay
  period. Entities: Time Entries, Timesheets, Pay Periods.
- Checklist templates. Set up the standard onboarding and offboarding steps
  once and reuse them for each hire or departure. Entities: Checklist Template
  Steps, Checklist Templates, Offboarding Tasks, Offboardings, Onboarding
  Tasks, Onboardings.
- Company holidays. Keep the company's paid holidays. Entities: Holidays.
- Leaves of absence. Handle longer leaves such as family, medical, parental
  and military leave, with eligibility, notices, dates and return. Entities:
  Leaves of Absence. Enums: Leave Type.
- Applicant tracking. Open jobs, collect applications and move candidates
  through the hiring stages. Entities: Candidates, Job Applications, Job
  Openings, Departments, Jobs, Locations. Enums: Candidate Source, Hiring
  Stage, Rejection Reason.

**Also available:**

- Time off balances. Set how much time off employees earn and carry over,
  assign the rules to employees, and correct balances. Entities: Time Off
  Adjustments, Time Off Policies, Time Off Balances, Time Off Policy
  Assignments, Time Off Requests, Time Off Types.
- Training. Keep courses, assign them to employees and record completion.
  Entities: Courses, Training Assignments. Enums: Training Category.
- Open enrollment. Run the yearly window in which employees choose or change
  their benefits. Entities: Enrollment Periods, Benefit Enrollments, Benefit
  Plan Rates, Benefit Plans, Covered Dependents, Dependents. Enums: Benefit
  Type, Coverage Level.
- Goals. Set goals for employees and teams with a due date and follow them
  to completion. Entities: Goals. Enums: Goal Type.
- Life events. Handle marriage, birth or loss of coverage that lets an
  employee change benefits during the year, with proof and deadline. Entities:
  Life Events, Benefit Enrollments, Benefit Plans, Covered Dependents,
  Dependents. Enums: Benefit Type, Coverage Level, Life Event Type.
- Review templates. Set up the questions of a review once and keep an answer
  for each question. Entities: Review Answers, Review Questions, Review
  Templates, Performance Reviews, Review Cycles.
- Disciplinary actions. Record warnings and suspensions with the reason and
  the employee's acknowledgment. Entities: Disciplinary Actions. Enums:
  Disciplinary Action Type.
- Job offers. Prepare, approve and send offers and record the answer.
  Entities: Job Offers, Candidates, Job Applications, Job Openings.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Equal opportunity data. Entities: EEO Self-Identifications, Jobs.
- Employee documents. Entities: Employee Documents.
- Bonuses. Entities: Bonuses.
- Interviews. Entities: Interview Participants, Interviews, Job
  Applications.
- Company property. Entities: Asset Assignments, Assets.
- Licenses and certifications. Entities: Certifications, Employee
  Certifications.
- Pay grades. Entities: Jobs, Locations, Pay Grades.
- Application questions. Entities: Application Answers, Application
  Questions, Job Applications, Job Openings.
- ACA coverage tracking. Entities: ACA Coverage Offers, Benefit Plans.
- Employee surveys. Entities: Survey Answers, Survey Questions, Survey
  Responses, Surveys.
- Background checks. Entities: Background Checks, Candidates.
- Beneficiaries. Entities: Beneficiaries, Benefit Enrollments, Benefit
  Plans.
- Compensation reviews. Entities: Compensation Recommendations,
  Compensation Review Cycles, Pay Rates.
- Exit interviews. Entities: Exit Interviews, Offboardings.
- Payroll. Entities: Pay Codes, Pay Rates, Pay Schedules, Pay Statement
  Lines, Pay Statements, Payroll Runs, Recurring Earnings and Deductions,
  Tax Withholding Forms, Timesheets.
- Payroll preparation. Entities: Pay Codes, Pay Periods, Pay Schedules,
  Payroll Inputs.
- Performance improvement plans. Entities: Performance Improvement Plans.
- Workplace injuries. Entities: Locations, Workplace Injuries.
- Job requisitions. Entities: Departments, Job Requisitions, Jobs.
- Contractors. Entities: Contractors.
- Direct deposit accounts. Entities: Direct Deposit Accounts.
- Announcements. Entities: Announcements.
- Required training. Entities: Courses, Jobs, Training Assignments,
  Training Requirements.
- Work schedules. Entities: Work Schedules.
- Holiday calendars. Entities: Holiday Calendars, Holidays, Locations.
- Personnel change requests. Entities: Personnel Change Requests.
- Employee relations cases. Entities: Case Participants, Employee
  Relations Cases.
- Interview scorecards. Entities: Interview Scorecards, Interviews, Job
  Applications, Job Openings, Scorecard Criteria, Scorecard Ratings.
- Payroll tax accounts. Entities: Payroll Tax Accounts.
- Tax withholding forms. Entities: Tax Withholding Forms.
- Development plans. Entities: Development Actions, Development Plans.
- Employee referrals. Entities: Candidates, Job Openings, Referrals.
- Headcount planning. Entities: Departments, Headcount Plans, Jobs,
  Planned Hires.
- One-on-one meetings. Entities: One-on-One Meetings, Talking Points.
- Peer reviews. Entities: Peer Reviews, Performance Reviews, Review
  Cycles.
- Recurring earnings and deductions. Entities: Recurring Earnings and
  Deductions.
- Shift scheduling. Entities: Locations, Shifts.
- Accommodation requests. Entities: Accommodation Requests.
- Cost centers. Entities: Cost Centers.
- HR requests. Entities: HR Requests.
- Legal entities. Entities: Legal Entities.
- Position management. Entities: Departments, Jobs, Positions.
- Project time. Entities: Project Tasks, Projects, Time Entries.
- Training sessions. Entities: Courses, Session Registrations, Training
  Sessions.
- Intermittent leave. Entities: Leave Absences, Leaves of Absence.
- Job levels and families. Entities: Job Families, Job Levels, Jobs.
- Continuous feedback. Entities: Feedback.
- Recognition. Entities: Recognitions.
- Skills. Entities: Employee Skills, Skills.
- Education records. Entities: Education Records.
- Workers' compensation codes. Entities: Workers' Compensation Codes.
- Benefit eligibility groups. Entities: Benefit Eligibility Groups,
  Benefit Plans, Group Plan Offers.
- Job postings. Entities: Job Openings, Job Postings.
- Wage garnishments. Entities: Garnishments, Pay Codes.
- Meal and rest breaks. Entities: Break Policies, Breaks, Time Entries.
- COBRA cases. Entities: Benefit Enrollments, Benefit Plans, COBRA Cases,
  Dependents.
- Pay benchmarks. Entities: Jobs, Pay Benchmarks, Pay Rates.
- Work visas. Entities: Work Visas.
- Bonus plans. Entities: Bonus Plans, Bonus Targets, Bonuses.
- Compensation budgets. Entities: Compensation Budgets, Compensation
  Recommendations, Compensation Review Cycles, Departments.
- Competencies. Entities: Competencies, Competency Ratings, Performance
  Reviews.
- Labor cost allocation. Entities: Cost Centers, Labor Allocations.
- Teams. Entities: Team Members, Teams.
- Candidate assessments. Entities: Candidate Assessments, Candidates.
- Key results. Entities: Goals, Key Results.
- Learning paths. Entities: Courses, Learning Path Courses, Learning
  Paths, Training Assignments.
- Succession planning. Entities: Jobs, Succession Plans, Successors.
- Shift differentials. Entities: Shift Differentials.
- Goal cycles. Entities: Goal Cycles, Goals.
- Goal updates. Entities: Goal Updates, Goals.
- Hiring teams. Entities: Hiring Team Members, Job Openings.
- Talent reviews. Entities: Talent Assessments, Talent Reviews.
- Time clocks. Entities: Locations, Time Clocks.
- Calibration. Entities: Calibration Ratings, Calibration Sessions,
  Performance Reviews.
- Reporting relationships. Entities: Reporting Relationships.
- Shift claims. Entities: Shift Claims, Shifts.
- Talent pools. Entities: Candidates, Talent Pool Members, Talent Pools.
- Overtime requests. Entities: Overtime Requests.
- Shift swaps. Entities: Shift Swap Requests, Shifts.
- Shift templates. Entities: Shift Templates, Shifts.
- Additional pay rates. Entities: Additional Pay Rates, Jobs.
- Attendance points. Entities: Attendance Points.
- Certification requirements by job. Entities: Certifications, Employee
  Certifications, Job Certification Requirements, Jobs.
- Reference checks. Entities: Candidates, Job Applications, Reference
  Checks.
- Workers' compensation claims. Entities: Workers' Compensation Claims,
  Workplace Injuries.
- Job skill requirements. Entities: Employee Skills, Job Skill
  Requirements, Jobs, Skills.
- Equity grants. Entities: Equity Grants.
- Employee availability. Entities: Employee Availability.
- ACA measurement periods. Entities: ACA Measurement Periods, Timesheets.
- Announcement receipts. Entities: Announcement Receipts, Announcements.
- Benefit carriers. Entities: Benefit Carriers, Benefit Plans.
- Benefit elections. Entities: Benefit Elections, Benefit Enrollments,
  Benefit Plans, Enrollment Periods.
- COBRA enrollments. Entities: Benefit Plan Rates, Benefit Plans, COBRA
  Cases, COBRA Enrollments, Dependents.
- Contractor engagements. Entities: Contractor Engagements, Contractors,
  Departments.
- Improvement plan checkpoints. Entities: Improvement Plan Checkpoints,
  Performance Improvement Plans.
- Previous jobs. Entities: Previous Jobs.
- Required breaks. Entities: Break Policies, Required Breaks.
- Shift schedules. Entities: Locations, Shift Schedules, Shifts.
- Work schedule assignments. Entities: Work Schedule Assignments, Work
  Schedules.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Payroll (Cost Centers, Departments, Employees, Legal Entities,
  Locations, Pay Periods, Projects)
- Expense management (Cost Centers, Departments, Employees, Legal
  Entities)
- IT service and access management (Assets, Departments, Employees,
  Locations)
- Accounting (Assets, Cost Centers, Departments, Employees, Legal
  Entities, Locations, Pay Periods, Projects)
- Insurance and retirement plan administration
- Workplace safety management
- Equity management
- Vendor and contract labor purchasing
- Fleet management

Similar products: ADP Workforce Now, BambooHR, HiBob, Paylocity, Rippling,
Paycor, UKG Ready.

**Notes (modeling facts the build applies):**

- Employees records the home address, date of birth, Social Security number
  and the date the hire was reported to the state (wage and new hire
  reporting laws).
- Leaves of Absence records the hours of leave used and the benefit premiums
  paid during the leave (family and medical leave law).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Time off accrual run (Time Off Balances, Time Off Policies): Add earned
  time off to every balance on a schedule and apply carryover at year end.
- Electronic signatures (Job Offers, Policy Acknowledgments): Collect
  legally valid signatures on offers, policies and forms.
- Payroll data transfer (Employees, Pay Rates): Send new hires, pay
  changes, approved hours and deductions to the payroll system for each pay
  period.
- Job board posting (Job Applications, Job Openings): Publish job openings
  to job boards and take in the applications.
- Calendar sync (Interviews, Time Off Requests): Put approved time off and
  interviews in Google or Outlook calendars.
- Direct deposit payments (Direct Deposit Accounts, Pay Statements): Send
  net pay to employees' bank accounts through the banking network.
- Payroll tax calculation and filing (Pay Statements, Payroll Runs, Tax
  Withholding Forms): Calculate federal, state and local payroll taxes for
  each run and file and pay them with the agencies.
- ACA form filing (ACA Coverage Offers): Produce Forms 1094-C and 1095-C
  and file them with the IRS.
- Time clock punches (Time Entries): Take clock-in and clock-out times
  from physical time clocks or a mobile app.
- Payroll posting to accounting (Departments, Payroll Runs): Send the
  totals of each payroll run to the accounting system as a journal entry.
- Benefit carrier feeds (Benefit Enrollments, Dependents): Send
  enrollments and changes to the insurance carriers.
- User account provisioning (Employees): Create, change and close user
  accounts in other systems when people start, move or leave.
- New hire report to the state (Employees): Send each new hire to the
  state directory of new hires.
- Background check ordering (Background Checks): Order a check from a
  screening provider and take back the result.
- Online course delivery (Courses, Training Assignments): Take ready-made
  courses from a content provider, play them and record completion.
- E-Verify submission (I-9 Forms): Send Form I-9 data to E-Verify and take
  back the case result.
- Resume reading (Candidates): Read a resume file and fill in the
  candidate's data.
- Retirement plan contribution feed (Benefit Enrollments): Exchange 401(k)
  eligibility and contribution elections with the recordkeeper.
- Candidate text messages (Candidates): Send text messages to candidates
  and take in their replies.
- Interview self-scheduling (Interview Participants, Interviews): Read
  interviewers' calendars and let the candidate book a free time.
- Automatic shift scheduling (Employee Availability, Shift Schedules,
  Shifts): Fill a shift schedule by rules for skills, availability and labor
  budget.
- On-demand pay (Pay Statements, Time Entries): Pay out part of the wages
  already earned before payday through a payment service.
- Market pay data import (Pay Benchmarks): Bring in market pay figures for
  jobs from a salary data provider.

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
   Equal opportunity data, Employee documents, Bonuses, Interviews, Company
   property and 94 more. Just ask if you want to see the full list." This is
   information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Job changes, Benefits enrollment,
   Policy acknowledgments, Time tracking, Checklist templates, Company
   holidays, Leaves of absence, Applicant tracking), and apply any feature
   choices already named in the request. Also available features (Time off
   balances, Training, Open enrollment, Goals, Life events, Review
   templates, Disciplinary actions, Job offers) are included only when the
   request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features, each with what it does and the entities it
   holds, say "We recommend including all of these" and ask whether the user
   wants them all. The reply is "all", "none" or the features the user
   wants. After the answer, list the also available features the same way,
   without a recommendation, and ask "Do you want any of these too?" The
   reply is "none", "all" or the features the user wants. With one feature
   in a list, ask in the singular. An included feature brings all its
   entities and enums. A feature that is not included brings none of them.
   An entity that an included feature also has is still built.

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

   Before that response, write `hcm-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
