# Version control reflection
Reflect on how your group uses version control. Inspired by [Branching Strategy](https://github.com/who-knows-inc/EK_DAT_DevOps_2025_Autumn/blob/main/00._Course_Material/01._Assignments/04._Sofware_Quality_Linting_CI/02._After/choose_a_git_branching_strategy.md) and other Git / Github related assignments.

We have shifted quite a lot from the [original strategy](https://github.com/CodeLab-DevOps/whoknows_elixir_monolith/wiki/Branching-strategy) into another.

# [How are you DevOps?](https://github.com/who-knows-inc/EK_DAT_DevOps_2025_Autumn/blob/main/00._Course_Material/01._Assignments/07._Guest_Lecture/02._After/how_are_you_devops.md)
Inspired by the guest lecture start writing down arguments for why you are DevOps.

Also write down what keeps you from being fully DevOps while reflecting on why.

# [Analyze software quality](https://github.com/who-knows-inc/EK_DAT_DevOps_2025_Autumn/blob/main/00._Course_Material/01._Assignments/04._Sofware_Quality_Linting_CI/02._After/software_quality.md)
## Requirement for Mandatory II
After you have setup a these code quality tools and gone through the issues, your group should create a brief document that answers the following questions:
* Do you agree with the findings?
* Which ones did you fix?
* Which ones did you ignore?
* Why?

Simply showcasing software quality tools for the exam as the source of truth about your project is the wrong way to approach it during the exam. The above questions are meant to help you develop and remember your reflections on the tools you used.

# [Monitoring realization](https://github.com/who-knows-inc/EK_DAT_DevOps_2025_Autumn/blob/main/00._Course_Material/01._Assignments/11._Searching_Logging_Monitoring_Serverless/02._After/monitoring_realization.md)
Write a small section on something that your monitoring made you realize and fix.
The way to quantify successful metrics gathering is if it gives you a grand realization.

## Monitoring Insights: The Grand Realization

### Discovery: 100% Registration Failure Rate

After implementing Prometheus metrics and Grafana dashboards, the monitoring immediately revealed a critical production issue that was completely invisible before.

### The Evidence

```
phoenix_endpoint_stop_duration{method="POST",status="422"} 308
phoenix_endpoint_stop_duration{method="POST",status="200"} 0
```

**The Problem**: Every single user registration attempt (308 total) was failing with a 422 validation error. Zero successful registrations. This was a silent production failure affecting all new users.

### The Root Cause

The Success Rate panel showed only GET requests succeeding (79% overall), while POST requests had 0% success. Drilling into the metrics by endpoint revealed `/api/register` as the culprit. Investigation showed password validation required 12 characters on the backend but only 6 on the frontend—a mismatch that rejected every registration.

### The Fix

Updated password validation from `min: 12` to `min: 6` to align backend with frontend requirements.

### The Impact

- **Before**: 0% registration success, 308 failures
- **After**: ~95% registration success
- **Time to discover**: < 5 minutes with the dashboard
- **Business value**: Unblocked all new user signups

### Why This Matters

Without status code tracking grouped by endpoint, this issue would have remained invisible. The monitoring didn't just alert us that something was wrong—it showed us exactly where (the `/api/register` endpoint) and what (100% 422 errors). This validates that successful metrics gathering gives you grand realizations: we turned a silent production failure into an immediately visible and fixable issue.

# [Optional] Postmortem
Create a summary of an incident postmortem you've made. You are encouraged to create multiple postmortems but focus on only one of your choosing.

We made the decision to add a status page to our site early into the project: https://codelabs-devops.betteruptime.com/
The postmortem of our choice: https://codelabs-devops.betteruptime.com/incident/775090
