# FORGE Sentinel for Jira Privacy Policy

**FORGE Defense Technologies · Effective December 22, 2026**

This policy covers the FORGE Sentinel demonstration app for Jira Cloud. Running a simulation saves a report on the current Jira issue. Attaching a downloadable copy requires a separate approval.

## What the app uses

Sentinel uses the Jira issue ID and key to save and retrieve simulation history. Reports include the issue key, a generated transaction ID, scenario and action names, timestamps, decisions, verification results, lockdown status and audit hashes. The simulation uses synthetic build evidence. It does not inspect your source code, issue descriptions or comments.

The report format does not include names, email addresses or Atlassian account IDs. Jira handles user permissions and may display the identity of the person who added an attachment. Issue keys and timestamps may also identify activity when combined with other records.

## Where reports go

Sentinel runs on Atlassian Forge. It saves reports as Jira issue properties to display counts and reopen recent results. When you approve an export, Sentinel uploads a JSON attachment to the issue and reads it back to compare its contents. The app does not send reports to FORGE Defense Technologies servers, GitHub, external AI providers or advertising services.

Users and apps with appropriate Jira permissions can read issue properties and attachments. Issue properties can be modified. Treat reports as shared issue data and keep sensitive information out of demo issue identifiers. Atlassian processes platform data under its [privacy policy](https://www.atlassian.com/legal/privacy-policy).

## Retention and deletion

Sentinel has no automatic report expiration. Clearing the panel, closing Jira or uninstalling the app should not be relied on to erase reports. Jira site policies and administrative actions determine retention. Downloaded copies remain under the recipient’s control.

To review or remove records, contact your Jira administrator. Authorized users can delete attachments separately from the corresponding issue properties. Administrators can identify Sentinel properties by the prefix `forge.sentinel.v1.` and remove them using Jira’s issue property API.

## Questions and requests

For private questions, corrections or deletion assistance, use the customer support contact on the app’s Atlassian installation page. For general questions, [open a GitHub issue](https://github.com/kennyryan8886-bit/forge-sentinel-privacy/issues). GitHub issues are public. Do not post personal details, site URLs, credentials or reports there.

Updates to this policy will appear on this page with a revised effective date.
