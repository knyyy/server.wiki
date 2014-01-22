This page describes the standard setup flow for setting up clinical or research study using ohmage 3.0.

## Research Coordinator Flow

### Researcher

1. Create an account or use existing account.
2. Create an ohmlet with help from the ohmage technical liaison. (TODO: add link to detailed ohmlet creation documentation)
3. Invite participants via their email addresses. This may be done anytime a participant needs to be added. (TODO: add link to detailed invite documentation)

### Server

When a user is invited to an ohmlet by email address, the following occurs on the server.

1. Send an email to each invitee with:
    * links to install the application (both Google Play and iTunes)
    * a single link that the invitee will need to follow on their device
2. For any email address that already has an account, the account will be invited to the ohmlet.

## Study Participant Flow

On their smartphone, the participant:

1. Opens the invitation email.
2. Follows the ohmage install link and installs the app.
3. Follows the ohmlet invitation link, which will launch ohmage.
4. The user will be prompted to login or create an account if they aren't already logged in.
    * If creating an account, the email address is pre-filled with the invited email address. If the invitee wishes to change their email address, the new address will need to be verified and a new invitation will need to be sent.
    * If an account already exists and the invited email address is different than the logged-in account's email address, a new invitation will need to be sent to the logged-in account's email address. The phone app will notify the participant that they should inform the study coordinator to invite them at the logged-in email address.
5. If the participant does not need to request a new invite, the phone app will automatically join the ohmlet.
6. The participant will now be able to view and generate data for the streams and surveys present in the ohmlet.

