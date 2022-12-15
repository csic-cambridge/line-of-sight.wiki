# Line of Sight Software Application HOW TO Guide
This user manual majors on the full version of Line of Sight.  The showcase version differences can be found at the end of the manual.

## User Login
All users must log into Line of Sight using one of the login providers set up by the system administrators.  Please select which login provider to use and follow the login instructions given. 

## Logged In State
Once logged in each user has a set of permissions to allow certain functions to be executed and others to be excluded.  There are two types of user: Non-super User and Super User.  A super user has all permissions and can access the whole system.  A non-super user has to have permissions granted to perform any function.  These permissions are set in the application by any super user.  
If a user does not have permission to perform a function, generally the button for that function will be disabled.  

The email address of the logged in user is shown top left of the page together with a '*' if they are a super user.

For the rest of the manual it is assumed the user has access to all functions.

## Navigating the Application
There are 3 high-level screens which are always accessible to a user plus the ability to logout.
1. Projects - shows the projects dashboard
2. Organisational Objectives - for managing Organisational Objectives
3. Super User - for managing user and project permissions (available only to super users)

### Projects Dashboard
The projects dashboard is where projects are managed.  Projects may be created, copied, renamed, deleted, exported, imported or the graph viewed.  In addition, data dictionaries may be imported.
It is not possible to create a project with the same name as another.
All projects are potentially visible to, and modifiable by, all other users depending on permissions assigned.  Any updates by a user will normally be reflected to all other users in near real time.
Rename, copy and delete are self expanatory functions.
#### Add New Project
A project can be created from scratch but needs some extra information other than a name
1. A functional output dictionary must be selected - this is fixed for the life of the project
2. An asset data dictionary must be selected - this is fixed for the life of the project
3. Optionally, functional outputs from another project can be imported (only from projects using the same functional output dictionary chosen for the new project - only these are shown in selection list)
4. Optionally, assets from another project can be imported (only from projects using the same asset dictionary chosen for the new project - only these are shown in selection list)
If the same project is used to import both functional outputs and assets then the links between them will alos be imported.

The current organisational objectives will automatically be added to the project as 'project organisational objectives'.

#### Export Project
A project may be exported for backup or so it can be imported at a later date to either the same system or another system altogether.  The file produced is not recommended to be editted though it is a text file.  It's extension is .los.

#### Import 
**Import Project File**
A .los file exported from any system may be imported and given any unique name. Importing into a different system will cause the original Project Organisational Objectives to be replaced by the Organisational Objectives of the importing system.

**Import Functional Output Dictionary and Asset Dictionary**
Allows the import and naming of new data dictionaries.


### Organisational Objectives
Organisational Objectives are managed at the organisational level.  Any changes are available to individual projects unless the objective has been removed from the project.

#### Add Organisational Objective
Clicking on 'Organisational Objectives' allows an Organisational Objective to be created.  Any unique title may be specified together with a single Organisational Information Requirement.

#### Edit Organisational Objective
Clicking on any existing Organisational Objective allows it to be modified.  Its title may be changed, and a new Organisational Information Requirement may be added or existing ones removed.

### Delete Organisational Objective
If an Organisational Objective is edited while it has no OIRs then a Delete button allows it to be deleted.  Note this will not necessarily delete a project organisational objective derived from it.

### Super User Dashboard
The Super User Dashboard allows permissions and super user status to be modified for any user.  First, select a user.  If that user is a super user they already have all the permissions to perform any function in the application.  All that can be done is to remove their super user status.

If the user is not a super user there are three options
1. Make them a super user
2. Grant or deny user based permissions
3. Grant or deny project based permissions for that user.

The permission names are self explanatory.  Some functions may require multiple permissions e.g. in order to view a project graph a user needs the user permission to 'View projects dashboard' and then the project permission, for that project, to 'View project graph'.

Please note that all new users have no permissions at all and will always need a super user to grant them the access that is required.

Once a permission is changed the update is done in near real time and the user will see the change immediately (unless a modal dialog box is open) if it affects their current page view.
  

## Project Graph View Graphical User Interface
The project graph view is divided into the following four sections, 
* Project Organisational Objectives
* Functional Requirements
* Functional Outputs
* Assets

## Functionality

### Edit Project Organisational Objectives
Please note that Project Organisational Objectives reflect the Organisational Objectives managed at the organisational level and so cannot be created at the project level by the user.
In order to modify a Project Organisational Objective, click on the rectangle for it. A pop-up window opens up as shown below.  


The Project Organisational Objective window displays the following, 
* Title updates available
   * This field is only visible if the parent Organisational Objective has had its title changed.  This allows the project to either accept the update(s) or keep the original title. Once accepted, all earlier changes will no longer be available.
* Organisational Information Requirement (OIR)
   * Lists all the OIRs associated with the Organisational Objective.  They may be selected or deselected so that only the ones required for this project are shown.
   * Linked FRs
Shows all Functional Requirement thsi Project Organisational Objective is linked to.  A link can be removed by deselecting it in the list.
* Delete
If there are no OIRs or Linked FRs at the start of the edit, a Delete button will be visible.  This this remove the Project Organisational Objective from the project (it cannot be retrieved).  It will not impact the parent Organisational Objective.

When a parent Organisational Objective is deleted from the system, the impact on a Project Organisational Objective depends on whether there are any links to Function Requirements. If there are, then a note will be visible saying 'Organisationally deleted'.  If not, then the Project Organisational Objective will automatically be removed.  If a Project Organisational Objective  is marked as organisationly deleted and all its links to Functional Requirements are subsequently removed, it too will be deleted.

#### Functional Requirements (FR)
Functional Requirements may be added, edited or deleted.

**Add Functional Requirement**

Click on the Functional Requirements button at the top of the screen and select Add Functional Requirement.
This will produce a pop-up window allow a mandatory title for the Functional Requirement to be specified and allow links to be created to any existing Functional Outputs.

**Edit Functional Requirement**

Clicking on an existing Functional Output will produce a pop-up window allow the title for the Functional Requirement to be modified, show existing links to Functional Outputs and allow further links to be created to any existing Functional Outputs.  It will also show any linked Project Organisational Objectives.

**Delete Functional Requirement**

When first editing an existing Functional Requirement, if there are no links to it or from it then a Delete button is available to delete the Functional Requirement.

#### Functional Outputs (FO)
Functional Outputs may be added, edited, deleted or imported.

**Add Functional Output**

Click on the Functional Outputs button at the top of the screen and select Add Functional Output.
This will produce a pop-up window allow a mandatory title to be selected from the Functional Outputs dictionary for the project.  The list will not include any alreay in use.  A new Functional Information Requirement may be added (a list of existing will be shown or a new one can be typed in).  Links to existing assets may also be created.

**Edit Functional Output**

Clicking on an existing functional output will produce a pop-up window showing the now fixed title of the Functional Output, a new Functional Information Requirement (FIR) may be added (a list of existing will be shown or a new one can be typed in). Existing FIRs may be removed.  Links to existing assets may also be created or removed.  Links from Functional Requirements are listed.

**Delete Functional Outputs**

When first editing an existing Functional Output, if there are no links to it or from it or any FIRs then a Delete button is available to delete the Functional Ouput.

**Import Functional Information Requirements**

Click on the Functional Outputs button at the top of the screen and select Import Functional Information Requirements.
Select a file which contains a comma delimited list of Functional Requirements with associated Functional Information Requirements.  These will be imported into the project.  See Appendix 1 for details of the format of this file.

#### Assets 
Assets may be added, edited, deleted or imported.

**Add Asset**

Click on the Assets button at the top of the screen and select Add Asset.
This will produce a pop-up window allow a mandatory title to be selected from the Assets dictionary for the project.  The list will not include any alreay in use.  A new Asset Information Requirement may be added (a list of existing will be shown or a new one can be typed in).  

**Edit Asset**

Clicking on an existing functional output will produce a pop-up window showing the now fixed title of the Functional Output, a new Asset Information Requirement (AIR) may be added (a list of existing will be shown or a new one can be typed in). Existing AIRs may be removed.    Links from Functional Outputs are listed.

**Delete Asset**

When first editing an existing Asset, if there are no links to it or any AIRs then a Delete button is available to delete the Asset.

**Import Assets**

Click on the Assets button at the top of the screen and select Import Asset Information Requirements.
Select a file which contains a comma delimited list of Assets with associated Asset Information Requirements.  These will be imported into the project.  See Appendix 2 for details of the format of this file.

## Links and mouse gestures in project graph 
Links and entities are normally shown in grey with the Information Requirements hidden.
* Hovering over an entity with the mouse will give an option to show or hide the Information Requirements for that entity if it has any (Functional Requirements do not have Information Requirements) 

* Clicking any entity will select all linked entities (cascaded) and highlight them (and their links) in blue. Double clicking again will revert to grey.  Double clicking another blue entity may update the highlighted entities as new links may be apparent.
* Double-clicking on any entity permits it to be edited
* Dragging from one entity to another in the next column to the right will create a link between the two entities.

### Log Out
Pressing the **Logout** button logs the user out of the system. The user is displayed the Login Screen again. 


## Showcase Differences
The showcase version is loaded from a static website and is totally independent of any other user.  It only supports one project at a time and the data for this is held in the browser itself.  The following are the main differences from the full version:
1. No login/logout.
2. Supports only one project at a time.
3. Projects may be exported and imported allowing the user to manage several sets of project data (.los_cs extension).
4. There are no permission restrictions, the user may use every function.
5. There is no Projects dashboard, Organisational Objectives page or Super User dashboard.
6. There is only one functional outputs dictionary and one assets dictionary.
7. There are no other import export capabilities.
8. The project export files are not compatible between the full and showcase versions.
9. The Project Organisational Objectives mirror the Organisational Objectives of the full version.

## Appendix 1
Format of imported Functional Information Requirements file.
* The file must be a 2 column csv file with no headings.
* The first column must be the key of the Functional Output (this is the text before the hyphen in the title), the second column is the FIR for that Functional Output.

## Appendix 2
Format of imported Asset Information Requirements file.
* The file must be a 2 column csv file with no headings.
* The first column must be the key of the Asset (this is the text before the hyphen in the title), the second column is the AIR for that Asset.