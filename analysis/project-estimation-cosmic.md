# Project Estimation (COSMIC)

TITLE: Development of a Web-based community giveaway platform using Next.js and Supabase for students and local residents
TEAM: localgrabs

## Estimate

```
# Project Estimation (Target)
grab-it

## Data List
Data Group
Accounts and roles
Google identities
Free listings
Pickup claims
Consent records
Reports and appeals
Guideline hits and sanctions
In-app notifications
Sponsorships
Anonymous engagement totals
Listing categories
Community rules and retention settings

## Process List
Process,Functional Process,Layer,Trigger,User
Access account,Register account,Back-end,First verified sign-in,Web or Android client
Access account,Register account on Android,Front-end (Android),First verified sign-in,Guest
Access account,Register account on Web,Front-end (Web),First verified sign-in,Guest
Access account,Sign in,Back-end,Returning sign-in,Web or Android client
Access account,Sign in on Android,Front-end (Android),Returning sign-in,Account holder
Access account,Sign in on Web,Front-end (Web),Returning sign-in,Account holder
Access account,Sign out,Back-end,Sign-out request,Web or Android client
Access account,Sign out on Android,Front-end (Android),Sign-out request,Account holder
Access account,Sign out on Web,Front-end (Web),Sign-out request,Account holder
Access account: Verify Google identity,Verify identity,Back-end,Google sign-in request,Web or Android client
Access account: Verify Google identity,Verify identity on Android,Front-end (Android),Google sign-in request,Account holder
Access account: Verify Google identity,Verify identity on Web,Front-end (Web),Google sign-in request,Account holder
Manage accounts and roles,List accounts,Back-end,Account list request,Web or Android client
Manage accounts and roles,List accounts on Android,Front-end (Android),Account list request,Administrator
Manage accounts and roles,List accounts on Web,Front-end (Web),Account list request,Administrator
Manage accounts and roles,Add account,Back-end,Account creation request,Web or Android client
Manage accounts and roles,Add account on Android,Front-end (Android),Account creation request,Administrator
Manage accounts and roles,Add account on Web,Front-end (Web),Account creation request,Administrator
Manage accounts and roles,Edit account,Back-end,Account details change,Web or Android client
Manage accounts and roles,Edit account on Android,Front-end (Android),Account details change,Administrator
Manage accounts and roles,Edit account on Web,Front-end (Web),Account details change,Administrator
Manage accounts and roles,Deactivate account,Back-end,Deactivation request,Web or Android client
Manage accounts and roles,Deactivate account on Android,Front-end (Android),Deactivation request,Administrator
Manage accounts and roles,Deactivate account on Web,Front-end (Web),Deactivation request,Administrator
Manage accounts and roles,Assign role,Back-end,Role change request,Web or Android client
Manage accounts and roles,Assign role on Android,Front-end (Android),Role change request,Administrator
Manage accounts and roles,Assign role on Web,Front-end (Web),Role change request,Administrator
Discover free items,Browse local items,Back-end,Nearby listing request,Web or Android client
Discover free items,Browse local items on Android,Front-end (Android),Nearby listing request,Visitor
Discover free items,Browse local items on Web,Front-end (Web),Nearby listing request,Visitor
Discover free items: Show approximate pickup areas,Show protected locations,Back-end,Map or list request,Web or Android client
Discover free items: Show approximate pickup areas,Show protected locations on Android,Front-end (Android),Map or list request,Visitor
Discover free items: Show approximate pickup areas,Show protected locations on Web,Front-end (Web),Map or list request,Visitor
Discover free items: Filter results,Search available items,Back-end,Search criteria submitted,Web or Android client
Discover free items: Filter results,Search available items on Android,Front-end (Android),Search criteria submitted,Visitor
Discover free items: Filter results,Search available items on Web,Front-end (Web),Search criteria submitted,Visitor
Discover free items: Display a sponsored placement,Serve scheduled placement,Back-end,Eligible listing batch requested,Web or Android client
Discover free items: Display a sponsored placement,Serve scheduled placement on Android,Front-end (Android),Eligible listing batch requested,Visitor
Discover free items: Display a sponsored placement,Serve scheduled placement on Web,Front-end (Web),Eligible listing batch requested,Visitor
Discover free items: Display a sponsored placement,Count sponsor click,Back-end,Sponsor link selected,Web or Android client
Discover free items: Display a sponsored placement,Count sponsor click on Android,Front-end (Android),Sponsor link selected,Visitor
Discover free items: Display a sponsored placement,Count sponsor click on Web,Front-end (Web),Sponsor link selected,Visitor
Manage free listings,Publish item,Back-end,New listing submitted,Web or Android client
Manage free listings,Publish item on Android,Front-end (Android),New listing submitted,Contributor
Manage free listings,Publish item on Web,Front-end (Web),New listing submitted,Contributor
Manage free listings,Edit item,Back-end,Listing revision submitted,Web or Android client
Manage free listings,Edit item on Android,Front-end (Android),Listing revision submitted,Contributor
Manage free listings,Edit item on Web,Front-end (Web),Listing revision submitted,Contributor
Manage free listings,Delete item,Back-end,Deletion requested,Web or Android client
Manage free listings,Delete item on Android,Front-end (Android),Deletion requested,Contributor
Manage free listings,Delete item on Web,Front-end (Web),Deletion requested,Contributor
Manage free listings,Expire item,Back-end,Listing lifetime elapsed,Clock
Manage free listings: Validate a listing,Check listing submission,Back-end,Listing submitted for checking,Web or Android client
Manage free listings: Validate a listing,Check listing submission on Android,Front-end (Android),Listing submitted for checking,Contributor
Manage free listings: Validate a listing,Check listing submission on Web,Front-end (Web),Listing submitted for checking,Contributor
Manage free listings: Notify the giver of approaching expiry,Send expiry reminder,Back-end,Two hours remain before expiry,Clock
Manage free listings: Notify the giver of approaching expiry,Send expiry reminder on Android,Front-end (Android),Two hours remain before expiry,Back-end
Manage free listings: Notify the giver of approaching expiry,Send expiry reminder on Web,Front-end (Web),Two hours remain before expiry,Back-end
Arrange pickup,Review pickup request,Back-end,Pending claim opened,Web or Android client
Arrange pickup,Review pickup request on Android,Front-end (Android),Pending claim opened,Giver
Arrange pickup,Review pickup request on Web,Front-end (Web),Pending claim opened,Giver
Arrange pickup: Reserve an available item,Claim item,Back-end,Claim requested,Web or Android client
Arrange pickup: Reserve an available item,Claim item on Android,Front-end (Android),Claim requested,Seeker
Arrange pickup: Reserve an available item,Claim item on Web,Front-end (Web),Claim requested,Seeker
Arrange pickup: Notify the giver,Send claim notice,Back-end,Reservation accepted,Seeker
Arrange pickup: Notify the giver,Send claim notice on Android,Front-end (Android),Reservation accepted,Back-end
Arrange pickup: Notify the giver,Send claim notice on Web,Front-end (Web),Reservation accepted,Back-end
Arrange pickup: Confirm and disclose pickup details,Confirm pickup,Back-end,Claim confirmed,Web or Android client
Arrange pickup: Confirm and disclose pickup details,Confirm pickup on Android,Front-end (Android),Claim confirmed,Giver
Arrange pickup: Confirm and disclose pickup details,Confirm pickup on Web,Front-end (Web),Claim confirmed,Giver
Arrange pickup: Confirm and disclose pickup details,Retrieve confirmed details,Back-end,Confirmed pickup opened,Web or Android client
Arrange pickup: Confirm and disclose pickup details,Retrieve confirmed details on Android,Front-end (Android),Confirmed pickup opened,Seeker
Arrange pickup: Confirm and disclose pickup details,Retrieve confirmed details on Web,Front-end (Web),Confirmed pickup opened,Seeker
Arrange pickup: Decline and reopen the listing,Reopen declined item,Back-end,Claim declined,Web or Android client
Arrange pickup: Decline and reopen the listing,Reopen declined item on Android,Front-end (Android),Claim declined,Giver
Arrange pickup: Decline and reopen the listing,Reopen declined item on Web,Front-end (Web),Claim declined,Giver
Arrange pickup: Complete the handoff,Mark item given,Back-end,Handoff completed,Web or Android client
Arrange pickup: Complete the handoff,Mark item given on Android,Front-end (Android),Handoff completed,Pickup participant
Arrange pickup: Complete the handoff,Mark item given on Web,Front-end (Web),Handoff completed,Pickup participant
Arrange pickup: Complete the handoff,Archive completed exchange,Back-end,24 hours elapsed after handoff,Clock
Manage privacy and account details,View account choices,Back-end,Privacy settings opened,Web or Android client
Manage privacy and account details,View account choices on Android,Front-end (Android),Privacy settings opened,Account holder
Manage privacy and account details,View account choices on Web,Front-end (Web),Privacy settings opened,Account holder
Manage privacy and account details,Correct personal details,Back-end,Correction submitted,Web or Android client
Manage privacy and account details,Correct personal details on Android,Front-end (Android),Correction submitted,Account holder
Manage privacy and account details,Correct personal details on Web,Front-end (Web),Correction submitted,Account holder
Manage privacy and account details,Change analytics permission,Back-end,Purpose choice changed,Web or Android client
Manage privacy and account details,Change analytics permission on Android,Front-end (Android),Purpose choice changed,Account holder
Manage privacy and account details,Change analytics permission on Web,Front-end (Web),Purpose choice changed,Account holder
Manage privacy and account details,Change sponsor permission,Back-end,Sponsor choice changed,Web or Android client
Manage privacy and account details,Change sponsor permission on Android,Front-end (Android),Sponsor choice changed,Account holder
Manage privacy and account details,Change sponsor permission on Web,Front-end (Web),Sponsor choice changed,Account holder
Report problems and appeal decisions,Report problem,Back-end,Report submitted,Web or Android client
Report problems and appeal decisions,Report problem on Android,Front-end (Android),Report submitted,Contributor
Report problems and appeal decisions,Report problem on Web,Front-end (Web),Report submitted,Contributor
Report problems and appeal decisions,View decision,Back-end,Moderation decision requested,Web or Android client
Report problems and appeal decisions,View decision on Android,Front-end (Android),Moderation decision requested,Contributor
Report problems and appeal decisions,View decision on Web,Front-end (Web),Moderation decision requested,Contributor
Report problems and appeal decisions: Submit an appeal,Lodge appeal,Back-end,Appeal submitted,Web or Android client
Report problems and appeal decisions: Submit an appeal,Lodge appeal on Android,Front-end (Android),Appeal submitted,Contributor
Report problems and appeal decisions: Submit an appeal,Lodge appeal on Web,Front-end (Web),Appeal submitted,Contributor
Moderate listings and resolve reports,Read review queue,Back-end,Pending reports requested,Web or Android client
Moderate listings and resolve reports,Read review queue on Android,Front-end (Android),Pending reports requested,Moderator
Moderate listings and resolve reports,Read review queue on Web,Front-end (Web),Pending reports requested,Moderator
Moderate listings and resolve reports,Dismiss report,Back-end,Dismissal submitted,Web or Android client
Moderate listings and resolve reports,Dismiss report on Android,Front-end (Android),Dismissal submitted,Moderator
Moderate listings and resolve reports,Dismiss report on Web,Front-end (Web),Dismissal submitted,Moderator
Moderate listings and resolve reports,Remove violating item,Back-end,Removal reason submitted,Web or Android client
Moderate listings and resolve reports,Remove violating item on Android,Front-end (Android),Removal reason submitted,Moderator
Moderate listings and resolve reports,Remove violating item on Web,Front-end (Web),Removal reason submitted,Moderator
Moderate listings and resolve reports: Notify both parties,Deliver decision,Back-end,Report resolved,Moderator
Moderate listings and resolve reports: Notify both parties,Deliver decision on Android,Front-end (Android),Report resolved,Back-end
Moderate listings and resolve reports: Notify both parties,Deliver decision on Web,Front-end (Web),Report resolved,Back-end
Moderate listings and resolve reports: Apply a guideline hit,Issue guideline hit,Back-end,Violation sanctioned,Web or Android client
Moderate listings and resolve reports: Apply a guideline hit,Issue guideline hit on Android,Front-end (Android),Violation sanctioned,Moderator
Moderate listings and resolve reports: Apply a guideline hit,Issue guideline hit on Web,Front-end (Web),Violation sanctioned,Moderator
Moderate listings and resolve reports: Apply a guideline hit,Expire clean period hits,Back-end,90 clean days elapsed,Clock
Moderate listings and resolve reports: Review a sanction,Review appeal,Back-end,Sanction review requested,Web or Android client
Moderate listings and resolve reports: Review a sanction,Review appeal on Android,Front-end (Android),Sanction review requested,Administrator
Moderate listings and resolve reports: Review a sanction,Review appeal on Web,Front-end (Web),Sanction review requested,Administrator
Moderate listings and resolve reports: Review a sanction,Resolve sanction,Back-end,Override or clearance submitted,Web or Android client
Moderate listings and resolve reports: Review a sanction,Resolve sanction on Android,Front-end (Android),Override or clearance submitted,Administrator
Moderate listings and resolve reports: Review a sanction,Resolve sanction on Web,Front-end (Web),Override or clearance submitted,Administrator
Manage local sponsorships and results,Save sponsorship,Back-end,Placement submitted,Web or Android client
Manage local sponsorships and results,Save sponsorship on Android,Front-end (Android),Placement submitted,Administrator
Manage local sponsorships and results,Save sponsorship on Web,Front-end (Web),Placement submitted,Administrator
Manage local sponsorships and results,Activate sponsorship,Back-end,Placement activated,Web or Android client
Manage local sponsorships and results,Activate sponsorship on Android,Front-end (Android),Placement activated,Administrator
Manage local sponsorships and results,Activate sponsorship on Web,Front-end (Web),Placement activated,Administrator
Manage local sponsorships and results,Notify opted-in accounts,Back-end,Sponsor alert due,Administrator
Manage local sponsorships and results,Notify opted-in accounts on Android,Front-end (Android),Sponsor alert due,Back-end
Manage local sponsorships and results,Notify opted-in accounts on Web,Front-end (Web),Sponsor alert due,Back-end
Manage local sponsorships and results: Review aggregate results,Release eligible totals,Back-end,Aggregate results requested,Web or Android client
Manage local sponsorships and results: Review aggregate results,Release eligible totals on Android,Front-end (Android),Aggregate results requested,Administrator
Manage local sponsorships and results: Review aggregate results,Release eligible totals on Web,Front-end (Web),Aggregate results requested,Administrator
Manage community rules and retention,Maintain categories,Back-end,Category change submitted,Web or Android client
Manage community rules and retention,Maintain categories on Android,Front-end (Android),Category change submitted,Administrator
Manage community rules and retention,Maintain categories on Web,Front-end (Web),Category change submitted,Administrator
Manage community rules and retention,Maintain guidelines,Back-end,Guideline change submitted,Web or Android client
Manage community rules and retention,Maintain guidelines on Android,Front-end (Android),Guideline change submitted,Administrator
Manage community rules and retention,Maintain guidelines on Web,Front-end (Web),Guideline change submitted,Administrator
Manage community rules and retention,Set listing retention,Back-end,Retention interval submitted,Web or Android client
Manage community rules and retention,Set listing retention on Android,Front-end (Android),Retention interval submitted,Administrator
Manage community rules and retention,Set listing retention on Web,Front-end (Web),Retention interval submitted,Administrator
Manage community rules and retention: Purge eligible records,Purge eligible records,Back-end,Daily cleanup initiated,Web or Android client
Manage community rules and retention: Purge eligible records,Purge eligible records on Android,Front-end (Android),Daily cleanup initiated,System administrator
Manage community rules and retention: Purge eligible records,Purge eligible records on Web,Front-end (Web),Daily cleanup initiated,System administrator

## Movement List
Process,Functional Process,Movement,Data Group
Access account,Register account,Entry,Accounts and roles
Access account,Register account,Read,Accounts and roles
Access account,Register account,Write,Accounts and roles
Access account,Register account,Exit,Accounts and roles
Access account,Register account on Android,Entry,Accounts and roles
Access account,Register account on Android,Exit,Accounts and roles
Access account,Register account on Web,Entry,Accounts and roles
Access account,Register account on Web,Exit,Accounts and roles
Access account,Sign in,Entry,Accounts and roles
Access account,Sign in,Read,Accounts and roles
Access account,Sign in,Exit,Accounts and roles
Access account,Sign in on Android,Entry,Accounts and roles
Access account,Sign in on Android,Exit,Accounts and roles
Access account,Sign in on Web,Entry,Accounts and roles
Access account,Sign in on Web,Exit,Accounts and roles
Access account,Sign out,Entry,Accounts and roles
Access account,Sign out,Exit,Accounts and roles
Access account,Sign out on Android,Entry,Accounts and roles
Access account,Sign out on Android,Exit,Accounts and roles
Access account,Sign out on Web,Entry,Accounts and roles
Access account,Sign out on Web,Exit,Accounts and roles
Access account: Verify Google identity,Verify identity,Entry,Accounts and roles
Access account: Verify Google identity,Verify identity,Entry,Google identities
Access account: Verify Google identity,Verify identity,Exit,Google identities
Access account: Verify Google identity,Verify identity,Exit,Accounts and roles
Access account: Verify Google identity,Verify identity on Android,Entry,Accounts and roles
Access account: Verify Google identity,Verify identity on Android,Entry,Google identities
Access account: Verify Google identity,Verify identity on Android,Exit,Accounts and roles
Access account: Verify Google identity,Verify identity on Android,Exit,Google identities
Access account: Verify Google identity,Verify identity on Web,Entry,Accounts and roles
Access account: Verify Google identity,Verify identity on Web,Entry,Google identities
Access account: Verify Google identity,Verify identity on Web,Exit,Accounts and roles
Access account: Verify Google identity,Verify identity on Web,Exit,Google identities
Manage accounts and roles,List accounts,Entry,Accounts and roles
Manage accounts and roles,List accounts,Read,Accounts and roles
Manage accounts and roles,List accounts,Exit,Accounts and roles
Manage accounts and roles,List accounts on Android,Entry,Accounts and roles
Manage accounts and roles,List accounts on Android,Exit,Accounts and roles
Manage accounts and roles,List accounts on Web,Entry,Accounts and roles
Manage accounts and roles,List accounts on Web,Exit,Accounts and roles
Manage accounts and roles,Add account,Entry,Accounts and roles
Manage accounts and roles,Add account,Read,Accounts and roles
Manage accounts and roles,Add account,Write,Accounts and roles
Manage accounts and roles,Add account,Exit,Accounts and roles
Manage accounts and roles,Add account on Android,Entry,Accounts and roles
Manage accounts and roles,Add account on Android,Exit,Accounts and roles
Manage accounts and roles,Add account on Web,Entry,Accounts and roles
Manage accounts and roles,Add account on Web,Exit,Accounts and roles
Manage accounts and roles,Edit account,Entry,Accounts and roles
Manage accounts and roles,Edit account,Read,Accounts and roles
Manage accounts and roles,Edit account,Write,Accounts and roles
Manage accounts and roles,Edit account,Exit,Accounts and roles
Manage accounts and roles,Edit account on Android,Entry,Accounts and roles
Manage accounts and roles,Edit account on Android,Exit,Accounts and roles
Manage accounts and roles,Edit account on Web,Entry,Accounts and roles
Manage accounts and roles,Edit account on Web,Exit,Accounts and roles
Manage accounts and roles,Deactivate account,Entry,Accounts and roles
Manage accounts and roles,Deactivate account,Read,Accounts and roles
Manage accounts and roles,Deactivate account,Write,Accounts and roles
Manage accounts and roles,Deactivate account,Exit,Accounts and roles
Manage accounts and roles,Deactivate account on Android,Entry,Accounts and roles
Manage accounts and roles,Deactivate account on Android,Exit,Accounts and roles
Manage accounts and roles,Deactivate account on Web,Entry,Accounts and roles
Manage accounts and roles,Deactivate account on Web,Exit,Accounts and roles
Manage accounts and roles,Assign role,Entry,Accounts and roles
Manage accounts and roles,Assign role,Read,Accounts and roles
Manage accounts and roles,Assign role,Write,Accounts and roles
Manage accounts and roles,Assign role,Exit,Accounts and roles
Manage accounts and roles,Assign role on Android,Entry,Accounts and roles
Manage accounts and roles,Assign role on Android,Exit,Accounts and roles
Manage accounts and roles,Assign role on Web,Entry,Accounts and roles
Manage accounts and roles,Assign role on Web,Exit,Accounts and roles
Discover free items,Browse local items,Entry,Free listings
Discover free items,Browse local items,Read,Free listings
Discover free items,Browse local items,Read,Listing categories
Discover free items,Browse local items,Exit,Free listings
Discover free items,Browse local items,Exit,Listing categories
Discover free items,Browse local items on Android,Entry,Free listings
Discover free items,Browse local items on Android,Entry,Listing categories
Discover free items,Browse local items on Android,Exit,Free listings
Discover free items,Browse local items on Android,Exit,Listing categories
Discover free items,Browse local items on Web,Entry,Free listings
Discover free items,Browse local items on Web,Entry,Listing categories
Discover free items,Browse local items on Web,Exit,Free listings
Discover free items,Browse local items on Web,Exit,Listing categories
Discover free items: Show approximate pickup areas,Show protected locations,Entry,Free listings
Discover free items: Show approximate pickup areas,Show protected locations,Read,Free listings
Discover free items: Show approximate pickup areas,Show protected locations,Exit,Free listings
Discover free items: Show approximate pickup areas,Show protected locations on Android,Entry,Free listings
Discover free items: Show approximate pickup areas,Show protected locations on Android,Exit,Free listings
Discover free items: Show approximate pickup areas,Show protected locations on Web,Entry,Free listings
Discover free items: Show approximate pickup areas,Show protected locations on Web,Exit,Free listings
Discover free items: Filter results,Search available items,Entry,Free listings
Discover free items: Filter results,Search available items,Read,Free listings
Discover free items: Filter results,Search available items,Read,Listing categories
Discover free items: Filter results,Search available items,Exit,Free listings
Discover free items: Filter results,Search available items on Android,Entry,Free listings
Discover free items: Filter results,Search available items on Android,Exit,Free listings
Discover free items: Filter results,Search available items on Web,Entry,Free listings
Discover free items: Filter results,Search available items on Web,Exit,Free listings
Discover free items: Display a sponsored placement,Serve scheduled placement,Entry,Free listings
Discover free items: Display a sponsored placement,Serve scheduled placement,Read,Free listings
Discover free items: Display a sponsored placement,Serve scheduled placement,Read,Sponsorships
Discover free items: Display a sponsored placement,Serve scheduled placement,Exit,Sponsorships
Discover free items: Display a sponsored placement,Serve scheduled placement on Android,Entry,Free listings
Discover free items: Display a sponsored placement,Serve scheduled placement on Android,Entry,Sponsorships
Discover free items: Display a sponsored placement,Serve scheduled placement on Android,Exit,Free listings
Discover free items: Display a sponsored placement,Serve scheduled placement on Android,Exit,Sponsorships
Discover free items: Display a sponsored placement,Serve scheduled placement on Web,Entry,Free listings
Discover free items: Display a sponsored placement,Serve scheduled placement on Web,Entry,Sponsorships
Discover free items: Display a sponsored placement,Serve scheduled placement on Web,Exit,Free listings
Discover free items: Display a sponsored placement,Serve scheduled placement on Web,Exit,Sponsorships
Discover free items: Display a sponsored placement,Count sponsor click,Entry,Sponsorships
Discover free items: Display a sponsored placement,Count sponsor click,Read,Sponsorships
Discover free items: Display a sponsored placement,Count sponsor click,Read,Anonymous engagement totals
Discover free items: Display a sponsored placement,Count sponsor click,Write,Anonymous engagement totals
Discover free items: Display a sponsored placement,Count sponsor click,Exit,Sponsorships
Discover free items: Display a sponsored placement,Count sponsor click on Android,Entry,Sponsorships
Discover free items: Display a sponsored placement,Count sponsor click on Android,Exit,Sponsorships
Discover free items: Display a sponsored placement,Count sponsor click on Web,Entry,Sponsorships
Discover free items: Display a sponsored placement,Count sponsor click on Web,Exit,Sponsorships
Manage free listings,Publish item,Entry,Free listings
Manage free listings,Publish item,Read,Accounts and roles
Manage free listings,Publish item,Read,Guideline hits and sanctions
Manage free listings,Publish item,Read,Listing categories
Manage free listings,Publish item,Write,Free listings
Manage free listings,Publish item,Exit,Free listings
Manage free listings,Publish item on Android,Entry,Free listings
Manage free listings,Publish item on Android,Exit,Free listings
Manage free listings,Publish item on Web,Entry,Free listings
Manage free listings,Publish item on Web,Exit,Free listings
Manage free listings,Edit item,Entry,Free listings
Manage free listings,Edit item,Read,Accounts and roles
Manage free listings,Edit item,Read,Free listings
Manage free listings,Edit item,Read,Guideline hits and sanctions
Manage free listings,Edit item,Read,Listing categories
Manage free listings,Edit item,Write,Free listings
Manage free listings,Edit item,Exit,Free listings
Manage free listings,Edit item on Android,Entry,Free listings
Manage free listings,Edit item on Android,Exit,Free listings
Manage free listings,Edit item on Web,Entry,Free listings
Manage free listings,Edit item on Web,Exit,Free listings
Manage free listings,Delete item,Entry,Free listings
Manage free listings,Delete item,Read,Accounts and roles
Manage free listings,Delete item,Read,Free listings
Manage free listings,Delete item,Write,Free listings
Manage free listings,Delete item,Exit,Free listings
Manage free listings,Delete item on Android,Entry,Free listings
Manage free listings,Delete item on Android,Exit,Free listings
Manage free listings,Delete item on Web,Entry,Free listings
Manage free listings,Delete item on Web,Exit,Free listings
Manage free listings,Expire item,Entry,Free listings
Manage free listings,Expire item,Read,Free listings
Manage free listings,Expire item,Write,Free listings
Manage free listings: Validate a listing,Check listing submission,Entry,Free listings
Manage free listings: Validate a listing,Check listing submission,Read,Listing categories
Manage free listings: Validate a listing,Check listing submission,Exit,Free listings
Manage free listings: Validate a listing,Check listing submission on Android,Entry,Free listings
Manage free listings: Validate a listing,Check listing submission on Android,Exit,Free listings
Manage free listings: Validate a listing,Check listing submission on Web,Entry,Free listings
Manage free listings: Validate a listing,Check listing submission on Web,Exit,Free listings
Manage free listings: Notify the giver of approaching expiry,Send expiry reminder,Entry,Free listings
Manage free listings: Notify the giver of approaching expiry,Send expiry reminder,Read,Free listings
Manage free listings: Notify the giver of approaching expiry,Send expiry reminder,Write,In-app notifications
Manage free listings: Notify the giver of approaching expiry,Send expiry reminder,Exit,In-app notifications
Manage free listings: Notify the giver of approaching expiry,Send expiry reminder on Android,Entry,In-app notifications
Manage free listings: Notify the giver of approaching expiry,Send expiry reminder on Android,Exit,In-app notifications
Manage free listings: Notify the giver of approaching expiry,Send expiry reminder on Web,Entry,In-app notifications
Manage free listings: Notify the giver of approaching expiry,Send expiry reminder on Web,Exit,In-app notifications
Arrange pickup,Review pickup request,Entry,Pickup claims
Arrange pickup,Review pickup request,Read,Pickup claims
Arrange pickup,Review pickup request,Read,Free listings
Arrange pickup,Review pickup request,Exit,Pickup claims
Arrange pickup,Review pickup request,Exit,Free listings
Arrange pickup,Review pickup request on Android,Entry,Pickup claims
Arrange pickup,Review pickup request on Android,Entry,Free listings
Arrange pickup,Review pickup request on Android,Exit,Pickup claims
Arrange pickup,Review pickup request on Android,Exit,Free listings
Arrange pickup,Review pickup request on Web,Entry,Pickup claims
Arrange pickup,Review pickup request on Web,Entry,Free listings
Arrange pickup,Review pickup request on Web,Exit,Pickup claims
Arrange pickup,Review pickup request on Web,Exit,Free listings
Arrange pickup: Reserve an available item,Claim item,Entry,Pickup claims
Arrange pickup: Reserve an available item,Claim item,Read,Accounts and roles
Arrange pickup: Reserve an available item,Claim item,Read,Free listings
Arrange pickup: Reserve an available item,Claim item,Read,Pickup claims
Arrange pickup: Reserve an available item,Claim item,Write,Free listings
Arrange pickup: Reserve an available item,Claim item,Write,Pickup claims
Arrange pickup: Reserve an available item,Claim item,Exit,Pickup claims
Arrange pickup: Reserve an available item,Claim item on Android,Entry,Pickup claims
Arrange pickup: Reserve an available item,Claim item on Android,Exit,Pickup claims
Arrange pickup: Reserve an available item,Claim item on Web,Entry,Pickup claims
Arrange pickup: Reserve an available item,Claim item on Web,Exit,Pickup claims
Arrange pickup: Notify the giver,Send claim notice,Entry,Pickup claims
Arrange pickup: Notify the giver,Send claim notice,Read,Pickup claims
Arrange pickup: Notify the giver,Send claim notice,Read,Free listings
Arrange pickup: Notify the giver,Send claim notice,Write,In-app notifications
Arrange pickup: Notify the giver,Send claim notice,Exit,In-app notifications
Arrange pickup: Notify the giver,Send claim notice on Android,Entry,In-app notifications
Arrange pickup: Notify the giver,Send claim notice on Android,Exit,In-app notifications
Arrange pickup: Notify the giver,Send claim notice on Web,Entry,In-app notifications
Arrange pickup: Notify the giver,Send claim notice on Web,Exit,In-app notifications
Arrange pickup: Confirm and disclose pickup details,Confirm pickup,Entry,Pickup claims
Arrange pickup: Confirm and disclose pickup details,Confirm pickup,Read,Pickup claims
Arrange pickup: Confirm and disclose pickup details,Confirm pickup,Read,Free listings
Arrange pickup: Confirm and disclose pickup details,Confirm pickup,Write,Pickup claims
Arrange pickup: Confirm and disclose pickup details,Confirm pickup,Write,Free listings
Arrange pickup: Confirm and disclose pickup details,Confirm pickup,Write,In-app notifications
Arrange pickup: Confirm and disclose pickup details,Confirm pickup,Exit,Pickup claims
Arrange pickup: Confirm and disclose pickup details,Confirm pickup,Exit,In-app notifications
Arrange pickup: Confirm and disclose pickup details,Confirm pickup on Android,Entry,Pickup claims
Arrange pickup: Confirm and disclose pickup details,Confirm pickup on Android,Exit,Pickup claims
Arrange pickup: Confirm and disclose pickup details,Confirm pickup on Web,Entry,Pickup claims
Arrange pickup: Confirm and disclose pickup details,Confirm pickup on Web,Exit,Pickup claims
Arrange pickup: Confirm and disclose pickup details,Retrieve confirmed details,Entry,Pickup claims
Arrange pickup: Confirm and disclose pickup details,Retrieve confirmed details,Read,Pickup claims
Arrange pickup: Confirm and disclose pickup details,Retrieve confirmed details,Read,Free listings
Arrange pickup: Confirm and disclose pickup details,Retrieve confirmed details,Exit,Free listings
Arrange pickup: Confirm and disclose pickup details,Retrieve confirmed details on Android,Entry,Pickup claims
Arrange pickup: Confirm and disclose pickup details,Retrieve confirmed details on Android,Entry,Free listings
Arrange pickup: Confirm and disclose pickup details,Retrieve confirmed details on Android,Exit,Pickup claims
Arrange pickup: Confirm and disclose pickup details,Retrieve confirmed details on Android,Exit,Free listings
Arrange pickup: Confirm and disclose pickup details,Retrieve confirmed details on Web,Entry,Pickup claims
Arrange pickup: Confirm and disclose pickup details,Retrieve confirmed details on Web,Entry,Free listings
Arrange pickup: Confirm and disclose pickup details,Retrieve confirmed details on Web,Exit,Pickup claims
Arrange pickup: Confirm and disclose pickup details,Retrieve confirmed details on Web,Exit,Free listings
Arrange pickup: Decline and reopen the listing,Reopen declined item,Entry,Pickup claims
Arrange pickup: Decline and reopen the listing,Reopen declined item,Read,Pickup claims
Arrange pickup: Decline and reopen the listing,Reopen declined item,Read,Free listings
Arrange pickup: Decline and reopen the listing,Reopen declined item,Write,Pickup claims
Arrange pickup: Decline and reopen the listing,Reopen declined item,Write,Free listings
Arrange pickup: Decline and reopen the listing,Reopen declined item,Write,In-app notifications
Arrange pickup: Decline and reopen the listing,Reopen declined item,Exit,Pickup claims
Arrange pickup: Decline and reopen the listing,Reopen declined item,Exit,In-app notifications
Arrange pickup: Decline and reopen the listing,Reopen declined item on Android,Entry,Pickup claims
Arrange pickup: Decline and reopen the listing,Reopen declined item on Android,Exit,Pickup claims
Arrange pickup: Decline and reopen the listing,Reopen declined item on Web,Entry,Pickup claims
Arrange pickup: Decline and reopen the listing,Reopen declined item on Web,Exit,Pickup claims
Arrange pickup: Complete the handoff,Mark item given,Entry,Pickup claims
Arrange pickup: Complete the handoff,Mark item given,Read,Pickup claims
Arrange pickup: Complete the handoff,Mark item given,Read,Free listings
Arrange pickup: Complete the handoff,Mark item given,Write,Pickup claims
Arrange pickup: Complete the handoff,Mark item given,Write,Free listings
Arrange pickup: Complete the handoff,Mark item given,Exit,Free listings
Arrange pickup: Complete the handoff,Mark item given on Android,Entry,Pickup claims
Arrange pickup: Complete the handoff,Mark item given on Android,Entry,Free listings
Arrange pickup: Complete the handoff,Mark item given on Android,Exit,Pickup claims
Arrange pickup: Complete the handoff,Mark item given on Android,Exit,Free listings
Arrange pickup: Complete the handoff,Mark item given on Web,Entry,Pickup claims
Arrange pickup: Complete the handoff,Mark item given on Web,Entry,Free listings
Arrange pickup: Complete the handoff,Mark item given on Web,Exit,Pickup claims
Arrange pickup: Complete the handoff,Mark item given on Web,Exit,Free listings
Arrange pickup: Complete the handoff,Archive completed exchange,Entry,Free listings
Arrange pickup: Complete the handoff,Archive completed exchange,Read,Free listings
Arrange pickup: Complete the handoff,Archive completed exchange,Write,Free listings
Manage privacy and account details,View account choices,Entry,Accounts and roles
Manage privacy and account details,View account choices,Read,Accounts and roles
Manage privacy and account details,View account choices,Read,Consent records
Manage privacy and account details,View account choices,Read,Sponsorships
Manage privacy and account details,View account choices,Exit,Accounts and roles
Manage privacy and account details,View account choices,Exit,Consent records
Manage privacy and account details,View account choices,Exit,Sponsorships
Manage privacy and account details,View account choices on Android,Entry,Accounts and roles
Manage privacy and account details,View account choices on Android,Entry,Consent records
Manage privacy and account details,View account choices on Android,Entry,Sponsorships
Manage privacy and account details,View account choices on Android,Exit,Accounts and roles
Manage privacy and account details,View account choices on Android,Exit,Consent records
Manage privacy and account details,View account choices on Android,Exit,Sponsorships
Manage privacy and account details,View account choices on Web,Entry,Accounts and roles
Manage privacy and account details,View account choices on Web,Entry,Consent records
Manage privacy and account details,View account choices on Web,Entry,Sponsorships
Manage privacy and account details,View account choices on Web,Exit,Accounts and roles
Manage privacy and account details,View account choices on Web,Exit,Consent records
Manage privacy and account details,View account choices on Web,Exit,Sponsorships
Manage privacy and account details,Correct personal details,Entry,Accounts and roles
Manage privacy and account details,Correct personal details,Read,Accounts and roles
Manage privacy and account details,Correct personal details,Write,Accounts and roles
Manage privacy and account details,Correct personal details,Exit,Accounts and roles
Manage privacy and account details,Correct personal details on Android,Entry,Accounts and roles
Manage privacy and account details,Correct personal details on Android,Exit,Accounts and roles
Manage privacy and account details,Correct personal details on Web,Entry,Accounts and roles
Manage privacy and account details,Correct personal details on Web,Exit,Accounts and roles
Manage privacy and account details,Change analytics permission,Entry,Consent records
Manage privacy and account details,Change analytics permission,Read,Consent records
Manage privacy and account details,Change analytics permission,Write,Consent records
Manage privacy and account details,Change analytics permission,Exit,Consent records
Manage privacy and account details,Change analytics permission on Android,Entry,Consent records
Manage privacy and account details,Change analytics permission on Android,Exit,Consent records
Manage privacy and account details,Change analytics permission on Web,Entry,Consent records
Manage privacy and account details,Change analytics permission on Web,Exit,Consent records
Manage privacy and account details,Change sponsor permission,Entry,Consent records
Manage privacy and account details,Change sponsor permission,Read,Consent records
Manage privacy and account details,Change sponsor permission,Read,Sponsorships
Manage privacy and account details,Change sponsor permission,Write,Consent records
Manage privacy and account details,Change sponsor permission,Exit,Consent records
Manage privacy and account details,Change sponsor permission on Android,Entry,Consent records
Manage privacy and account details,Change sponsor permission on Android,Exit,Consent records
Manage privacy and account details,Change sponsor permission on Web,Entry,Consent records
Manage privacy and account details,Change sponsor permission on Web,Exit,Consent records
Report problems and appeal decisions,Report problem,Entry,Reports and appeals
Report problems and appeal decisions,Report problem,Read,Free listings
Report problems and appeal decisions,Report problem,Read,Pickup claims
Report problems and appeal decisions,Report problem,Write,Reports and appeals
Report problems and appeal decisions,Report problem,Write,In-app notifications
Report problems and appeal decisions,Report problem,Exit,Reports and appeals
Report problems and appeal decisions,Report problem,Exit,In-app notifications
Report problems and appeal decisions,Report problem on Android,Entry,Reports and appeals
Report problems and appeal decisions,Report problem on Android,Exit,Reports and appeals
Report problems and appeal decisions,Report problem on Web,Entry,Reports and appeals
Report problems and appeal decisions,Report problem on Web,Exit,Reports and appeals
Report problems and appeal decisions,View decision,Entry,Reports and appeals
Report problems and appeal decisions,View decision,Read,Reports and appeals
Report problems and appeal decisions,View decision,Exit,Reports and appeals
Report problems and appeal decisions,View decision on Android,Entry,Reports and appeals
Report problems and appeal decisions,View decision on Android,Exit,Reports and appeals
Report problems and appeal decisions,View decision on Web,Entry,Reports and appeals
Report problems and appeal decisions,View decision on Web,Exit,Reports and appeals
Report problems and appeal decisions: Submit an appeal,Lodge appeal,Entry,Reports and appeals
Report problems and appeal decisions: Submit an appeal,Lodge appeal,Read,Reports and appeals
Report problems and appeal decisions: Submit an appeal,Lodge appeal,Write,Reports and appeals
Report problems and appeal decisions: Submit an appeal,Lodge appeal,Exit,Reports and appeals
Report problems and appeal decisions: Submit an appeal,Lodge appeal on Android,Entry,Reports and appeals
Report problems and appeal decisions: Submit an appeal,Lodge appeal on Android,Exit,Reports and appeals
Report problems and appeal decisions: Submit an appeal,Lodge appeal on Web,Entry,Reports and appeals
Report problems and appeal decisions: Submit an appeal,Lodge appeal on Web,Exit,Reports and appeals
Moderate listings and resolve reports,Read review queue,Entry,Reports and appeals
Moderate listings and resolve reports,Read review queue,Read,Accounts and roles
Moderate listings and resolve reports,Read review queue,Read,Reports and appeals
Moderate listings and resolve reports,Read review queue,Read,Free listings
Moderate listings and resolve reports,Read review queue,Exit,Reports and appeals
Moderate listings and resolve reports,Read review queue,Exit,Free listings
Moderate listings and resolve reports,Read review queue on Android,Entry,Reports and appeals
Moderate listings and resolve reports,Read review queue on Android,Entry,Free listings
Moderate listings and resolve reports,Read review queue on Android,Exit,Reports and appeals
Moderate listings and resolve reports,Read review queue on Android,Exit,Free listings
Moderate listings and resolve reports,Read review queue on Web,Entry,Reports and appeals
Moderate listings and resolve reports,Read review queue on Web,Entry,Free listings
Moderate listings and resolve reports,Read review queue on Web,Exit,Reports and appeals
Moderate listings and resolve reports,Read review queue on Web,Exit,Free listings
Moderate listings and resolve reports,Dismiss report,Entry,Reports and appeals
Moderate listings and resolve reports,Dismiss report,Read,Accounts and roles
Moderate listings and resolve reports,Dismiss report,Read,Reports and appeals
Moderate listings and resolve reports,Dismiss report,Write,Reports and appeals
Moderate listings and resolve reports,Dismiss report,Exit,Reports and appeals
Moderate listings and resolve reports,Dismiss report on Android,Entry,Reports and appeals
Moderate listings and resolve reports,Dismiss report on Android,Exit,Reports and appeals
Moderate listings and resolve reports,Dismiss report on Web,Entry,Reports and appeals
Moderate listings and resolve reports,Dismiss report on Web,Exit,Reports and appeals
Moderate listings and resolve reports,Remove violating item,Entry,Reports and appeals
Moderate listings and resolve reports,Remove violating item,Read,Accounts and roles
Moderate listings and resolve reports,Remove violating item,Read,Reports and appeals
Moderate listings and resolve reports,Remove violating item,Read,Free listings
Moderate listings and resolve reports,Remove violating item,Write,Reports and appeals
Moderate listings and resolve reports,Remove violating item,Write,Free listings
Moderate listings and resolve reports,Remove violating item,Exit,Reports and appeals
Moderate listings and resolve reports,Remove violating item on Android,Entry,Reports and appeals
Moderate listings and resolve reports,Remove violating item on Android,Exit,Reports and appeals
Moderate listings and resolve reports,Remove violating item on Web,Entry,Reports and appeals
Moderate listings and resolve reports,Remove violating item on Web,Exit,Reports and appeals
Moderate listings and resolve reports: Notify both parties,Deliver decision,Entry,Reports and appeals
Moderate listings and resolve reports: Notify both parties,Deliver decision,Read,Reports and appeals
Moderate listings and resolve reports: Notify both parties,Deliver decision,Read,Free listings
Moderate listings and resolve reports: Notify both parties,Deliver decision,Write,In-app notifications
Moderate listings and resolve reports: Notify both parties,Deliver decision,Exit,In-app notifications
Moderate listings and resolve reports: Notify both parties,Deliver decision on Android,Entry,In-app notifications
Moderate listings and resolve reports: Notify both parties,Deliver decision on Android,Exit,In-app notifications
Moderate listings and resolve reports: Notify both parties,Deliver decision on Web,Entry,In-app notifications
Moderate listings and resolve reports: Notify both parties,Deliver decision on Web,Exit,In-app notifications
Moderate listings and resolve reports: Apply a guideline hit,Issue guideline hit,Entry,Guideline hits and sanctions
Moderate listings and resolve reports: Apply a guideline hit,Issue guideline hit,Read,Accounts and roles
Moderate listings and resolve reports: Apply a guideline hit,Issue guideline hit,Read,Reports and appeals
Moderate listings and resolve reports: Apply a guideline hit,Issue guideline hit,Read,Guideline hits and sanctions
Moderate listings and resolve reports: Apply a guideline hit,Issue guideline hit,Read,Community rules and retention settings
Moderate listings and resolve reports: Apply a guideline hit,Issue guideline hit,Write,Guideline hits and sanctions
Moderate listings and resolve reports: Apply a guideline hit,Issue guideline hit,Write,In-app notifications
Moderate listings and resolve reports: Apply a guideline hit,Issue guideline hit,Exit,Guideline hits and sanctions
Moderate listings and resolve reports: Apply a guideline hit,Issue guideline hit,Exit,In-app notifications
Moderate listings and resolve reports: Apply a guideline hit,Issue guideline hit on Android,Entry,Guideline hits and sanctions
Moderate listings and resolve reports: Apply a guideline hit,Issue guideline hit on Android,Exit,Guideline hits and sanctions
Moderate listings and resolve reports: Apply a guideline hit,Issue guideline hit on Web,Entry,Guideline hits and sanctions
Moderate listings and resolve reports: Apply a guideline hit,Issue guideline hit on Web,Exit,Guideline hits and sanctions
Moderate listings and resolve reports: Apply a guideline hit,Expire clean period hits,Entry,Guideline hits and sanctions
Moderate listings and resolve reports: Apply a guideline hit,Expire clean period hits,Read,Guideline hits and sanctions
Moderate listings and resolve reports: Apply a guideline hit,Expire clean period hits,Write,Guideline hits and sanctions
Moderate listings and resolve reports: Review a sanction,Review appeal,Entry,Reports and appeals
Moderate listings and resolve reports: Review a sanction,Review appeal,Read,Accounts and roles
Moderate listings and resolve reports: Review a sanction,Review appeal,Read,Reports and appeals
Moderate listings and resolve reports: Review a sanction,Review appeal,Read,Guideline hits and sanctions
Moderate listings and resolve reports: Review a sanction,Review appeal,Exit,Reports and appeals
Moderate listings and resolve reports: Review a sanction,Review appeal,Exit,Guideline hits and sanctions
Moderate listings and resolve reports: Review a sanction,Review appeal on Android,Entry,Reports and appeals
Moderate listings and resolve reports: Review a sanction,Review appeal on Android,Entry,Guideline hits and sanctions
Moderate listings and resolve reports: Review a sanction,Review appeal on Android,Exit,Reports and appeals
Moderate listings and resolve reports: Review a sanction,Review appeal on Android,Exit,Guideline hits and sanctions
Moderate listings and resolve reports: Review a sanction,Review appeal on Web,Entry,Reports and appeals
Moderate listings and resolve reports: Review a sanction,Review appeal on Web,Entry,Guideline hits and sanctions
Moderate listings and resolve reports: Review a sanction,Review appeal on Web,Exit,Reports and appeals
Moderate listings and resolve reports: Review a sanction,Review appeal on Web,Exit,Guideline hits and sanctions
Moderate listings and resolve reports: Review a sanction,Resolve sanction,Entry,Guideline hits and sanctions
Moderate listings and resolve reports: Review a sanction,Resolve sanction,Read,Accounts and roles
Moderate listings and resolve reports: Review a sanction,Resolve sanction,Read,Reports and appeals
Moderate listings and resolve reports: Review a sanction,Resolve sanction,Read,Guideline hits and sanctions
Moderate listings and resolve reports: Review a sanction,Resolve sanction,Write,Reports and appeals
Moderate listings and resolve reports: Review a sanction,Resolve sanction,Write,Guideline hits and sanctions
Moderate listings and resolve reports: Review a sanction,Resolve sanction,Exit,Guideline hits and sanctions
Moderate listings and resolve reports: Review a sanction,Resolve sanction on Android,Entry,Guideline hits and sanctions
Moderate listings and resolve reports: Review a sanction,Resolve sanction on Android,Exit,Guideline hits and sanctions
Moderate listings and resolve reports: Review a sanction,Resolve sanction on Web,Entry,Guideline hits and sanctions
Moderate listings and resolve reports: Review a sanction,Resolve sanction on Web,Exit,Guideline hits and sanctions
Manage local sponsorships and results,Save sponsorship,Entry,Sponsorships
Manage local sponsorships and results,Save sponsorship,Read,Accounts and roles
Manage local sponsorships and results,Save sponsorship,Read,Sponsorships
Manage local sponsorships and results,Save sponsorship,Write,Sponsorships
Manage local sponsorships and results,Save sponsorship,Exit,Sponsorships
Manage local sponsorships and results,Save sponsorship on Android,Entry,Sponsorships
Manage local sponsorships and results,Save sponsorship on Android,Exit,Sponsorships
Manage local sponsorships and results,Save sponsorship on Web,Entry,Sponsorships
Manage local sponsorships and results,Save sponsorship on Web,Exit,Sponsorships
Manage local sponsorships and results,Activate sponsorship,Entry,Sponsorships
Manage local sponsorships and results,Activate sponsorship,Read,Accounts and roles
Manage local sponsorships and results,Activate sponsorship,Read,Sponsorships
Manage local sponsorships and results,Activate sponsorship,Write,Sponsorships
Manage local sponsorships and results,Activate sponsorship,Exit,Sponsorships
Manage local sponsorships and results,Activate sponsorship on Android,Entry,Sponsorships
Manage local sponsorships and results,Activate sponsorship on Android,Exit,Sponsorships
Manage local sponsorships and results,Activate sponsorship on Web,Entry,Sponsorships
Manage local sponsorships and results,Activate sponsorship on Web,Exit,Sponsorships
Manage local sponsorships and results,Notify opted-in accounts,Entry,Sponsorships
Manage local sponsorships and results,Notify opted-in accounts,Read,Sponsorships
Manage local sponsorships and results,Notify opted-in accounts,Read,Consent records
Manage local sponsorships and results,Notify opted-in accounts,Write,In-app notifications
Manage local sponsorships and results,Notify opted-in accounts,Exit,In-app notifications
Manage local sponsorships and results,Notify opted-in accounts on Android,Entry,In-app notifications
Manage local sponsorships and results,Notify opted-in accounts on Android,Exit,In-app notifications
Manage local sponsorships and results,Notify opted-in accounts on Web,Entry,In-app notifications
Manage local sponsorships and results,Notify opted-in accounts on Web,Exit,In-app notifications
Manage local sponsorships and results: Review aggregate results,Release eligible totals,Entry,Sponsorships
Manage local sponsorships and results: Review aggregate results,Release eligible totals,Read,Accounts and roles
Manage local sponsorships and results: Review aggregate results,Release eligible totals,Read,Sponsorships
Manage local sponsorships and results: Review aggregate results,Release eligible totals,Read,Anonymous engagement totals
Manage local sponsorships and results: Review aggregate results,Release eligible totals,Read,Consent records
Manage local sponsorships and results: Review aggregate results,Release eligible totals,Exit,Anonymous engagement totals
Manage local sponsorships and results: Review aggregate results,Release eligible totals on Android,Entry,Sponsorships
Manage local sponsorships and results: Review aggregate results,Release eligible totals on Android,Entry,Anonymous engagement totals
Manage local sponsorships and results: Review aggregate results,Release eligible totals on Android,Exit,Sponsorships
Manage local sponsorships and results: Review aggregate results,Release eligible totals on Android,Exit,Anonymous engagement totals
Manage local sponsorships and results: Review aggregate results,Release eligible totals on Web,Entry,Sponsorships
Manage local sponsorships and results: Review aggregate results,Release eligible totals on Web,Entry,Anonymous engagement totals
Manage local sponsorships and results: Review aggregate results,Release eligible totals on Web,Exit,Sponsorships
Manage local sponsorships and results: Review aggregate results,Release eligible totals on Web,Exit,Anonymous engagement totals
Manage community rules and retention,Maintain categories,Entry,Listing categories
Manage community rules and retention,Maintain categories,Read,Accounts and roles
Manage community rules and retention,Maintain categories,Read,Listing categories
Manage community rules and retention,Maintain categories,Write,Listing categories
Manage community rules and retention,Maintain categories,Exit,Listing categories
Manage community rules and retention,Maintain categories on Android,Entry,Listing categories
Manage community rules and retention,Maintain categories on Android,Exit,Listing categories
Manage community rules and retention,Maintain categories on Web,Entry,Listing categories
Manage community rules and retention,Maintain categories on Web,Exit,Listing categories
Manage community rules and retention,Maintain guidelines,Entry,Community rules and retention settings
Manage community rules and retention,Maintain guidelines,Read,Accounts and roles
Manage community rules and retention,Maintain guidelines,Read,Community rules and retention settings
Manage community rules and retention,Maintain guidelines,Write,Community rules and retention settings
Manage community rules and retention,Maintain guidelines,Exit,Community rules and retention settings
Manage community rules and retention,Maintain guidelines on Android,Entry,Community rules and retention settings
Manage community rules and retention,Maintain guidelines on Android,Exit,Community rules and retention settings
Manage community rules and retention,Maintain guidelines on Web,Entry,Community rules and retention settings
Manage community rules and retention,Maintain guidelines on Web,Exit,Community rules and retention settings
Manage community rules and retention,Set listing retention,Entry,Community rules and retention settings
Manage community rules and retention,Set listing retention,Read,Accounts and roles
Manage community rules and retention,Set listing retention,Read,Community rules and retention settings
Manage community rules and retention,Set listing retention,Write,Community rules and retention settings
Manage community rules and retention,Set listing retention,Exit,Community rules and retention settings
Manage community rules and retention,Set listing retention on Android,Entry,Community rules and retention settings
Manage community rules and retention,Set listing retention on Android,Exit,Community rules and retention settings
Manage community rules and retention,Set listing retention on Web,Entry,Community rules and retention settings
Manage community rules and retention,Set listing retention on Web,Exit,Community rules and retention settings
Manage community rules and retention: Purge eligible records,Purge eligible records,Entry,Community rules and retention settings
Manage community rules and retention: Purge eligible records,Purge eligible records,Read,Accounts and roles
Manage community rules and retention: Purge eligible records,Purge eligible records,Read,Community rules and retention settings
Manage community rules and retention: Purge eligible records,Purge eligible records,Read,Free listings
Manage community rules and retention: Purge eligible records,Purge eligible records,Read,Reports and appeals
Manage community rules and retention: Purge eligible records,Purge eligible records,Read,Guideline hits and sanctions
Manage community rules and retention: Purge eligible records,Purge eligible records,Read,Pickup claims
Manage community rules and retention: Purge eligible records,Purge eligible records,Read,In-app notifications
Manage community rules and retention: Purge eligible records,Purge eligible records,Write,Free listings
Manage community rules and retention: Purge eligible records,Purge eligible records,Write,Reports and appeals
Manage community rules and retention: Purge eligible records,Purge eligible records,Write,Guideline hits and sanctions
Manage community rules and retention: Purge eligible records,Purge eligible records,Write,Pickup claims
Manage community rules and retention: Purge eligible records,Purge eligible records,Write,In-app notifications
Manage community rules and retention: Purge eligible records,Purge eligible records,Exit,Community rules and retention settings
Manage community rules and retention: Purge eligible records,Purge eligible records on Android,Entry,Community rules and retention settings
Manage community rules and retention: Purge eligible records,Purge eligible records on Android,Exit,Community rules and retention settings
Manage community rules and retention: Purge eligible records,Purge eligible records on Web,Entry,Community rules and retention settings
Manage community rules and retention: Purge eligible records,Purge eligible records on Web,Exit,Community rules and retention settings
```
