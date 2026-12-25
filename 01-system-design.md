# System Design

## 1. Data flow

```
(1) Collect           (2) Process            (3) Store             (4) Report
Mobile forms   ->     Scheduled scripts  ->  Relational      ->    Web API and
(offline-first)       extract, validate,     database              dashboard, monthly
                      transform              (server only)         exports
```

Field staff collect data on phones with an offline-capable form tool. Scheduled scripts pull new submissions through the platform's export interface, check and transform them, and load them into a database on the server. An aggregation step turns submissions into indicator actuals. A small web API serves those actuals to a dashboard and to the monthly coordination export.

## 2. Form design principles

1. One form per activity type, so that each submission maps to known indicators.
2. Required fields, numeric ranges and skip rules set in the form, not fixed later in cleaning.
3. People reached recorded by sex and age group (women, men, girls, boys), with persons with disabilities as a sub-count.
4. Location chosen from a list, never typed.
5. For services counted once per person (case management, for example), an anonymous person code so that repeat visits can be recognised without names.
6. Highly sensitive activities, such as gender-based violence case work, kept in a separate application with restricted access.

## 3. Database tables

| Table | One row per | Main fields |
| --- | --- | --- |
| `indicators` | Indicator | Code, wording, cluster, unit, counting rule, version |
| `targets` | Indicator, location and period | Total target and targets by sex and age group |
| `submissions_<activity>` | Form submission | Submission ID, date, location, counts by sex and age, person codes |
| `indicator_actuals` | Indicator, location and period | Achieved values by sex and age, percent of target, status |
| `etl_runs` | Script run | Start and end time, records read, loaded and rejected, errors |

## 4. Validation during processing

| Rule | Action when broken |
| --- | --- |
| Submission ID already loaded | Skip |
| Date in the future or before the project start | Reject and log |
| Location not on the list | Reject and log |
| Negative counts | Reject and log |
| Sex and age counts do not add up to the total | Load, flag for review |
| Person code missing where the counting rule needs it | Load, flag for review |

Rejected and flagged records appear on a data quality panel so the monitoring team can follow up with field staff.

## 5. Aggregation

After each load, the aggregation step recomputes actuals for the current period from all submissions, applying each indicator's counting rule (see `02-indicator-register-and-counting-rules.md`). It then calculates percent of target and a status: on track, behind, or well behind, using thresholds the team agrees in advance.

## 6. API and dashboard

| Endpoint | Purpose |
| --- | --- |
| `/api/indicators` | Indicator register |
| `/api/targets` | Targets by location and period |
| `/api/actuals` | Actuals with percent of target and status |
| `/api/actuals/cumulative` | Totals from project start |
| `/api/disaggregation` | Sex and age breakdown (restricted) |
| `/api/etl/status` | Last run, records loaded, errors (staff only) |
| `/api/exports/monthly` | Monthly coordination report in spreadsheet form |

The dashboard shows headline cards, actuals against targets by cluster and location, trends, a location map and the data quality panel.

## 7. Access roles

| Capability | Administrator | Programme staff | Coordination partners | Donor (read-only) |
| --- | --- | --- | --- | --- |
| Summary and indicator cards | Yes | Yes | Yes | Yes |
| Actuals against targets | Yes | Yes | Yes | Yes |
| Location breakdown | Yes | Yes | Yes | Aggregated only |
| Sex and age breakdown | Yes | Yes | Yes | No |
| Sensitive case-work data | Yes | Named staff only | No | No |
| Data quality and run logs | Yes | Yes | No | No |
| Manual refresh | Yes | No | No | No |

Accounts are created per person, never shared, and removed when someone leaves.

## 8. Data protection

1. The database accepts connections from the server only.
2. Traffic is encrypted, and the firewall allows only the web and administration ports.
3. Names and phone numbers are not collected in activity forms; person codes are random.
4. Sensitive case data never appear in shared views or exports.
5. Cells under five are suppressed in external exports.
6. Backups are encrypted before leaving the server and kept for a fixed period.
