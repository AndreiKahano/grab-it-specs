# Use Case Model

TITLE: Development of a Web-based community giveaway platform using Next.js and Supabase for students and local residents
TEAM: localgrabs

## Diagram

```
# Use case diagram

## Use cases
A. Access account
    a. Verify Google identity
B. Manage accounts and roles
C. Discover free items
    b. Show approximate pickup areas
    c. Filter results
    o. Display a sponsored placement
D. Manage free listings
    d. Validate a listing
    e. Notify the giver of approaching expiry
E. Arrange pickup
    f. Reserve an available item
    g. Notify the giver
    h. Confirm and disclose pickup details
    i. Decline and reopen the listing
    j. Complete the handoff
F. Manage privacy and account details
G. Report problems and appeal decisions
    k. Submit an appeal
H. Moderate listings and resolve reports
    l. Notify both parties
    m. Apply a guideline hit
    n. Review a sanction
I. Manage local sponsorships and results
    p. Review aggregate results
J. Manage community rules and retention
    q. Purge eligible records

## Actors
1. Guest
2. Contributor
3. Moderator
4. Administrator
5. System administrator
6. Google Sign-In

## Generalizations

## Communications
1 -> {A, C, o}
2 -> {A, C, D, E, F, G, o}
3 -> {A, C, D, E, F, G, H, o}
a <- 6
A <- {4, 5}
B <- {4, 5}
C <- {4, 5}
D <- {4, 5}
E <- {4, 5}
F <- {4, 5}
G <- {4, 5}
H <- {4, 5}
I <- {4, 5}
J <- {4, 5}
k <- {4, 5}
n <- {4, 5}
o <- {4, 5}
p <- {4, 5}
q <- 5

## Relationships
A -> a
C -> b
c <- C
d <- D
e <- D
E -> {f, g}
h <- E
i <- E
j <- E
k <- G
H -> l
m <- H
n <- H
o <- C
p <- I
q <- J

## Specifications
A:
- pre-condition: The user can reach the sign-in page.
- post-condition: The user has an active session or has signed out.
- exception: If Google rejects authentication, then show a retry option on the sign-in page.
B:
- pre-condition: An authorized administrator has signed in.
- post-condition: The selected account and role reflect the approved change.
- exception: If permission is missing, then show an access warning on the accounts page.
C:
- pre-condition: The visitor has selected a search area.
- post-condition: The visitor sees matching available items with approximate locations.
- exception: If no items match, then show a filter reset option on the results page.
D:
- pre-condition: The contributor has signed in and can post.
- post-condition: The listing reflects the owner's change and expired items no longer appear in search.
- exception: If an image exceeds 5 MB, then show the size limit on the listing form.
E:
- pre-condition: The seeker has signed in and another contributor's listing is available.
- post-condition: A confirmed pickup is marked given or a declined item becomes available again.
- exception: If another seeker reserves the item first, then show its unavailable status on the listing.
- exception: If the giver declines, then show a decline notice in the seeker's notifications and reopen the listing.
F:
- pre-condition: The account holder has signed in.
- post-condition: The account reflects the corrected details and current consent choices.
- exception: If a change fails, then show the last saved settings and a retry option on the privacy page.
G:
- pre-condition: The contributor has signed in and can identify a listing, exchange or moderation decision.
- post-condition: The report or appeal is queued for review.
- exception: If a report lacks a category, then show the required choices on the report form.
H:
- pre-condition: An authorized reviewer has opened a pending report.
- post-condition: The decision is recorded and both parties receive a notice.
- exception: If another reviewer has resolved the report, then show the existing decision in the review queue.
I:
- pre-condition: An administrator has signed in and has a local sponsor's placement details.
- post-condition: The system schedules the placement and limits reporting to eligible aggregates.
- exception: If fewer than ten consenting users qualify, then show a privacy threshold notice on the results page.
J:
- pre-condition: An administrator has permission for the selected maintenance action.
- post-condition: The system applies the saved rules and retains protected records.
- exception: If retention falls outside 1 to 90 days, then show the valid range on the settings page.

## Basic flow
A:
1. The user selects Google sign-in. -> Google requests identity verification.
2. The user verifies the account. -> The system creates a first-time account or opens the existing session.
3. The user signs out. -> The system ends the session.
B:
1. The administrator opens account management. -> The system lists accounts and roles.
2. The administrator adds, edits or deactivates an account and sets its role. -> The system verifies permission and saves the change.
C:
1. The visitor opens nearby listings. -> The system shows blurred previews within 5 km and offsets each barangay center consistently by up to 500 m.
2. The visitor enters keywords, chooses a category and adjusts the radius within 1 to 20 km. -> The system filters available items.
3. The visitor switches between list and map views. -> The system preserves the approximate locations and shows one labeled scheduled sponsor per 20 organic listings when available.
D:
1. The contributor enters the title, category, description, barangay and private pickup details. -> The system separates private details from public fields.
2. The contributor adds one to three JPEG or WebP images and selects 1 to 168 hours. -> The system checks each image against the 5 MB limit and validates the expiry.
3. The contributor publishes the item. -> The system lists it for free, schedules an in-app reminder two hours before expiry when possible and hides it at expiry.
4. The owner edits or deletes the listing. -> The system checks ownership and updates the public results.
E:
1. The seeker claims the item. -> {"The system reserves it exclusively.","The giver receives an in-app notice."}
2. The giver confirms the claim. -> {"The seeker receives an in-app decision.","Only the confirmed seeker sees the address and contact details."}
3. Either participant marks the pickup as given. -> The system closes the listing and archives it after 24 hours.
F:
1. The account holder opens privacy settings. -> The system displays editable details and separate choices for analytics purposes and individual sponsors, initially off.
2. The account holder corrects details and grants or withdraws selected permissions. -> The system saves the changes and applies each choice independently.
G:
1. The contributor chooses a listing or pickup and reports a violation, no-show or dispute. -> The system displays report categories.
2. The contributor selects a category and submits the report. -> The system queues the report and notifies the giver in the app.
3. The affected contributor opens a removal decision and appeals it. -> The system shows the reason and routes the appeal to an administrator.
H:
1. The moderator opens a queued report. -> The system displays the listing and reported concern.
2. The moderator dismisses the report or removes the listing with a reason. -> The system records the decision and notifies both parties in the app.
3. The moderator issues a warranted hit. -> The system notifies the contributor of a warning with a guideline link, a second-hit 24-hour posting suspension or a third-hit seven-day posting suspension with review.
4. The administrator reviews an appeal. -> The system applies the decision to retain, override or clear hits and expires remaining hits after 90 clean days.
I:
1. The administrator enters the sponsor image, headline, external link, price and schedule. -> The system saves the paid placement for eligible feed and map slots.
2. The administrator activates the placement. -> The system limits alerts to opted-in users and counts clicks on the server without tracking pixels or individual activity trails.
3. The administrator opens reporting. -> The system shows aggregate results for groups of at least ten consenting users.
J:
1. The administrator edits categories, guidelines and the listing retention period. -> The system validates the settings and uses 30 days by default.
2. The system administrator runs the daily purge. -> The system removes expired listings after retention and deletes reports, moderation logs and soft-deleted rows after 90 days.
3. The system administrator checks the result. -> The system confirms that consent records and anonymous totals remain.
```
