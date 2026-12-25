# Implementation Roadmap

## 1. Phases

| Phase | Name | Main deliverables | Indicative timing | Lead |
| --- | --- | --- | --- | --- |
| 1 | Mobile data collection | Forms built and tested offline, user accounts, export set up | Weeks 1 to 2 | Monitoring team |
| 2 | Server and database | Server provisioned, firewall set, database schema created | Weeks 2 to 3 | Developer |
| 3 | Processing scripts | Extract, validate and load scripts for each form, scheduled runs, aggregation | Weeks 3 to 4 | Developer |
| 4 | API | Endpoints, sign-in and roles, HTTPS, services set to restart on failure | Weeks 4 to 5 | Developer |
| 5 | Dashboard | Indicator cards, targets view, trends, map, data quality panel, exports | Weeks 5 to 7 | Developer |
| 6 | Testing | Technical end-to-end test and field test with staff | Weeks 7 to 8 | Monitoring team and developer |
| 7 | Go-live and handover | Live data, first monthly export, staff trained, operating procedures signed off | Week 8 | Monitoring lead |

An interim spreadsheet tracker can carry reporting until the dashboard goes live. Keep its structure identical to the indicator register so that the switch is simple.

## 2. Testing

Run two tracks.

Technical test. Enter a known set of test submissions covering every form, including records that should be rejected. Check that each record is loaded, rejected or flagged as expected, that actuals match a hand calculation, and that each role sees only what it should.

Field test. Ask field staff in one location to use the forms for a week, including in areas with poor connectivity. Record problems with wording, skip rules and syncing, and fix them before scale-up.

Go-live criteria: all test cases pass; actuals match hand calculations for every indicator; field staff can submit offline and sync; the backup and restore procedure has been tried once; roles have been checked.

## 3. Monthly operations

| When | Task | Who |
| --- | --- | --- |
| Daily | Check that scheduled runs finished and review rejected records | Monitoring officer |
| Weekly | Review recent submissions for blanks, outliers and mismatched totals | Monitoring assistant |
| Monthly | Download and check the coordination export against the form platform | Monitoring officer |
| Monthly | Review indicators behind target with the programme manager | Monitoring officer and programme manager |
| Quarterly | Review script logs and update indicator mappings if codes change | Developer |
| End of project | Export all data, archive securely, close accounts | Monitoring lead |

## 4. Risks

| Risk | Likelihood | Response |
| --- | --- | --- |
| Poor connectivity delays submissions | High | Offline-first forms that queue and sync later |
| Entry errors in sex and age counts | High | Form constraints and a weekly check |
| Export interface limits records per request | Medium | Page through results in the scripts |
| Breach of sensitive case data | Medium | Separate application, restricted roles, no exposure in shared views |
| Server downtime | Low | Automatic restart; staff keep access to the form platform |
| Indicator codes change during the project | Low | Version codes in the register |
| Staff turnover | Medium | Personal accounts, written procedures, handover training |

## 5. Troubleshooting

| Problem | First checks |
| --- | --- |
| Dashboard does not load | Server status, web service status, certificate expiry |
| Figures not updating | Submissions visible on the form platform; last run time and errors on the status panel |
| Form will not sync | Device connectivity, app version, user account active |
| Monthly export looks wrong | Correct month selected; compare with a sample of records |
| New staff need access | Create personal accounts on the form platform and dashboard with the right role |
| Suspected data breach | Disable the account, preserve logs, inform the data protection focal point the same day |
