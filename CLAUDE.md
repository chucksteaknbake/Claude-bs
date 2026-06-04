# Paraform Interview Scheduler — Instructions

## Task
Search Gmail for emails from Paraform within the last 7 days where the subject line matches "Interview scheduled for". This includes both **read and unread** emails.

For each matching email:
1. Extract the candidate's full name from the email body.
2. Extract the interview date and time from the email body.
3. **Check Google Calendar first** — if a 30-minute event titled "Interview: [Candidate Name]" already exists at that exact date and time, skip it (do not create a duplicate).
4. If no duplicate exists, create a 30-minute Google Calendar event titled "Interview: [Candidate Name]" at that date and time, marked as Free (not Busy).
5. After creating the event, mark the email as read so it is not processed redundantly in future runs.
