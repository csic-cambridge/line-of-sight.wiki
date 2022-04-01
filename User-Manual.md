# Line of Sight Software Application HOW TO Guide

## User Login
When user access line of sight url, the user is presented with a Login Screen as shown in Figure below, 

![Figure - 1](https://user-images.githubusercontent.com/31726985/161172815-9ea31a3d-3494-45e0-881e-d0bdf196023c.png)

## Information Requirement Graphical User Interface
Once logged in, user is presented with an intuitive graphical interface. The interface is divided into the following four sections, 
* Organisation Objectives
* Functional Requirements
* Functional Output
* Assets

![image](https://user-images.githubusercontent.com/31726985/161179979-634f2534-fb66-4cc1-a541-b297d792674d.png)

The top panel of the User interface shows four buttons for each section in the graph and a Reload and Logout button on the right of the panel as shown in figure below, 

![image](https://user-images.githubusercontent.com/31726985/161180271-e74f9224-9c01-49ab-b44f-c441a1986303.png)

## Functionality

### Add / Edit Organisation Objectives
In order to add a new organisational objective or edit an existing one, select **Organisational Objectives** button. A pop-up window opens up as shown below, 

![image](https://user-images.githubusercontent.com/31726985/161180527-77c7942b-2808-44ba-ae3a-984aa780c394.png)

The Organisational Objective window displays the following, 
* Title Text Field
   * This is a mandatory field and user will not be able to add / edit an objective without inserting a value into it. 
* Organisational Information Requirement (OIR)
   * New OIR Text Field
      * User can insert any descriptive text relating to the OIR
   * Linked OIR
      * This lists all the OIRs that are linked to an existing Organisational Objective.
      * Each linked OIR has a corresponding **checked** box, unchecking the box will remove that OIR from the selected Organisational Objective
      * This will be empty if creating a new Organisational Objective.
* Functional Requirements (FR)
   * Linked FRs 
      * List all the FRs, the Organisational Objective is linked to.
   * Drop-down Panel   
      * To link more FRs to the Organisational Objective.
      * This panel only contains FRs that are already existing in the system.
      * If an Objective needs to tbe linked to a new FR, then **Functional Requirements** section needs to be referred to create a new FR. 
      * The FR in the list show the link between the selected Organisational Objective and the FR on the Graph page
      * Each linked FR has a corresponding **checked** box, unchecking the box will remove that link between the Organisational Objective and the FR

### Add / Edit Functional Requirements (FR)
In order to add / edit an FR, select **Functonal Requirments** button, a new window pops up as shown in the image,

![image](https://user-images.githubusercontent.com/31726985/161182014-c0e23628-1dc4-4071-81ca-c9dc0151ca45.png)

The Functional Requirements window displays the following, 
* Title
   * This field is mandatory and an FR cannot be added or edited if text is not inserted. 
* Functional Output (FO)
   * Linked FOs 
      * List all the FOs, the Functional Requirement is linked to.
   * Drop-down Panel   
      * To link more FOs to the Functional Requirement.
      * This panel only contains FOs that are already existing in the system.
      * The FO in the list show the link between the selected FR and the FO on the Graph page
      * Each linked FO has a corresponding **checked** box, unchecking the box will remove the link between the FR and the FO

### Edit Functional Outputs (FO)
**Please Note** Functional Output is based on the [Uniclass 2015 Table EF](https://toolkit.thenbs.com/uniclass/ef/) specification. User is not able to add any new Functional Output and only has the ability to edit it. 

In order to edit an FO, select **Functional Output** button, a new window pops up as shown in the image,

![image](https://user-images.githubusercontent.com/31726985/161183463-26342680-bd5a-42f5-9a64-1c342919eb8a.png)

The functional Output window displays the following, 
* Title
   * This is a drop-down field and user can only select an existing FO based on the specification.
   * This field is mandatory and an FO cannot be edited if this is left empty 
* Functional Information Requirement (FIR)
   * New FIR Text Field
      * A new FIR can be defined to link to the FO
   * Linked FIRs
      * This lists all the FIRs that are already linked to the FO
      * The FIRs in the list display a **checked** box, unchecking the box will remove the corresponding FIR from the FO
* Assets
   * Linked Assets
      * This displays list of Assets that are linked to the FO
      * The Assets in the list show the link between an FO and Assets on the Graph page
      * Each linked Asset has a corresponding **checked** box, unchecking the box will remove that link between the FO and the Asset

### Edit Assets
**Please Note** Assets is based on the [Uniclass 2015 Table SS](https://toolkit.thenbs.com/uniclass/ss/) specification. User is not able to add any new Asset and only has the ability to edit it. 

In order to edit an Asset, select **Assets** button, a new window pops up as shown in the image,

![image](https://user-images.githubusercontent.com/31726985/161187284-517a73ba-b38a-40aa-8a3f-7baa50aeddc8.png)

The Assets window displays the following,
* Title
   * This is a drop-down field and user can only select an existing Asset based on the specification.
   * This field is mandatory and an Asset cannot be edited if this is left empty 
* Asset Information Requirement (AIR)
   * New AIR Text Field
      * A new AIR can be defined for the selected Asset
   * Linked AIR
      * This displays list of AIRs that are linked to the Asset
      * Each linked AIR has a corresponding **checked** box, unchecking the box will remove that AIR from the Asset List

### Log Out
Pressing the **Logout** button logs the user out of the system. The user is displayed the Login Screen again. 