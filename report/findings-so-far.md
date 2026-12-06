# Findings so far (working notes)

Environment: Windows, Chrome (add version), Postman desktop. Dates: 06-12-2026 IST.
Site: automationintesting.online. API: restful-booker.herokuapp.com.

## Bugs and findings (own testing)

### BUG-01 | UX | Unhelpful validation message on booking form
Steps: open /reservation/1, fill booking form with an invalid phone, submit.
Actual: error "size must be between 11 and 21" with no field name, shown as a block under the form.
Expected: message next to the phone field saying what is wrong.
Severity: Low. Priority: Medium. Evidence: evidence/BUG-01_*.png

### BUG-02 | UI | Wrong plural in price summary
Actual: "£100 x 1 nights". Expected: "1 night". Severity: Low. Evidence: evidence/BUG-02_*.png

### BUG-03 | UX | No client-side validation
Actual: invalid email (e.g. "gvhv") is sent to the server and rejected with 400 only after a round trip.
Expected: field-level validation before submit. Severity: Low. Evidence: evidence/BUG-03_*.png

### BUG-04 | UX / robustness | Endless spinner on booking page
Steps: open /reservation/1 and wait.
Actual: spinner for 45+ minutes. Network shows all requests finished (200/204). Console shows "No issues".
Expected: calendar loads, or an error message with retry. Intermittent: same page booked fine at 15:15.
Severity: Major. Priority: High. Evidence: BUG-04_spinner.png, BUG-04_console.png

### BUG-05 | API | Failed login returns 200 OK
Request: POST /auth {"username":"admin","password":"wrongpass"} and POST /auth {}
Actual: 200 OK, body {"reason":"Bad credentials"}.
Expected: 401 (or 400/403). Docs describe only the success case.
Severity: Medium. Evidence: BUG-05_auth_wrong_password.png, BUG-05_auth_empty_body.png

### BUG-06 | API | PUT on a missing booking returns 405
Request: PUT /booking/99999999 with a valid token.
Actual: 405 Method Not Allowed, plain-text body.
Expected: 404 Not Found. Severity: Medium. Evidence: API_put_missing_booking_405.png

### BUG-07 (candidate, reproduce first) | Functional | URL dates and page dates disagree
URL /reservation/1?checkin=2026-12-06&checkout=2026-12-07 (1 night) but page shows calendar "Selected" 1 Dec to 9 Dec and "£50 x 9 nights = £450".
Earlier same URL showed 1 night. Evidence: BUG-07_url_1night_page_9nights.png. Reproduce before reporting.

### BUG-08 (candidate) | Functional | Phone accepts letters
Phone "jghghvvvvvvvvvvg" (16 chars): only the email error appears, no phone format error. Rule seen is only length 11-21. 10-digit number 7565664656 rejected as too short.
Evidence: BUG-08_phone_letters_*.png, BUG-01_phone_10digits_rejected.png

## Authentication findings (checked in Postman)
| Case | Status | Body |
|---|---|---|
| Valid credentials | 200 | token |
| Wrong password | 200 | {"reason":"Bad credentials"} |
| Empty body | 200 | {"reason":"Bad credentials"} |
| PUT, no token | 403 | Forbidden |
| PUT, stale token | 403 | Forbidden (same as no token) |
| PUT, fresh token (Cookie) | 200 | updated booking |
| PUT, Basic auth | 200 | updated booking |
Notes: expired and missing tokens give the same 403, so a client cannot tell them apart. The docs do not mention token expiry.

## Other observations
- GET /booking returns every booking (62 KB, over a thousand ids) with no paging.
- Error bodies (404, 403, 405) are plain text, not JSON.
- GET /ping returns 201 Created; docs list both "200" and "201".
- DELETE returns 201 Created; matches docs example.
- Shared environment resets within minutes: booking 2189 and 643 disappeared. Chained flow creates its own data.
- Chain run (Postman Runner): 02, 08, 09, 11, 12, 13, 14, 15 all passed, avg 405 ms.

## Still to verify (do not report until reproduced)
- Past dates selectable in the calendar (does the booking go through?)
- Footer and breadcrumb links
- Single room "Max 2 Guests" and "Accessible" vs the room JSON
- Hidden £25 cleaning fee and £15 service fee vs home page price
- Booking filters (checkin, checkout, firstname) and XML Accept header vs docs
