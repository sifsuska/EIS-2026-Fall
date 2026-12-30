# Assignment 2 - Incident Postmortem (Simulated Outage)
- Name: Awwal Rahmadillah Putra
- NIM: 12550314970
- GitHub: awwalrahmadillahputra
- Scenario: Simulated campus course registration portal slowdown

## Incident Summary
On the opening morning of add/drop week (simulated date: Monday, December 14, 2026), the campus Course Registration Portal experienced severe slowdowns and intermittent HTTP 504 gateway timeouts for 47 minutes, from 08:02 to 08:49 WIB. Peak login traffic reached roughly 1,400 concurrent students attempting to view open class quotas and submit course selections.

No enrollment records were lost or duplicated because failed registration requests rolled back inside database transactions. However, most students could not load their course schedule page until the fix rolled out.

## Impact
- **Affected Users:** Students logging in during the first morning registration window and academic advisors checking live class rosters.
- **User-Facing Symptoms:** Course search took 18 to 35 seconds to load, and roughly 40% of enrollment submissions timed out.
- **Data Integrity:** Intact. A post-incident audit found zero partial enrollments or overfilled class quotas.

## Timeline (WIB, Simulated)
- **07:55** - Scheduled add/drop window opens; traffic climbs quickly from ~120 to ~900 active sessions.
- **08:02** - Monitoring alerts trigger for response latency above 5 seconds and rising database CPU usage (94%).
- **08:08** - Students report 504 timeout errors; many refresh the page repeatedly, adding more load.
- **08:15** - IT support publishes a short banner notice asking students to wait before retrying submissions.
- **08:22** - Database slow-query log points to repeated `COUNT(*)` seat-check queries scanning the full `enrollments` table.
- **08:34** - Team applies a composite index on `(semester_id, course_id)` and enables a 10-second cache for displayed seat counts.
- **08:42** - Queued PHP workers drain and average response time drops back below 800 ms.
- **08:49** - Portal returns to normal operation; incident officially resolved.
- **09:05** - Follow-up verification confirms class quotas and enrollment logs match submitted receipts.

## Root Cause
Two issues combined under peak load:
1. **Missing Composite Index:** The seat-availability query filtered rows by both `semester_id` and `course_id`, but the table only had an index on `student_id`. As a result, every page refresh triggered a full table scan.
2. **Database Connection Saturation:** The database connection pool on the application server was capped at 50 connections. Once slow `COUNT(*)` queries held connections open for several seconds each, new login and enrollment requests backed up and timed out.

## Resolution
1. Added a composite index on `enrollments (semester_id, course_id)` so seat-count lookups stopped scanning the entire table.
2. Cached public seat-count summaries for 10 seconds to shield the database from repeated refreshes while keeping final submission checks strictly transactional.
3. Cleared stalled worker processes and confirmed response latency stabilized below 1 second under remaining traffic.

## Preventive Action Items
| Action Item | Owner | Target |
| :--- | :--- | :--- |
| Run load tests at 2x expected peak traffic one week before registration | QA & Dev Team | Before next semester |
| Add slow-query logging alerts (threshold: > 1 second) on staging and production | Database Admin | Within 2 weeks |
| Require index review on every query touching high-growth tables | Backend Team | Ongoing code review |
| Prepare a clearer status banner so students see queue updates instead of hammering refresh | IT Support | Within 1 week |

## Key Takeaway
Technical fixes stopped the outage, but clear communication helped contain the spike while the fix was still in progress. Posting a plain, honest status update telling students their earlier submissions were safe reduced panic refreshes and lowered database load before the index went live.
