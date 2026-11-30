# SA-SAMS Export

ADAM allows for school data to be exported to an SA-SAMS compatible database. This database can be used for submission to district offices of the provincial departments of education for their reporting purposes.

## Submitting Information to District Offices

District offices will require print-outs and signatures from schools staff in order to accept the submitted databases and thus *ADAM EduTech is not able to assist with getting your schools SA-SAMS database to your local district office*.

Some schools have sent notifications that their district offices require them to run additional software to extract information from the SA-SAMS database. Other district offices seem to require the entire database. Please clarify with your district office what is required.

**We are unable to provide you with any support for using SA-SAMS.** You are encouraged, as far as possible, to make use of the support channels provided by your district office in order to best comply with their requirements. Each district office has the prerogative to request different information and ask you to follow different procedures. Unfortunately, we are simply unable to keep track of what each district office requires.

## General Principles Regarding Privacy of Information

ADAM exports a set of data that is required to have it pass the internal checks that are done by SA-SAMS. The district offices are mostly interested in learner and staff information. Therefore, we purposefully submit as little information as we can regarding parents. In fact, only the name of the first parent is submitted, with no contact information or ID numbers.

ADAM makes no attempt at exporting any assessment results to SA-SAMS. This is because ADAM’s markbook is so fundamentally different to SA-SAMS’s very structured markbook (which is drawn up by the letter to meet the CAPS assessment requirements). Should your school require to submit results of any form (including ANA results), these will need to be captured manually into SA-SAMS.

ADAM does export absentee information for Staff and Pupils, although if you do not use ADAM for your staff absentees - which seems to be a common pattern - then ADAM will simply submit your staff as being present on all teaching days.

## Getting Started

In order to get started, you will need to [verify your School Information](school-information.md#school-information) stored in ADAM. There are some significant changes to what is required for LURITS reporting and so your are encouraged to go through this information carefully if this is your first SA-SAMS submission. Once entered, it is not likely that you will need to revisit this information on a regular basis.

Check the school’s information by visiting **Administration → Site Administration → Edit school information**. Pay special attention to the fact that there are three tabs of information and there is information on all of those tabs that needs to be completed.

Check that the **Principal** field, under the **Principal Details** heading on the **School Info** tab, names the school’s principal. See [The School Principal](#the-school-principal).

If your school is registered with the Department of Basic Education as more than one school, each with its own EMIS number, set up a school profile for each one before you export. ADAM then makes a separate SA-SAMS export for each profile. See [School Profiles](#school-profiles).

## School Profiles

Some schools are registered with the Department of Basic Education as more than one school, for example a primary school and a high school on one campus. Each has its own EMIS number and its own principal, and each must make its own SA-SAMS submission. In ADAM, each of these schools is a **school profile**. A school registered as one school needs no profiles.

A profile has a name, the grades that school teaches, and its own values for any School Information field that differs, such as the EMIS number, the principal or the school name. Every field the profile does not change is taken from the School Information page. A correction made on the School Information page, such as a new street address, therefore reaches every profile that has not changed that field.

The School Information page itself is the **default profile**. It holds every grade that no other profile has. For a primary school and a high school on one campus, for example, add one profile for the high school and its grades. The School Information page then describes the primary school.

Profiles are used only by the SA-SAMS export.

To open the **School Profiles** page, click **Administration → Site Administration → Edit school profiles**. The School Information page and the first page of the SA-SAMS export also link to it.

> [!NOTE]
> You need the permission “Edit School Info (school\_info)” to see this page. It is the same permission as for the School Information page.

The page lists every profile with its grades. The default profile is listed first, with “(default)” after the school’s name. Its **Edit on the School Info page** link opens the School Information page. Every other profile has **Edit** and **Delete** links.

### Adding a profile

1.  Click **Add a profile**.
2.  Type a **Name**. This is what ADAM calls the profile. The school name sent to SA-SAMS is the separate **School name** field further down.
3.  Tick the **Grades** this school teaches. A grade belongs to one profile only, so grades that another profile already has are not offered.
4.  Below are the tabs and fields of the School Information page. Choose the **Principal** on the **School Info** tab, and type the **EMIS Number** on the **EMIS Survey** tab. A new profile must have both, so that it can never be sent to SA-SAMS as the default school by mistake. If either is empty when you save, ADAM opens the tab that holds it.
5.  Every other field has a **Same as default** tick-box. While it is ticked, the field shows the School Information value and cannot be edited, and the profile follows the School Information page when that value changes. Untick it to give the field a value for this profile only. Tick it again to go back to the School Information value.
6.  Click **Save profile** on the bar at the bottom of the screen.

![](assets/screenshots/sa-sams-export/sa-sams-export-09.png)

ADAM refuses to save a profile without a name, with a name another profile already has, or with no grades. If every grade now belongs to an extra profile, ADAM warns that the default school has no grades and will not be offered for export.

### Editing a profile

Click **Edit** next to the profile. The page is the same as for adding a profile. **EMIS Number** and **Principal** now have a **Same as default** tick-box as well. Leave both unticked: two profiles with the same EMIS number would be sent to SA-SAMS as the same school, and the export reports an error.

To change the default profile, change the School Information page.

### Deleting a profile

Click **Delete** next to the profile and confirm. Its grades go back to the default profile. The default profile cannot be deleted.

## Subject Configuration

An important step before you do your export is to ensure that all subjects in ADAM are linked to their corresponding Department of Basic Education subjects. This allows ADAM to ensure that the correct codes are used when submitting information, even though you might prefer to name them slightly differently.

Navigate to **Subjects → Subject Administration → Edit the Subjects**.

ADAM will show you a list of subjects. You will notice that the third column has the heading “DBE”. This column should show the official name of the subject, if it has been linked. If it has not been linked, the column will be blank.

![](assets/screenshots/sa-sams-export/sa-sams-export-01.png)

In the example above, notice that Mathematical Literacy, listed fifth in the table, does not have an entry in the DBE column.

To fix this, please click on the **edit** button next to any subject, and then choose the appropriate subject from the list for the **DBE Subject Link** option:

![](assets/screenshots/sa-sams-export/sa-sams-export-02.png)

More details on how to edit subjects can be found [elsewhere in this documentation](subjects.md#editing-a-subject).

### A note to schools who offer non-CAPS aligned curriculums

Some district offices will complain that the pupils from schools who offer Cambridge International Curriculum (CIE) or International Baccalaureate (IB) are not registered for any subjects because the subjects that are offered by the school simply have no DBE equivalents. Some district offices will be understanding of this fact, and others will insist, against all understanding, that pupils must be registered for some subjects.

Without advocating for or against any particular “solution”, some schools have found that their district offices are satisfied if by linking their curriculum subjects with a “similar” DBE subject. This gives the appearance that pupils are registered for some subjects at least.

Note that in spite of doing this, it is often impossible for these schools to ensure that all pupils offer a full, or valid, CAPS curriculum offering. This does not seem to be a primary concern at the District Office level.

## The School Principal

The principal is chosen in the **Principal** field, under the **Principal Details** heading on the **School Info** tab of the School Information page. The list holds the school’s current staff. Each [school profile](#school-profiles) chooses its own principal in the same field on the profile’s page.

In the SA-SAMS database, the principal is recorded only in the list of educators, and SA-SAMS recognises the principal by their post level. Every educator is sent with two pieces of information from their staff record, both found under **Employment Information**:

-   **Post Level** — one of Educator, HOD, Deputy Principal, Principal, Administrative or Other.
-   **Personnel Category** — sent as its SA-SAMS equivalent (see below). If the staff member is acting in a different post, **Acting Personnel Category** is sent as well.

Staff with a **Post Level** of Administrative or Other are sent as general staff, not as educators.

Each SA-SAMS export names one principal: the person chosen in the **Principal** field of the school or profile being exported. ADAM always includes that person in the export, even if they teach no class in the profile’s grades. Any other educator in the same export with the **Post Level** Principal is sent to SA-SAMS as a Deputy Principal. Their staff records do not change.

The chosen principal must be employed on the export date and must have the **Post Level** Principal. If either is not so, the verification report shows an error, and ADAM sends every educator with the **Post Level** Principal as a principal.

If no principal has been chosen, or the chosen person is no longer on the staff, ADAM guesses. For the School Information page, it takes a current staff member with the **Post Level** Principal, or failing that a current administrator. For any other profile, it takes the principal of the School Information page. The verification report names the person ADAM has guessed. Choose the principal to stop the guessing.

The LURITS export, the KZN EMIS export and the Clever sync also take the principal’s name from the person chosen on the School Information page.

### Recording a new principal

When the school appoints a new principal, update both people’s staff records.

For the **new principal**:

1.  Click on the “**Staff**” tab and, under the “**Staff Administration**” heading, click on “**Edit a staff member’s information**”. Choose the new principal.
2.  Under **Employment Information**, set **Post Level** to **Principal**.
3.  Set **Personnel Category** to the category your school uses for the principal. That category’s SA-SAMS equivalent must be “Principal”.
4.  Check that **Nature of Appointment** is not **Not Employed**. ADAM leaves anybody marked **Not Employed** out of the SA-SAMS export.
5.  Save the record.
6.  Open their **Employment History** and check that they have a contract that starts on or before the date you will use for the export. See [Employment contracts](staff-information.md#employment-contracts).
7.  Click on the “**Administration**” tab and, under the “**Site Administration**” heading, click on “**Edit school information**”. Choose the new principal in the **Principal** field and save. If they lead a school profile instead, choose them on that profile’s page.

For the **previous principal**:

-   If they have **left the school**, terminate their employment contract with the date they left. See [Staff who leave the school](staff-information.md#staff-who-leave-the-school). A staff member with an open contract is still exported as an educator, whatever else you change on their record. If their **Post Level** is still Principal, they are sent as a Deputy Principal.
-   If they are **still at the school** in another post, edit their record and change **Post Level**, **Personnel Category** and, if it applies, **Acting Personnel Category** to match the post they now hold.

### Checking the SA-SAMS equivalent of a personnel category

Your school can rename personnel categories, so the name you see on a staff record may differ from the one SA-SAMS uses. To check, click on the “**Staff**” tab and, under the “**Staff Administration**” heading, click on “**Manage Personnel Categories**”. The **SA-SAMS Category** column shows what ADAM sends for each category. To change it, click **edit** next to the category and choose a value for **SA-SAMS Equivalent**.

> [!NOTE]
> You need the permission “Manage the Personnel Categories (personnel-category:manage)” to see this page.

### SA-SAMS still shows the previous principal

SA-SAMS shows the previous principal when the database ADAM sends lists them in the principal’s post, or does not list the new principal in that post. Work through these causes in order:

1.  **The Principal field still names the previous principal.** Check the **Principal** field on the School Information page, or on the page of the profile you exported.
2.  **The new principal does not have the post level Principal.** ADAM then sends every educator with the **Post Level** Principal as a principal, including the previous principal if they are still employed on the export date. The verification report shows an error under **Principal**. Check the new principal’s **Post Level** and **Personnel Category**, and check the category’s SA-SAMS equivalent.
3.  **The export date is earlier than the change.** ADAM chooses which staff to include by the effective date of the export. If the new principal’s contract starts after that date, the verification report shows an error, and ADAM sends every educator with the **Post Level** Principal as a principal. ADAM uses each person’s **Post Level** and **Personnel Category** as they are *now*, not as they were on the export date.
4.  **The previous principal is still recorded in a principal’s post.** If they are still employed on the export date, ADAM sends them as a Deputy Principal, but their **Personnel Category** is sent unchanged. Terminate their contract if they have left, or change their **Post Level** and **Personnel Category** to their current post.
5.  **You opened an older database.** Every export builds a new SA-SAMS database from the beginning. Changes you make in ADAM reach SA-SAMS only in a database exported after the change. For the same reason, anything you type directly into SA-SAMS is not kept in the next export from ADAM.

The verification report lists, under **Notices**, every other educator with the **Post Level** Principal who will be sent as a Deputy Principal. To see which staff ADAM treats as employed on a given date, click on the “**Staff**” tab and, under the “**Lists and Labels**” heading, click on “**Historical staff scratch list**”. Enter the export date and include the **Post Level** field.

## Verifying Information in ADAM

ADAM performs some fairly basic checks on the information that is passed over to SA-SAMS. The warning messages are currently mainly limited to ID number validation checks, although there are a few others that are run.

If ADAM reports an error, you may still continue. There may well be staff and pupils whose ID numbers cannot be verified in time for submission and ADAM will do its best to work around these problems.

It should also be said that as yet, we have not had any of these databases submitted to the district offices for processing and so we are unable to guarantee that this export process currently works as it should. What we do know is that the information seems to be accepted by the SA-SAMS software as valid and thus our assumption is that if it is good enough for the software, it will be good enough for the district office to extract its information from. We cannot guarantee that your district office will be happy to accept information that has verification errors.

To verify the information visit: **Administration → DBE Administration → Perform SA-SAMS export**. Choose the date and, if your school has [school profiles](#school-profiles), the school to export. ADAM will then show its validation report.

![](assets/screenshots/sa-sams-export/sa-sams-export-03.png)

The first note is that if a pupil or teacher is marked as a South African citizen, they should have an ID number that validates. Their genders and dates of birth are also checked against their ID numbers for possible errors. If they do not, their reason for not having an ID number will be marked in SA-SAMS as “Other”.

Pupils also need unique administration numbers. ADAM will identify and alert you to any that do not.

ADAM also checks:

-   **School Info**: the details of the school being exported, such as its school name, telephone number and EMIS number. Each error links to the page where the value is corrected: the School Information page for the default profile, or the profile’s own page.
-   **School Profiles**: that no other profile has the same EMIS number.
-   **Principal**: that a principal has been chosen and is still on the staff. If not, the report names the person ADAM has guessed. The report also shows an error when the principal is not employed on the export date, has a **Nature of Appointment** of Not Employed, or does not have the **Post Level** Principal. See [The School Principal](#the-school-principal).

Under **Notices**, ADAM lists anyone who is the principal of more than one profile, and every other educator with the **Post Level** Principal who will be sent as a Deputy Principal. Notices are not errors.

When your school has profiles, the pupil and staff checks cover only the pupils and staff in the chosen profile’s export.

## Performing the Export

Choose an effective date for the Export.

![](assets/screenshots/sa-sams-export/sa-sams-export-04.png)

> [!NOTE]
> Note that by choosing a date in December, ADAM will automatically include progression information for your pupils.

If your school has [school profiles](#school-profiles), ADAM next asks which school to export. Each profile is listed with its grades. Click the one you want. A profile with no grades is not listed. A school with no profiles goes straight to the verification report.

ADAM will then show a verification report, with the name of the school being exported in the heading. Kindly note that this is not as thorough as the SASAMS checks that will be done with your deployed database, but does provide a good starting point for issues. Try to correct as many errors as you can.

![](assets/screenshots/sa-sams-export/sa-sams-export-05.png)

When your school has profiles, the export for a profile includes:

-   the pupils in the profile’s grades;
-   the educators who teach an academic class in those grades, and the profile’s principal;
-   every staff member with the **Post Level** Administrative or Other, whatever the profile.

Make a separate export for each profile.

Once you have corrected as much information as you can, click on the **Generate SA-SAMS Export** button at the bottom of the screen.

Please be patient while the database is compiled.

### Some notes about the performance of the database export

The database is not compiled on your server. This is because the variation of servers that ADAM is installed on, and that most of them are not Microsoft servers, makes it too difficult to maintain the necessary procedures on every server to export to a very specifically formatted Microsoft Access Database. Thus, to simplify our task, we have centralised the creation of these databases to happen on one centralised, properly configured server.

Your ADAM server will gather the necessary information that is to be stored to the database. This information is passed to a central server for insertion into the database. Currently this server is a temporary server hosted within our development workshop. This has a downside in that our network and internet connection need to be up and running in order for you to generate your database. We appreciate that this may cause frustration if something untoward does happen with our infrastructure but kindly ask for your patience as we iron out the kinks. Hosting this service in a cloud-based environment will improve this availability, but at a cost. Please bear with us as we make the transition.

Once our server has received your school’s data, it will import it into the SA-SAMS database. This database is sent back to your server and is made available for download.

Please click on the download link that is provided. Note that ADAM will only allow this database to be downloaded once. It is then removed from your server. This is done for privacy reasons. If the database is not downloaded within 10 minutes of it being generated, it will also be removed.

In summary, the process works as follows:

1.  You click on the “Generate Export” button.
2.  Data is compiled on your server.
3.  Data is transmitted to our central server.
4.  Our central server imports your data into an SA-SAMS database.
5.  Our server returns the SA-SAMS database to your server.
6.  Your server provides a download link to the SA-SAMS database.
7.  You download the database.
8.  Our server deletes its copy of the database.

## When Things Go Wrong

If the database is removed by one of the mechanisms described above, you will know because your browser won’t start downloading a file, and instead you will be directed back to the verification screen with the button to begin the export again.

If your export results in an error, you will be frustrated by the lack of insight that the error message provides. If you do get an error message, please do try the export again, but if it results in an error message, please send an email to [help@adam.co.za](mailto:help@adam.co.za) stating your school and, most importantly, the time that you tried to generate the database.

While we wish everyone an error free experience, this is the first iteration of this feature and we kindly ask your patience as we iron out any unexpected bugs and issues that may arise!

## What To Do Next...

Now that you have downloaded the database, you will need to open it with the SA-SAMS software to verify that the information has been imported correctly and that your database is valid and meets the SA-SAMS requirements. Sadly, this is beyond the scope of this help document and you are requested to pass queries about the operations and functions of SA-SAMS to your district office for resolution.

Information on where to download SA-SAMS and how to use it can be found [on the Tuthong website](http://www.thutong.doe.gov.za/administration/Administration/tabid/1570/Default.aspx).

There are **three** components to the installation and you must run the setup in sequence:

1.  Install the SA-SAMS base installation (“first time installation, Installation File”)
2.  Install the “EdusolSAMS Spread” package
3.  Install the latest “SA-SAMS version”

> [!WARNING]
> Note that, when you open SA-SAMS, you should see a version number in the title bar. Below, it shows “17.0.0.The first two digits correlate to the current calendar year: 17 corresponds with 2017. **If you *do not see* a version number in the title bar**, it indicates that the installation of the three components, discussed above, is incomplete.

Once installed, look for the “**EdusolSAMS**” icon in your Start menu. When opening the database, choose the “**On the Network**” option and then click on the  “**Browse…**” button to find the database you saved:

![](assets/screenshots/sa-sams-export/sa-sams-export-07.png)

Click on “**Continue**” to open the database.

The details to log into this database are as follows:

|Username|Password|
|-|-|
| administrator| admin        |

> [!NOTE]
> Please note that once you’ve opened the database, SA-SAMS will require you change this password to something more complicated. Please don’t lose the password: we cannot help recover it and a new export will need to be performed.

From this point, you will need to follow the specific instructions from your district office.
