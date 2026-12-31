# HCM Playbook

Free Human Capital Management (HCM) playbook skill: give it to Meta Muse,
Grok Bot or Claude Code and your agent builds it for you: Employees,
Departments, Jobs, Locations, and more.

Run the single source of truth for your workforce, from the employee record
to org structure, jobs, and the full hire-to-retire lifecycle. Your agent
builds it as a module on
[Semantius](https://www.semantius.com), the agent-first operational
data platform (free tier, or self-host it and keep your data). No
per-seat HCM license, no vendor lock-in: the
records, rules and permissions are yours.

## What you get

A working Human Capital Management module. The common setup includes
Employee records, Time off, Emergency contacts, Pay rates, Onboarding,
Offboarding, Performance reviews, I-9 forms, Job changes, Benefits
enrollment, Policy acknowledgments, Time tracking, Checklist templates,
Company holidays, Leaves of absence, Applicant tracking.

Common setup entities: Employees, Departments, Jobs, Locations, Time Off
Requests, Time Off Balances, Time Off Types, Emergency Contacts, Pay Rates,
Onboardings, Onboarding Tasks, Offboardings, Offboarding Tasks, Performance
Reviews, Review Cycles, I-9 Forms, Job Changes, Benefit Enrollments, Benefit
Plans, Dependents, Benefit Plan Rates, Covered Dependents, Company Policies,
Policy Acknowledgments, Time Entries, Timesheets, Pay Periods, Checklist
Template Steps, Checklist Templates, Holidays, Leaves of Absence,
Candidates, Job Applications, Job Openings.

Also available in the questionnaire: Time off balances, Training, Open
enrollment, Goals, Life events, Review templates, Disciplinary actions, Job
offers.

We recommend a short questionnaire first, so the setup fits your
company. Or your agent can implement the common setup. If a module
like this already exists, it extends it instead of rebuilding.

## Install

Instruct your agent to install the playbook skill. Give this to your
always-on agent (like Meta Muse or Grok Bot), or to one of the
[20+ coding agents](https://www.skills.sh/agent) that support skills
(like Claude Code):

```md
Install the playbook skill from github.com/semantius/hcm-playbook with npx skills, then build my Human Capital Management (HCM) module with Semantius.
```

## Then instruct your agent

After installation, instruct your agent to build the module:

```
Build my Human Capital Management (HCM) module with Semantius.
```

Your agent checks what already exists on your Semantius instance. We
recommend a short questionnaire first, so the setup fits your company.
Or your agent can implement the common setup. Then it shows the
entity list and builds it. You need a Semantius instance; the free tier is
enough to start.

## License

MIT
