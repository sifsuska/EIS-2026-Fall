# Assignment 2: Incident Postmortem (Simulated Outage)

- **Author:** Varel Fadhillah (@VarelFadhillah)
- **NIM:** 12550312713
- **Course:** English for Information Systems (PSI221309)
- **Incident Date (Simulated):** December 22, 2026
- **Severity:** Medium (login remained available, but response times slowed noticeably)
- **Status:** Resolved

## Summary

During simulated peak course-registration traffic, the campus academic portal experienced slow login responses for 35 minutes (09:00–09:35 WIB). No student records were lost or modified, and normal response times returned once the database lookup bottleneck was resolved.

## Root-Cause Timeline (Simulated)

- **09:00 WIB:** Peak traffic begins as students sign in simultaneously for course registration.
- **09:10 WIB:** Students report login timeouts and pages taking more than 15 seconds to load.
- **09:18 WIB:** The support team inspects server logs and detects heavy CPU load on authentication queries.
- **09:26 WIB:** Investigation reveals that the active session lookup column lacks a database index, forcing full table scans on every login request.
- **09:30 WIB:** A database index is added to the session-token column and stuck sessions are cleared.
- **09:35 WIB:** Login latency drops back to normal and portal monitoring stabilizes.

## Root Cause

The authentication service queried an unindexed session table during concurrent login spikes. As hundreds of requests arrived at the same time, each query scanned the entire table, queueing new requests and exhausting database CPU capacity.

## Resolution & Preventive Action Items

1. **Maintain indexing checks:** Add an index verification step before major registration releases.
2. **Run load tests:** Simulate peak registration traffic in a staging environment a week before enrollment opens.
3. **Configure latency alerts:** Trigger an early warning when average login response time exceeds 3 seconds so the team can intervene before users hit timeouts.
