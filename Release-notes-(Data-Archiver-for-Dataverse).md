## 11.0.0.0 (July 12, 2024)
**Bug Fixed in the release:**
* The DDA Outlook control had UI issues related to zooming in and out, and there was a noticeable black space.
* Emails with specific attachments were not being migrated to SharePoint.
* Images stored in Azure Blob Storage were getting cropped in the DDA view.
* The main DDA control filter was having issues with the selection of option values. When clicking on "Show more options," the previously selected options were getting unselected.

**Features introduced in the release:**
* **Error Logging Method and Download log Capabilities for Errors**: Previously, the DDA controls did not have an error logging mechanism, making it difficult for users to understand and receive proper support for the errors they encountered. We have now implemented a feature that logs errors and allows users to download these error logs for better support and troubleshooting.
* **DDA Analytics for Email Migration Count**: We have implemented a feature that allows users to see the success and failure counts of email migrations. This helps users understand the analytics of the email migration process.
* **Changes in Installation Process due to SharePoint App Authentication Deprecation**: We have updated the installation process by modifying the SharePoint app creation steps in accordance with Microsoft's recommendations.
* **UI Changes to DDA Main Control**: We have implemented UI enhancements, including displaying the selected email count and freezing the table header to improve the user experience.

***

## 10.0.0.0 (May 24, 2024)
**Bug Fixed in the release:**
* When switching between entities like Account or Contact, search criteria and filtering were not resetting to null, including sorting.
* Emails without a description or body content displayed the text "Null" instead of being blank.
* Emails that failed to migrate had to be manually migrated to SharePoint by users.
* Excessive spacing at the bottom of form-level controls caused poor UI appearance and unnecessary scrolling.
* Encountering error with exporting emails with no subjects to a ZIP file.

**Features introduced in the release:**
* **DDA Main control revamping and enhanced user experience**: Previously, the Main DDA control experienced delays in loading data and encountered intermittent UI issues. We have identified the issues and revamp both the code and UI of the Main control, resulting in quicker loading times and seamless display of all email records.
* **Deprecating the old form view control and introduced the new form level control as Outlook**: Previously, the form control we utilized is deprecated now. Recently, we introduced a new view control for forms, offering an Outlook email-like experience. This enhancement has led to a more satisfying UI experience for users.
* **Export to Zip feature enhancement**: We've upgraded the Export to Zip feature. Now, when users export emails to Zip, it's queued, and results are displayed on the "View submitted request" page after a short delay. This enhancement ensures the system operates smoothly without encountering throttling errors.
* **Introducing the Export to Zip feature on form level control**:  Previously, the Export feature was unavailable at the form level control. Now, users have the option to export emails using the form level control, facilitating easier access to this functionality.
* **Show only archive toggle default setting can be changed by user**: Previously, the "Show only archived email" toggle was defaulting to "on" and was not configurable for users. Now, we've enabled this feature within the Configuration, allowing users to adjust this setting according to their preferences.
* **Email attachments are accessible to any user within the organization**: Previously, email attachments were only accessible to users with SharePoint access. We've now implemented security measures so that attachments can be accessed by any user within the organization.
* **DDA Configuration page update**: The configuration page has been revamped to include additional features. It now shows SharePoint settings, documentation, executable files, default settings, product information, license activation status, and contact information. All these features are now configured in one place for easier access.

***

## 9.0.0.0 (May 2, 2024)
**Bug Fixed in the release:**
* Encountering error with exporting emails with no subjects to a ZIP file.
* We faced solution dependency issues within a vanilla environment, preventing the installation of the product using Package Deployer.
* Encountered a CSS content problem when displaying emails in DDA controls. Email content was not rendering as expected compared to Dynamics.

**Features introduced in the release:**
* **DDA Main control revamping and enhanced user experience**: Previously, the Main DDA control experienced delays in loading data and encountered intermittent UI issues. We have identified the issues and revamp both the code and UI of the Main control, resulting in quicker loading times and seamless display of all email records.
* **Export to Zip feature enhancement**: We've upgraded the Export to Zip feature. Now, when users export emails to Zip, it's queued, and results are displayed on the "View submitted request" page after a short delay. This enhancement ensures the system operates smoothly without encountering throttling errors.
* **Introducing the Export to Zip feature on form level control**: Previously, the Export feature was unavailable at the form level control. Now, users have the option to export emails using the form level control, facilitating easier access to this functionality.
* **Show only archive toggle default setting can be changed by user**: Previously, the "Show only archived email" toggle was defaulting to "on" and was not configurable for users. Now, we've enabled this feature within the Configuration, allowing users to adjust this setting according to their preferences.
* **Email attachments are accessible to any user withing the organization**:  Previously, email attachments were only accessible to users with SharePoint access. We've now implemented security measures so that attachments can be accessed by any user within the organization.
* **Deprecating the old form view control and introduced the new form level control as Outlook**: Previously, the form control we utilized is deprecated now. Recently, we introduced a new view control for forms, offering an Outlook email-like experience. This enhancement has led to a more satisfying UI experience for users.

***

## 8.0.0.0 (April 5, 2024)
**Bug Fixed in the release:**
* Pagination on Main DDA control having issue in showing email count on page number and having pagination inconsistency while user search for email on main control.
* SharePoint configuration was showing ClientID and Tenant ID together in one field.
* Outlook control, pagination allowing user to enter the -ve numbers.
* The Outlook DDA control fails to retain entered numbers when users search for specific page number.
* n previous versions of the Old DDA control, there was an issue with pagination where the page number wouldn't update after a user performed a search while on a different page.
* When opening an email in the Form level control, if the user scrolls to the bottom and then clicks on another email to open, the newly opened email's focus is also at the bottom of the email body due to the previous email being scrolled to the bottom.

**Features introduced in the release:**
* **Showing child account and associate entity emails on the Account form level view**: Earlier system was only showing emails which are directly related to Account entity and Emails of related contacts of that account, in this enhancement we have started showing emails of child account and associated entity with the account-on-Account form level view. Now it Is easy to find all associated emails of any account in one place.
* **On form level control, opening first email by default and easy navigation using up and down arrow keys**: On Outlook control user has to open email record manually, and navigation was possible only using mouse hover, now very first email is opened by default and emails list can be accessible using up and down arrow keys.
* **Searching enhancement: user can search with free text**: Till last release on both DDA controls user has to search with full text, then only system was giving a result now we have enhanced the search function in such a way that user can easily search with free text and system can give accurate results.
* **UI enhancement in toggle and sorting buttons**: Earlier these UI of these toggle was bit confusing to user, now we have added separator between these buttons which leads to avoid confusing and gives better look and feel.
* **Licensing validation on email archival**: System can read active/inactive license on instance and based on that if license is inactive, it pauses the email archival process.

***

## 7.0.0.0 (March 1, 2024)
**Bugs Fixed in the release:**
* While forwarding the email from search results emails, attachments were not getting attached to the email.
* While responding to the emails if any recipients are removed or deleted from the CRM system was throws an error.
* Pagination Enter icon issue.
* Unsupported code utilization impacts the execution and user experience in the Form Control and Main control.

**Features introduced in the release:**
* **Highlight the Email record on the Form level control when the user opens the email record**: We've implemented a new feature that highlights the selected email item when a user opens it for reading.
* **(Pre-Deployment utility file) Removed Manual steps from the Installation manual such as increasing email storage size to 15000 and running manual PowerShell script**: We've minimized the size of the executable file, enabling us to maintain default user settings for email configuration, and eliminating the need for manual adjustments of CRM email settings during product installation on new environments.

***

## 6.0.0.0 (February 23, 2024)
**Bugs Fixed in the release:**
* While downloading the .zip file email description field is not populated in CRM.
* While switching between pages emails were getting populated for related contacts as well, even the show-related contacts toggle was not turned on.
* Set-up utility execution was inconsistent while running.
* Set-up utility execution was inconsistent while running in non-English environments.
* Unsupported code utilization impacts the execution and user experience in the outlook view.

**Features introduced in the release:**
* **Improved email display on form-level emails in Outlook view**: We have made significant enhancements to the Outlook view based on valuable feedback 
received from users:

**Date Field Placement:** The date field has been relocated to the left-hand side of the email list, and the date format is now dynamically set based on CRM user settings.

**Attachment Indicator:** An attachments icon is now displayed in the email view, allowing users to easily identify emails containing attachments.

**Improved Pagination:** Pagination functionality has been enhanced to enable users to navigate directly to their desired page, with added validation for pagination inputs.

**Email Type Icons:** Icons distinguishing incoming and outgoing emails have been introduced for better visual differentiation.
* **Setup utility enhancement for user input in CRM URL and SharePoint View creation**: We have introduced a user input field within the Setup Utility executable file, empowering users to customize their experience by specifying the desired list name and controlling view creation through simple user inputs.

***

## 5.0.0.0 (November 9, 2023)
**Bugs Fixed in the release:**
* While forwarding emails from DDA, attachments are not getting attached to an email.
* When the system does not have records to display on the user interface, the 'No records found' popup message does not appear.
* When the Solution is installed on a different environment, SharePoint attachment gives issues with broken links while fetching attachments.

**Features introduced in the release:**
* **Display only Archived emails on DDA control**: We've recently added a new feature to DDA (Dataverse Data Archiver) control, allowing users to choose a specific viewing mode that exclusively displays deleted or archived emails. This enhancement empowers users with the capability to access historical email records, providing valuable insights into older messages.
* **Acknowledgement of Failed Delivery for Email Archival process**: We've implemented a new functionality that allows you to easily track the status of email archival processes. This feature provides information on the number of emails that failed to migrate to SharePoint as well as the number of successful migrations. This count is displayed on a weekly basis, enabling a quick and comprehensive overview of any migration issues. This helps us identify and address failed email migrations promptly, ensuring that data consistency remains intact.
_**Note:** "Please be aware that at the moment, this feature is accessible exclusively to Nebulaa administrators._
* **Modifications in SharePoint configuration page & renamed as DDA configuration**: We've implemented improvements to the design and user interface of the configuration page. These enhancements involve renaming toggle buttons and selectively hiding elements that are not in use when certain toggles are activated or deactivated.
* ** Enabled Auditing on the DDA configuration page**: We've activated auditing for all fields on the DDA configuration page. This means that any modifications made to the configuration settings will be recorded in the audit history, along with user information.

***

## 4.1.0.0 (September 12, 2023)
**Bugs Fixed in the release:**
* An issue with the Email Description Field During Migration. During the migration of emails from Dataverse to SharePoint, we encountered an issue related to the Email Description field. This issue arose when the description field contained an excessive amount of Data, causing disruptions in the migration process.

**Features introduced in the release:**
* **Enhanced Email Visibility for Company/Account Entities**: This functionality offers a seamless user experience, allowing you to effortlessly toggle the display of related contact emails at the form level. By doing so, users get a comprehensive view of all emails belonging to the account, including those from related contacts, in one consolidated location. This feature empowers users by providing a holistic perspective on account-related communication, facilitating better insights, and streamlined communication management.
* **Streamlined SharePoint Configuration Settings**: We have introduced a dedicated page for SharePoint configuration settings. This significant improvement eliminates the need to navigate through multiple steps to access SharePoint configuration settings, as was required in previous versions. Now, users can conveniently access and manage SharePoint configuration settings through a single, dedicated page, simplifying the configuration process and saving valuable time. This enhancement ensures a more user-friendly experience and facilitates efficient management of SharePoint settings.
* **Enhanced Filtering Capability for Form-Level Entities**: We have added a robust filtering feature to form-level entities, including Account, Contact, etc. With this enhancement, users can now efficiently filter emails based on their specific criteria and preferences. This feature empowers users to access and visualize filtered email data tailored to their unique needs, enhancing the overall usability of the application.
* **User-Controlled Email Deletion and Archival Pause**: We introduce a new feature that provides users with greater control over their email management. With this enhancement, users now have the ability to enable or disable email deletion from Dataverse and pause email archival to SharePoint using a simple toggle switch.
* ** Email Operations - Reply, Reply All, and Forward on DDA controls**: We have introduced a significant enhancement that simplifies email operations. Users can now perform actions such as Reply, Reply All, and Forward directly from the DDA interface, mirroring the functionality of MS Dynamics' out-of-the-box (OOB) email timeline.
* **Custom FetchXML Configuration for Bulk Email Deletion**:  We introduced a powerful new feature that allows users to tailor their email deletion criteria according to their unique requirements. With this enhancement, users can configure their own custom FetchXML for the Email deletion job.

***

## 3.9.0.0 (August 23, 2023)
**Bugs Fixed in the release:**
* An inconsistency existed between time zone format of D365 and SharePoint. This discrepancy resulted in inaccurate email date information being displayed.
* The sorting functionality for email records was not functioning correctly. The sorting was performed only on the displayed table records rather than all email records.
* The solution had unused components which were resulting in the solution size.
* An error was arising when attempting to conduct searches on table involving special characters.
* The table sorting functionality posed an issue when applied to multiple selected email records. In this scenario, the sorting process affected only the unselected records, leaving out those that were chosen.
* The emails of users who do not have Nebulaa-D365 Storage Management security role assigned; their respective emails were not getting Archived to SharePoint.
* The sorting functionality was functioning correctly in terms of arranging records in ascending or descending order. However, there was a mismatch between the sorting icons and the actual sorting order. For instance, applying an ascending sort displayed the descending icon and vice versa.

**Features introduced in the release:**
* **Logging Email Archival Failures**: We have initiated the process of generating failure logs for emails within the "Email migration log" table. This log provides a comprehensive list of emails that have encountered failures, along with corresponding failure details.
* **Failure Description for Email Migration Logs**: Within the description box of the email migration log, failure messages related to email migration will now be presented along with detailed information. This informative content will express the precise reasons behind the record's failure in the migration process, thereby aiding users in comprehending the root cause of the failure.
* **Automated installation**: Introduced package deployer and Console App Setup Utility to reduce manual steps during installation and setup.

***

## 1.0.0.0
This is first official release of DDA to show emails migrated from Dataverse to SharePoint online. Below are the core features included in the first release.
* First control is Main PCF control that shows all emails with ability to folder records.
* Second control is a form level PCF control that shows emails in record's context.
* Installation steps of the product are required to be performed manually.