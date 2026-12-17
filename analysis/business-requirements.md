# Business Requirements

TITLE: Development of a Web-based community giveaway platform using Next.js and Supabase for students and local residents
TEAM: localgrabs

## Requirements

```
# Requirements Determination

## User Requirements
1. The users can register, sign in securely with Google and sign out.
2. Administrators can manage user accounts and their assigned roles.
3. The users can find nearby free items without disclosing precise pickup locations.
4. Contributors can post and manage their own free listings.
5. Contributors can arrange a pickup and share private details only with the confirmed claimant.
6. The users can control optional data use and correct their account information.
7. Contributors can report unsafe listings or exchanges and appeal moderation decisions.
8. Moderators can resolve reports and enforce community guidelines.
9. Administrators can schedule paid local sponsorships and review aggregate results.
10. Administrators can maintain community rules and manage record retention within their permissions.
---
-1. The app will support cached browsing and queue offline changes for conflict resolution on reconnect.
-2. The app will resize uploads to 1920 pixels, cluster map markers and use private image storage with signed links.
-3. The app will support server configuration and point-in-time recovery for system administrators.
-4. The app will support English and Filipino interfaces.
-5. The app will target at least 99.5% crash-free sessions and 99% successful synchronization.
-6. The app will support explicit per-request consent before any future data resale.
-7. The app will support reviewing the 24-hour moderation service target.

## Functional Requirements
1. Account access: The system shall allow the users to create an account on first Google sign-in, return securely and sign out.
2. Account administration: The system shall allow the users to add, edit and deactivate accounts and assign roles only with administrator permission.
3. Local search: The system shall allow the users to browse as guests or members, search by keyword and filter by category and radius from 1 to 20 km with a 5 km default.
3. Approximate map: The system shall allow the users to switch between a list and map with blurred previews and a consistent offset of up to 500 m from the barangay center.
4. Publish item: The system shall allow the users to publish a free item with a title, category, description, barangay, private pickup details, one to three JPEG or WebP photos up to 5 MB each and a lifetime of 1 to 168 hours.
4. Manage item: The system shall allow the users to edit or delete their own listings, receive a two-hour expiry reminder when applicable and see expired listings leave search automatically.
5. Reserve item: The system shall allow the users to claim another contributor's available item exclusively and notify the giver in the app.
5. Decide claim: The system shall allow the users to confirm or decline claims on their items, notify the seeker and reveal the address and contact only to the confirmed seeker or reopen a declined listing.
5. Complete pickup: The system shall allow the users to mark a confirmed exchange as given from either side and see it archived after 24 hours.
6. Privacy choices: The system shall allow the users to opt into or withdraw from analytics by purpose and sponsorship notifications by sponsor independently, with both off by default.
6. Account correction: The system shall allow the users to review and correct their editable personal details.
7. Report problem: The system shall allow the users to select a report category for a listing, no-show or dispute, notify the giver in the app and receive the decision alongside the reported party.
7. Appeal decision: The system shall allow the users to see removal reasons and submit an appeal to an administrator.
8. Review reports: The system shall allow the users to review queued reports as moderators or administrators, dismiss them or remove violating listings with reasons and notify both parties.
8. Apply sanctions: The system shall allow the users to issue guideline hits with moderation permission, notifying the contributor of a warning and guideline link, then a 24-hour posting suspension, then a seven-day posting suspension with review.
8. Resolve sanctions: The system shall allow the users to see hits lapse after 90 clean days and administrators to override or clear hits on review.
9. Manage sponsorships: The system shall allow the users to administer sponsor images, headlines, external links, prices and schedules with administrator permission.
9. Display sponsorships: The system shall allow the users to see one labeled sponsored placement per 20 organic listings in the feed or map without tracking pixels and receive only opted-in sponsor notifications.
9. Aggregate reporting: The system shall allow the users to review server-counted clicks and aggregate reports as administrators for groups of at least ten consenting users without individual activity trails.
10. Community settings: The system shall allow the users to manage categories, guidelines and a 1 to 90 day listing retention period with a 30-day default as administrators.
10. Record cleanup: The system shall allow the users to run daily cleanup as system administrators, purging expired listings after retention and reports, moderation logs and soft deletions after 90 days while retaining consent records and anonymous totals.
```
