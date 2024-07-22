## 3.9.0.0 (August 23, 2023)
### Bugs Fixed in the release:
* An inconsistency existed between time zone format of D365 and SharePoint. This discrepancy resulted in inaccurate email date information being displayed.
* The sorting functionality for email records was not functioning correctly. The sorting was performed only on the displayed table records rather than all email records.
* The solution had unused components which were resulting in the solution size.
* An error was arising when attempting to conduct searches on table involving special characters.
* The table sorting functionality posed an issue when applied to multiple selected email records. In this scenario, the sorting process affected only the unselected records, leaving out those that were chosen.
* The emails of users who do not have Nebulaa-D365 Storage Management security role assigned; their respective emails were not getting Archived to SharePoint.
* The sorting functionality was functioning correctly in terms of arranging records in ascending or descending order. However, there was a mismatch between the sorting icons and the actual sorting order. For instance, applying an ascending sort displayed the descending icon and vice versa.
### Features introduced in the release:
* **Logging Email Archival Failures**: We have initiated the process of generating failure logs for emails within the "Email migration log" table. This log provides a comprehensive list of emails that have encountered failures, along with corresponding failure details.
* **Failure Description for Email Migration Logs**: Within the description box of the email migration log, failure messages related to email migration will now be presented along with detailed information. This informative content will express the precise reasons behind the record's failure in the migration process, thereby aiding users in comprehending the root cause of the failure.
* **Automated installation**: Introduced package deployer and Console App Setup Utility to reduce manual steps during installation and setup.

***

## Release 1.0.0.0
This is first official release of DDA to show emails migrated from Dataverse to SharePoint online. Below are the core features included in the first release.
* First control is Main PCF control that shows all emails with ability to folder records.
* Second control is a form level PCF control that shows emails in record's context.
* Installation steps of the product are required to be performed manually.