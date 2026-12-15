# Finding meeting times with calendar free and busy data

A small team needs to schedule a project review with three colleagues in different time zones. An assistant suggests Tuesday afternoon, but one colleague has a private appointment. A scheduling workflow can use free and busy information without reading the appointment details. The team still needs to check working hours, time zones and the meeting requirements before sending an invitation.

## Define the meeting

Record the meeting purpose, required attendees, optional attendees and duration. Ask the organizer to identify the acceptable date range and any deadline. A thirty-minute review and a two-hour workshop need different windows. Clarify whether preparation or travel time must be protected around the meeting.

Ask each attendee about working hours and scheduling preferences through the approved process. A gap on a calendar does not establish availability for work. Someone may have unrecorded duties or work a different shift. Record the source of any availability rule and when it was confirmed.

Choose the time zone in which the organizer will review the options. Record each attendee's relevant local zone when needed. Use named time zones supported by the calendar system rather than assuming a fixed offset for future dates. Daylight saving changes can alter the relationship between two locations.

## Request only the information needed

Ask the calendar administrator which approved tool can check availability. Google Calendar documents a freeBusy query for a set of calendars and a specified time interval. The API supports authorization scopes for free and busy access. Use the scope approved for the application and check the current documentation before implementation.

Limit the query to the calendars and dates required for the meeting. The request identifies the time interval and the calendars to examine. Check the response for errors associated with individual calendars. A missing result can indicate a permission or service problem. Treat that calendar as unknown until the issue is resolved.

Avoid collecting event titles, descriptions or locations when the task needs only availability. The organizer can often choose a time from the free intervals without knowing why a person is busy. Store any returned information according to the organization's calendar privacy rules.

If a calendar is not shared with the scheduling service, ask the attendee to provide availability through the approved route. Do not request broader calendar access merely to explain a scheduling conflict. Record the unresolved availability and keep proposed times provisional.

## Calculate candidate windows

Start with the meeting's permitted date range. Convert the relevant intervals to a common time representation using the calendar system's supported time-zone handling. Remove times outside the approved working hours for required attendees. Subtract busy intervals and any agreed buffers.

For example, suppose three required participants can meet between 10 and 12 in the organizer's zone. One is busy from 10 to 10:30, another from 11 to 11:30 and the third has no recorded conflict. For a thirty-minute meeting, 10:30 to 11 and 11:30 to 12 are candidate windows under these assumptions.

Check whether boundaries are inclusive or exclusive in the calendar interface. A meeting ending at 11 may fit directly before another event beginning at 11. If the team requires a ten-minute transition, that candidate no longer fits. Record the buffer rule and apply it consistently.

Consider overlapping busy intervals. If two events overlap, combine the occupied period before subtracting it from the available window. Counting the overlap twice can remove too much time in a calculation based on durations. Use the calendar library's interval operations where available and test with overlapping examples.

For optional attendees, decide how their availability affects ranking. The organizer may prefer a time that includes all optional participants, while a deadline may make that impossible. List the candidates and the number of optional attendees available. Keep the required-attendee constraint visible.

## Ask AI to explain options

An approved assistant can summarize candidate windows produced by the scheduling system. Provide sanitized labels and the computed intervals. Ask it to preserve the time zones and distinguish confirmed availability from unknown availability. Do not send private event details to a general drafting service.

For a fictional example, label participants A, B and C. Supply two candidate times and the constraints that led to them. Ask the assistant to explain which requirements each time meets. Check its explanation against the actual calendar calculations. A model can make a time conversion error even when the prose sounds confident.

Keep the scheduling calculation in the calendar system or tested application logic. Ask the assistant to flag an unresolved constraint rather than inventing a new working hour. If the organizer changes the meeting duration, recalculate the candidates using the new duration.

Record the version of the availability check and the time it was performed. Calendars can change while the organizer reviews the options. A candidate is a proposal based on a snapshot. Recheck availability before creating the event.

## Handle time zones and exceptions

Use a supported time-zone library or calendar interface to display each candidate in the participants' local zones. Check dates as well as clock times. A meeting late in one location can fall on the next day in another. Include the date and zone in the proposed invitation.

For meetings near a daylight saving transition, verify the conversion for the actual date. Different regions may change clocks on different dates. Ask the organizer to review the local displays before sending the invitation. Record the zone identifiers used by the application.

A recurring meeting requires additional review. A time that works this week may conflict with a monthly duty or a future holiday. Define the recurrence period and check the relevant occurrences according to the team's policy. If only a limited period was checked, tell the organizer which dates remain unverified.

A participant may be on leave or have an all-day event. Ask the calendar owner how the source represents that period in free and busy data. Do not infer the reason for the absence. If the calendar does not expose enough information to determine availability, obtain confirmation through the approved channel.

## Create the invitation

Ask the organizer to select a candidate. Recheck the required calendars and confirm any availability that was supplied manually. If a conflict appears, present the updated options. Do not silently move an existing appointment or select a different time without the organizer's authority.

Use the calendar application's supported event creation process. Enter the approved title, start, end, time zone and attendee list. Add the meeting location or approved conferencing information. Review the invitation for confidential details before sending it.

A free and busy check does not reserve the time. Another event can be created between the check and the invitation. Record the event identifier after creation and verify the stored start and end values. If the calendar service reports an error, check whether an event was created before retrying.

If the organizer authorizes an automated invitation, document the allowed calendars and attendee scope. Use the approved service identity and permissions. Keep the event creation step separate from the assistant's suggestion so that a generated sentence cannot itself authorize an invitation.

## Test the scheduling process

Use approved test calendars with fictional events. Create cases with a clear common interval, no common interval and an inaccessible calendar. Record the expected candidates and compare them with the application output. Check that an inaccessible calendar is treated as unknown.

Include a meeting spanning a date boundary for one participant. Verify the displayed date and time in each zone. Test a daylight saving transition where relevant to the supported locations. Ask another reviewer to confirm the conversion using the approved calendar interface.

Test an interval that exactly matches the meeting duration. Then add a buffer and verify that the candidate is removed when it no longer fits. Include overlapping busy periods and check that the merged interval is correct. Record the application version and the results.

Test a change between suggestion and invitation. Add a fictional conflict after the first availability check. Confirm that the final check detects it and routes the decision back to the organizer. Remove the test event according to the test environment's procedure.

## Review failures

If no common time exists, report that result with the searched date range and duration. Ask the organizer whether to expand the range, shorten the meeting or change the required attendees. Each change alters the scheduling requirements and needs the appropriate approval.

If an API request fails, record the error category and time without copying private calendar information into general logs. Ask the administrator to check authorization and service availability. Retry only according to the approved policy. An empty response after an error should never be interpreted as a completely free calendar.

When a proposed time is rejected, record whether the reason was a calendar conflict or an unrecorded preference. Ask the attendee whether a working-hours rule should be updated. Avoid recording personal reasons in the scheduling log. A simple availability constraint is usually sufficient for future planning.

## Maintain the schedule

Keep a record of the organizer's decision, final event identifier and last verification time. If the event changes, update the existing invitation through the approved process. Check the attendee list and time zone after an update. Record who authorized the change.

For recurring reviews, examine a sample of scheduling failures and cancellations. Determine whether the cause was stale availability, a conversion problem or a change in the meeting requirements. Keep the evidence restricted and record only the information needed to improve the process.

Ask the organizer to review the procedure when calendar integrations or team working hours change. Repeat the test cases affected by the change. Keep the previous results so the team can explain which version supported a particular invitation.

## Work through the interval calculation

Represent each busy period by its start and end instant. Use the calendar library's documented interpretation of the endpoints. Clip periods to the requested window and sort them by start time. Merge periods that overlap. Subtract the merged intervals from the intersection of the required participants' permitted working hours.

Consider a fictional window from 09:00 to 12:00. Participant A is busy from 09:00 to 09:45. Participant B is busy from 09:30 to 10:15 and again from 11:30 to 12:00. Participant C has no recorded busy period. The first two intervals overlap, so their union runs from 09:00 to 10:15. The remaining common interval is 10:15 to 11:30, before applying any buffers.

For a forty-five-minute meeting, several start times fit within that seventy-five-minute interval. The application can evaluate starts on an agreed grid, such as every fifteen minutes. Record the grid and time zone. If a ten-minute buffer is required before the next event, the usable end becomes 11:20 and some start times no longer fit.

Apply buffers according to the approved rule. A team may require travel time after an off-site meeting, while an ordinary remote call may need none. Do not assume a private event's location from its busy interval. Ask the attendee to provide the relevant availability constraint through the approved process.

For a meeting that crosses midnight, compare actual instants rather than only clock labels. A start of 23:45 in one zone can be the next day for another participant. Display the date in each local zone. Check the end time as well, especially when the meeting spans a time-zone transition.

## Compare candidate options transparently

Create a candidate table with start, end, organizer zone and required-attendee status. Add optional-attendee counts and any unresolved constraints. A candidate with unknown required availability should be labeled provisional. Avoid including event titles or reasons for conflicts in the table shared with the organizer.

Suppose two candidates meet all required constraints. One includes three optional attendees and the other includes one. The organizer may choose the first, provided it meets the other requirements. Record any decision to prioritize a deadline over optional attendance. A scoring rule can rank candidates consistently, but the organizer should understand the preferences built into it.

If no candidate survives, identify the constraint that prevented a match without exposing private events. For example, the required participants may have no overlapping working hours in the requested week. Ask the organizer to approve a wider range or a different duration. Recalculate and record the changed requirements.

A participant may decline the preferred slot after it is proposed. Ask for alternative availability through the approved channel. Refresh the calendar data and generate new options. Do not treat a previous free interval as a standing promise to attend.

## Review recurring events

For a weekly meeting, define the first occurrence and the period to be checked. A recurrence may encounter holidays, leave or other exceptions. Ask the organizer which conflicts require a different time and which can be handled by skipping an occurrence. Record the decision before creating a series.

Check the calendar system's recurrence behavior in the named time zone. A meeting intended for nine in the morning at the organizer's location can appear at a different local time for a colleague when daylight saving rules change. Review representative dates on both sides of the change using the calendar interface.

If a series is edited, establish whether the change applies to one occurrence, future occurrences or the entire series. Confirm that scope with the organizer. Verify the resulting invitations and record the event identifiers needed for follow-up. A change made to the wrong scope can move meetings that were already confirmed.

## Handle partial API results

Google's freebusy response can include errors for individual calendars. Inspect those errors even when the overall request succeeds. A successful HTTP response does not establish that every requested calendar returned usable information. Record which required participants remain unknown and ask the calendar owner to resolve access through the approved route.

Check the requested time bounds against the returned interval. A query ending at noon cannot establish availability for a meeting that finishes after noon. Include any approved buffers in the query range where needed. Test the calculation with an event that begins just before the window and ends inside it.

For an authorized implementation, keep credentials in the approved secret store. Limit the integration's access to the required calendar operation and accounts. Ask the administrator to review permissions when the application changes. Record the configuration and the date of the access review.

## Document a reproducible test

Use fictional events and record the expected candidate windows before running the test. Save the request range, relevant working-hour rules and the observed busy intervals. Compare the application's output with a manual calculation. Investigate discrepancies in time conversion, interval merging and buffer application.

Ask a second reviewer to repeat one case using the same inputs. Include a case with an inaccessible calendar and one with a boundary conflict. Record the result and application version. If a correction changes the interval logic, rerun the earlier passing cases as well as the failing example.

## Verify the invitation details

Before creating the event, review the attendee list with the organizer. Similar names can refer to different accounts. Use the approved directory to confirm the intended address where necessary. An availability result for one account cannot establish availability for another.

Check whether the organizer wants a location or conferencing link. Use the organization's approved method for generating meeting information. Do not include an internal document link unless the intended recipients are authorized to open it. Review the event visibility and any notification settings with the organizer before sending.

After creation, reopen the event using the stored identifier. Compare the start and end with the selected candidate. Check the time zone and recurrence settings. If the system supports different notification choices, verify that the recorded choice matches the organizer's instruction. Record the result of the check.

If a participant later reports an incorrect time, inspect the stored event and its local display. A correct instant can appear at different clock times in different zones. A wrong zone selected during creation can produce a different instant. Ask the organizer to approve any correction and verify the updated invitation.

## Review scheduling information in reports

A scheduling report can describe the number of proposals accepted or the time needed to find a slot. Define the unit before counting. A meeting with three rejected proposals is one meeting request and three rejected proposals. Keep those quantities separate when examining the process.

For a sample of delayed requests, record whether the delay came from missing access, limited working hours or a change in requirements. Use broad categories where possible. Avoid retaining private reasons for an attendee's unavailability. Ask the organizer whether the recorded category accurately describes the scheduling problem.

If a calendar integration changes, compare the same fictional cases before and after the update. Check the computed instants and the local displays. A change in the calendar library can affect how ambiguous local times are handled. Record the version and any rule used to resolve an ambiguous time.

For an operational review, assign ownership of unresolved permission errors. Ask the calendar administrator to confirm whether access is intended and whether the integration should be changed. Do not expand access to resolve an individual meeting without the appropriate approval. Provide a manual scheduling route when the approved tool cannot determine availability.

## Prepare a handoff

Give the next scheduler the meeting requirements, confirmed candidate and last check time. Include the event identifier if an invitation has already been created. Record any unresolved response from a required attendee. The next scheduler can refresh the availability data before making another proposal.

Keep a record of changes to the requirements. If a meeting was shortened from sixty to thirty minutes, the new candidate set may differ substantially. Preserve the organizer's approval and the date of the change. This makes the final decision understandable without exposing the contents of private appointments.

For a recurring invitation, record which future dates were checked and when the next review is due. If the organizer accepts occasional conflicts, document the exception rule. Ask a colleague to verify the first occurrence and one occurrence near a time-zone change. Keep the review attached to the series identifier.

For an API review, inspect the returned calendar identifiers against the requested list. If three calendars were requested and only two usable results appear, mark the third unknown. Check the error associated with that entry and refer it to the administrator. A proposed slot based on the other two calendars cannot be described as confirmed for all three.

## See also

- [Reviewing AI meeting recaps in Microsoft Teams](Reviewing-AI-meeting-recaps-in-Microsoft-Teams.md)

## References

- Google. (n.d.). [Freebusy: query](https://developers.google.com/workspace/calendar/api/v3/reference/freebusy/query). Google Calendar API.
- Google. (n.d.). [Events](https://developers.google.com/workspace/calendar/api/guides/events). Google Calendar API.
