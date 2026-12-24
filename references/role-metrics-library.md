# Role-specific metrics discovery library

Use this reference after reviewing the candidate's CV and target job descriptions. It is a prompt bank, not a list of metrics every candidate should claim. Select the 5–10 measures most relevant to the candidate's role, systems and actual work.

For every metric, establish:
- Exact definition and unit.
- Time period and measurement window.
- Baseline and after-state, if claiming improvement.
- Source (dashboard, logs, CRM, analytics, ticketing system, finance report, experiment).
- Candidate's personal contribution versus team-wide result.
- Whether the number is exact, rounded, estimated or confidential.

Do not estimate from memory without candidate confirmation. Do not imply causality from correlation. Use ranges only when the candidate confirms them and can defend the basis.

## 1. Backend / Software Engineer

| Metric | What it tells us | Simple calculation / prompt |
|---|---|---|
| Throughput | Work handled per unit time | Completed requests or jobs ÷ seconds/minutes; specify average or peak and workload |
| p95 / p99 latency | Tail response time | From monitoring percentiles; p95 means 95% of measured requests completed at or below that latency |
| Error rate | Failed requests / operations | Failed requests ÷ total requests × 100 |
| Availability | Service uptime | (Total scheduled time − downtime) ÷ total scheduled time × 100; define exclusions and SLO |
| Concurrent load | Simultaneous active requests / sessions | Peak concurrent requests or connections from load tests / telemetry |
| Queue lag / processing delay | Async backlog and freshness | Event processing time − event creation time; report p95 or max lag |
| Database query performance | Query efficiency | Compare p95 query duration, rows scanned, or queries/sec before and after |
| Resource efficiency | CPU / memory / cost per workload | CPU-seconds, memory, or infra cost per 1,000 requests / jobs |
| Incident rate / MTTR | Reliability and recovery | Incident count per period; MTTR = total time to restore ÷ incidents |
| Deployment frequency / lead time | Delivery flow | Deployments per period; lead time = production deploy time − code committed time |

Candidate prompts: peak requests/sec? p95 latency before/after? error rate? uptime/SLO? number of services or endpoints? event volume? database size? cloud spend? incident count and MTTR? deployment frequency? Ask what they personally changed.

## 2. Frontend Engineer

| Metric | What it tells us | Simple calculation / prompt |
|---|---|---|
| Core Web Vitals | Real-user loading and interaction quality | Use field data: LCP, INP, CLS; report percentile and device mix |
| Page load / route transition | Perceived speed | Compare p75 LCP or route load time before/after |
| JavaScript bundle size | Download / parse cost | Initial JS bytes or KB before/after compression |
| Frontend error rate | Client-side reliability | Sessions with JS errors ÷ total sessions × 100 |
| UI performance | Rendering responsiveness | Long tasks, frame drops, or interaction latency from profiling |
| Conversion rate | Completion of key UI journey | Completed target actions ÷ eligible sessions/users × 100 |
| Accessibility defects | Inclusive usability | Critical / serious WCAG issues found and resolved; state audit scope |
| Test coverage / escaped defects | Quality | Tested critical flows ÷ identified critical flows; production UI defects per release |
| Release frequency | Delivery capability | Frontend releases per week/month |
| Adoption / feature usage | Whether users use the feature | Unique users of feature ÷ eligible active users × 100 |

Candidate prompts: did page speed improve? Did you track LCP/INP/CLS? Did a checkout/signup flow convert better? Did bundle size fall? How many components/pages migrated? What accessibility or production defects were eliminated?

## 3. Full-Stack Engineer

Select from backend and frontend metrics, but avoid repeating the same outcome in both sections. Add end-to-end measures:

| Metric | Calculation / prompt |
|---|---|
| End-to-end task completion | Successful completed workflows ÷ initiated workflows × 100 |
| Feature adoption | Unique users adopting feature ÷ eligible users × 100 |
| Time to complete workflow | Median / p95 time from workflow start to completion |
| Cross-layer failure rate | Failed end-to-end transactions ÷ total transactions × 100 |
| Delivery lead time | Production release date − work start date; define the team's convention |
| Operational cost per workflow | Infra / service cost ÷ completed workflows |

## 4. DevOps / SRE / Platform Engineer

| Metric | What it tells us | Calculation / prompt |
|---|---|---|
| Deployment frequency | Release cadence | Successful production deployments per day/week/month |
| Lead time for changes | Speed from code to production | Production deployment timestamp − commit timestamp |
| Change failure rate | Deployments causing incidents / rollback / hotfix | Failed changes ÷ total changes × 100; define failure |
| MTTR | Recovery speed | Total time to restore service ÷ incidents |
| Availability / SLO attainment | Reliability | Good events ÷ eligible events × 100; define SLI and window |
| Infrastructure cost | Spend efficiency | Monthly cloud / infra spend; compare workload-normalised cost |
| Provisioning time | Platform self-service speed | Request-to-ready time, median / p95 |
| Build / pipeline duration | CI efficiency | Median / p95 pipeline runtime before/after |
| Alert precision / noise | Signal quality | Actionable alerts ÷ total alerts × 100; or false-positive alert count |
| Capacity utilisation | Resource efficiency | Used capacity ÷ provisioned capacity × 100; avoid maximising utilisation at expense of resilience |

DORA measures are team/system-level indicators, not individual productivity scores. Attribute only the specific platform or process improvement the candidate contributed to.

## 5. QA / Test Automation Engineer

| Metric | What it tells us | Calculation / prompt |
|---|---|---|
| Escaped defect rate | Defects found after release | Production defects ÷ total defects found in defined period × 100 |
| Automation coverage | Critical scenarios automated | Automated critical scenarios ÷ total identified critical scenarios × 100 |
| Regression execution time | Release feedback speed | Suite duration before/after |
| Flaky test rate | Test reliability | Flaky test executions ÷ total test executions × 100 |
| Defect detection efficiency | Where defects are found | Pre-release defects ÷ (pre-release + post-release defects) × 100; define scope |
| Mean time to detect | Detection latency | Detection timestamp − defect introduction / occurrence timestamp, if known |
| Test pass rate | Suite health | Passed tests ÷ executed tests × 100; interpret with skipped / quarantined tests |
| Release-blocking defects | Quality risk | Count / severity of release-blocking defects per release |
| Automation maintenance effort | Cost of test upkeep | Hours spent maintaining tests per sprint / release |
| Risk-based coverage | Coverage of high-risk areas | Critical risk scenarios tested ÷ critical risk scenarios identified × 100 |

Avoid claiming "100% test coverage" without specifying code, requirements, scenarios or risk coverage.

## 6. Data Engineer

| Metric | What it tells us | Calculation / prompt |
|---|---|---|
| Data pipeline throughput | Records / events processed | Rows, GB or events processed per minute/hour |
| Pipeline freshness / latency | Data availability delay | Data-ready timestamp − source event / ingestion timestamp |
| Pipeline success rate | Reliable runs | Successful runs ÷ scheduled runs × 100 |
| Data quality pass rate | Validity / completeness | Records passing defined checks ÷ records tested × 100 |
| Data availability / SLA | On-time datasets | On-time data deliveries ÷ expected deliveries × 100 |
| Query performance | Warehouse efficiency | Median / p95 query runtime before/after |
| Compute / storage cost per workload | Cost efficiency | Warehouse / compute spend ÷ processed TB or pipeline run |
| Backfill duration | Recovery / historical processing | Time to reprocess defined data range |
| Data incidents | Reliability | Incidents by severity per month / quarter |
| Time to onboard a data source | Integration efficiency | Request-to-production-ready duration |

Candidate prompts: rows/GB per day? number of sources? freshness SLA? failed runs? data quality checks? warehouse cost? backfill time? Ask whether metrics were measured in production or benchmark tests.

## 7. Data Analyst / BI Analyst

| Metric | What it tells us | Calculation / prompt |
|---|---|---|
| Reporting cycle time | Speed of insight delivery | Request received to report / dashboard delivered |
| Dashboard adoption | Usage of analytical output | Active dashboard users ÷ intended audience × 100 |
| Data accuracy / reconciliation | Trust in reporting | Correct / reconciled records ÷ records checked × 100 |
| Decision impact | Operational or commercial outcome | Track the outcome of a decision informed by analysis; do not attribute causality without evidence |
| Forecast error | Forecast quality | MAPE = average absolute((actual − forecast) ÷ actual) × 100; avoid when actual is near zero |
| Analysis turnaround | Responsiveness | Median time from question to validated answer |
| Manual reporting hours saved | Automation value | Previous manual hours − new manual hours per period |
| Experiment uplift | Change in target outcome | (Treatment rate − control rate) ÷ control rate × 100; include sample and significance caveats |
| Data coverage | Population represented | Records / entities with required fields ÷ eligible total × 100 |
| Self-service resolution | Reduced ad hoc requests | Requests resolved through self-service ÷ total eligible requests × 100 |

## 8. ML / AI / Applied AI Engineer

| Metric | What it tells us | Calculation / prompt |
|---|---|---|
| Task quality | Model / workflow correctness | Task-specific precision, recall, F1, exact match or human-rated quality; name the evaluation set |
| Hallucination / unsupported answer rate | Grounding reliability | Unsupported responses ÷ responses evaluated × 100; define evaluator and sample |
| Retrieval quality | RAG retrieval relevance | Recall@k, Precision@k, MRR or nDCG on a labelled query set |
| Inference latency | Response speed | Median / p95 end-to-end latency; separate model, retrieval and tool latency |
| Cost per task / 1K tokens | Unit economics | Total inference + retrieval + tool cost ÷ successful tasks; state token / task unit |
| Task success / completion rate | End-to-end agent reliability | Successfully completed tasks ÷ eligible tasks × 100 |
| Human review / escalation rate | Human workload | Tasks escalated for human review ÷ total tasks × 100 |
| Evaluation coverage | Breadth of test suite | Scenarios / failure modes tested ÷ defined scenarios / failure modes |
| Throughput | Serving capacity | Requests / tokens / tasks completed per second or minute |
| Adoption / active usage | Production value | Active users or workflows per period; define DAU / WAU / MAU consistently |

For AI systems, ask about evaluation dataset size, task distribution, human review, safety tests, prompt-injection tests, model version, and production versus offline benchmark results. Do not compare scores across incompatible datasets.

## 9. Product Manager

| Metric | What it tells us | Calculation / prompt |
|---|---|---|
| Activation rate | New users reaching first value | New users completing activation event ÷ eligible signups × 100 |
| Feature adoption | Use of a shipped capability | Unique users using feature ÷ eligible active users × 100 |
| Retention | Continued use | Cohort users active in period N ÷ cohort users at start × 100 |
| Conversion rate | Movement through key funnel | Users completing stage ÷ users entering stage × 100 |
| Churn | Lost customers / users | Customers lost during period ÷ customers at start × 100; define logo or revenue churn |
| Revenue / expansion impact | Commercial outcome | ARR / MRR / revenue change attributable only where attribution is supportable |
| Time to value | Speed to first meaningful outcome | First value event timestamp − signup / onboarding timestamp |
| Roadmap predictability | Delivery reliability | Committed milestones delivered in period ÷ committed milestones × 100 |
| Experiment lift | Impact of product change | Treatment outcome − control outcome; include sample, confidence and guardrails |
| Support contact rate | Product friction | Relevant support contacts ÷ active users or transactions × 100 |

Avoid attributing a company-wide revenue or retention movement solely to a PM without explaining the team's contribution and other factors.

## 10. UX / Product Designer

| Metric | What it tells us | Calculation / prompt |
|---|---|---|
| Task success rate | Usability | Participants completing task unaided ÷ participants attempting × 100 |
| Time on task | Efficiency | Median / p95 task completion time |
| Error rate | Usability friction | User errors ÷ task attempts or interactions; define denominator |
| SUS score | Perceived usability | Standard System Usability Scale questionnaire scoring |
| Conversion / completion | Journey effectiveness | Completed target action ÷ eligible sessions/users × 100 |
| Design-system adoption | Reuse and consistency | Product components using system ÷ eligible components × 100 |
| Accessibility defects | Inclusive design quality | Critical / serious issues found and resolved against stated audit scope |
| Research coverage | Evidence breadth | Key user segments / scenarios researched ÷ target segments / scenarios |
| Design-to-dev rework | Handoff quality | Design-related rework items / hours per release |
| Support / usability issue reduction | Reduced user friction | Comparable support or usability issues before/after redesign |

Do not claim conversion improvement from design alone if copy, pricing, traffic or engineering changed simultaneously.

## 11. Digital Marketing / Growth

| Metric | What it tells us | Calculation / prompt |
|---|---|---|
| Conversion rate | Traffic-to-action efficiency | Conversions ÷ eligible sessions / clicks × 100 |
| Cost per lead (CPL) | Acquisition cost | Campaign spend ÷ qualified leads; distinguish raw and qualified leads |
| Customer acquisition cost (CAC) | Cost to acquire customer | Sales + marketing acquisition cost ÷ new customers; define included costs and period |
| Return on ad spend (ROAS) | Attributed revenue efficiency | Attributed revenue ÷ ad spend |
| Organic traffic growth | Search / content reach | (Current organic sessions − baseline sessions) ÷ baseline × 100 |
| Qualified lead rate | Lead quality | Qualified leads ÷ total leads × 100 |
| Email engagement | Campaign response | Click-through rate = unique clicks ÷ delivered emails × 100; open rates are affected by privacy protections |
| Landing-page conversion | Page effectiveness | Desired conversions ÷ unique landing-page visitors × 100 |
| Pipeline sourced / influenced | Commercial contribution | CRM-attributed pipeline by agreed sourcing rules; do not mix sourced and influenced |
| Retention / repeat purchase | Long-term customer value | Returning customers ÷ eligible customer cohort × 100 |

Always specify channel, campaign, attribution window, geography, audience and whether the result is sourced or influenced.

## 12. Sales / Business Development

| Metric | What it tells us | Calculation / prompt |
|---|---|---|
| Quota attainment | Target achievement | Closed-won quota credit ÷ quota × 100 |
| Win rate | Deal conversion | Won opportunities ÷ (won + lost opportunities) × 100 |
| Average deal size | Deal value | Total closed-won value ÷ number of won deals |
| Sales cycle length | Time to close | Median close date − opportunity creation date |
| Pipeline coverage | Pipeline relative to target | Qualified pipeline value ÷ quota for same period |
| Lead-to-opportunity conversion | Qualification effectiveness | Qualified opportunities ÷ leads × 100 |
| Forecast accuracy | Forecast reliability | Compare forecast with actual using defined absolute percentage error |
| Expansion / renewal rate | Existing account growth | Renewed / expanded accounts or revenue ÷ eligible accounts / revenue |
| Activity-to-meeting conversion | Prospecting efficiency | Meetings held ÷ outreach attempts or engaged prospects; define denominator |
| Revenue retention | Customer revenue retained | Starting recurring revenue retained after churn / contraction, excluding expansion for GRR |

Do not report pipeline as revenue. Distinguish booked, recognised, recurring and forecast revenue.

## 13. Customer Success / Support

| Metric | What it tells us | Calculation / prompt |
|---|---|---|
| CSAT | Customer satisfaction | Positive survey responses ÷ valid responses × 100; state scale and sample |
| NPS | Recommendation intent | % promoters − % detractors; report response count |
| First response time | Responsiveness | Ticket creation to first human response; use median / p90 |
| Resolution time | Time to resolve | Ticket creation to resolution; use median / p90 and severity |
| First-contact resolution | One-touch resolution | Issues resolved in first interaction ÷ eligible issues × 100 |
| SLA attainment | Service commitment | Tickets meeting SLA ÷ eligible tickets × 100 |
| Ticket reopen rate | Resolution quality | Reopened tickets ÷ resolved tickets × 100 |
| Customer retention / churn | Account health | Retained customers ÷ customers at period start; define cohort |
| Time to value / onboarding completion | Adoption speed | Time from contract / signup to defined first value; onboarding completed ÷ started |
| Support cost per contact | Service efficiency | Support operating cost ÷ resolved contacts; define included costs |

## 14. Recruiter / Talent Acquisition

| Metric | What it tells us | Calculation / prompt |
|---|---|---|
| Time to fill | Requisition duration | Accepted offer / start date minus requisition approval date; state convention |
| Time to hire | Candidate process duration | Offer acceptance date minus candidate application / first-contact date; define start point |
| Offer acceptance rate | Offer conversion | Accepted offers ÷ offers extended × 100 |
| Interview-to-offer ratio | Selection efficiency | Offers ÷ candidates interviewed × 100; define interview stage |
| Screen-to-interview conversion | Screening quality | Candidates advanced to interview ÷ candidates screened × 100 |
| Source effectiveness | Channel quality | Hires or qualified candidates from source ÷ total source candidates; compare quality and cost |
| Cost per hire | Recruitment cost | Internal + external hiring costs ÷ hires in period; state cost scope |
| Hiring manager satisfaction | Stakeholder experience | Structured survey score / positive responses; state sample and scale |
| Candidate experience | Candidate process quality | Candidate survey response / score, withdrawal reasons, feedback turnaround |
| 90-day / 1-year retention or quality of hire | Hiring outcome | Cohort retention; quality-of-hire must use a defined, agreed composite, not an invented score |

Recruitment metrics require careful definitions: time-to-fill and time-to-hire differ; source attribution can be multi-touch; quality of hire is not a universal formula. Do not compare figures across companies without matching definitions.

## 15. HR / People Operations

| Metric | What it tells us | Calculation / prompt |
|---|---|---|
| Employee turnover | Workforce exits | Exits during period ÷ average headcount × 100; separate voluntary / involuntary |
| Absence rate | Absence burden | Absence days ÷ scheduled working days × 100 |
| Time to productivity | New-hire ramp | Time from start to agreed role-specific productivity milestone |
| Onboarding completion | Process completion | New hires completing required onboarding ÷ new hires × 100 |
| HR ticket resolution | Service delivery | Median resolution time and SLA attainment |
| Payroll accuracy | Payroll quality | Correct payslips / payroll records ÷ total records checked × 100 |
| Employee engagement | Workforce sentiment | Survey score / favourable response rate; include response rate and anonymity |
| Learning participation / completion | L&D reach | Participants completing programme ÷ enrolled participants × 100 |
| Internal mobility | Career movement | Internal fills ÷ total fills × 100; define period and roles |
| Policy / compliance completion | Required process completion | Employees completing required action ÷ eligible employees × 100 |

Protect employee privacy. Avoid small-group reporting that can identify individuals. Never disclose individual health, compensation or performance information.

## 16. Finance / Accounting

| Metric | Calculation / prompt |
|---|---|
| Days sales outstanding (DSO) | Accounts receivable ÷ credit sales × days in period; use consistent sales basis |
| Days payable outstanding (DPO) | Accounts payable ÷ cost of goods sold × days in period; accounting convention may vary |
| Close cycle time | Business days from period end to signed-off close |
| Forecast variance | Actual − forecast; percentage variance = (actual − forecast) ÷ forecast × 100 |
| Budget variance | Actual spend − budget; explain favourable / unfavourable sign |
| Reconciliation exception rate | Unmatched / exception items ÷ total items reconciled × 100 |
| Invoice processing time | Receipt to approval / payment-ready time |
| Cash forecast accuracy | Compare forecast cash position with actual using a defined error measure |
| Working capital | Current assets − current liabilities; contextualise with cash conversion cycle |
| Cost savings / avoidance | Verified baseline cost − actual cost; distinguish realised savings from avoided future cost |

## 17. Operations / Supply Chain

| Metric | Calculation / prompt |
|---|---|
| On-time delivery | Orders delivered on or before promise date ÷ eligible orders × 100 |
| Order cycle time | Order receipt to delivery / fulfilment |
| Inventory accuracy | Correct counted inventory records ÷ records counted × 100 |
| Inventory turns | Cost of goods sold ÷ average inventory value |
| Fill rate | Units fulfilled immediately ÷ units ordered × 100; define line / unit basis |
| Forecast accuracy | Use WAPE or MAPE with stated method and treatment of zero demand |
| Defect / damage rate | Defective units ÷ total units handled × 100 |
| Cost per order / shipment | Relevant operating cost ÷ orders / shipments |
| Capacity utilisation | Actual output ÷ practical capacity × 100 |
| Process cycle efficiency | Value-added time ÷ total lead time × 100 |

## 18. Project / Programme Manager

| Metric | Calculation / prompt |
|---|---|
| Milestone adherence | Milestones delivered on time ÷ milestones due × 100 |
| Schedule variance | Earned schedule / actual schedule comparison; state method |
| Budget variance | Actual spend − approved budget |
| Scope change rate | Approved scope changes ÷ baseline scope items; define count / effort basis |
| Dependency resolution time | Time from dependency raised to resolved |
| Risk closure rate | Risks closed / mitigated ÷ risks due for action |
| Resource utilisation | Allocated productive capacity ÷ available capacity; avoid treating 100% as ideal |
| Benefits realisation | Actual realised benefit ÷ approved target benefit × 100 |
| Stakeholder satisfaction | Structured score with survey scale and sample |
| Delivery predictability | Committed deliverables completed ÷ committed deliverables |

## 19. General guidance for candidates with no formal metrics

Metrics are not limited to revenue or percentages. Prompt for:
- Scale: users, records, cases, tickets, systems, regions, teams, SKUs, endpoints, campaigns.
- Speed: turnaround, processing time, cycle time, ramp time, release frequency.
- Quality: defects, rework, error rate, accuracy, audit findings, SLA.
- Reliability: uptime, incidents, recovery time, failed jobs.
- Efficiency: manual hours, steps removed, cost per task, resource use.
- Adoption: active users, feature usage, completion, repeat usage.
- Complexity: integrations, dependencies, data sources, stakeholders, migration scope.
- Ownership: decisions made, modules owned, processes designed, reviews led.
- Evidence artefacts: production systems, dashboards, runbooks, test suites, playbooks, reports, launched products.

If the candidate cannot substantiate a number, write a specific qualitative bullet rather than inventing one.
