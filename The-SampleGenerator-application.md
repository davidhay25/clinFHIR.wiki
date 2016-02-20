# Sample Generator User Interface
When the SampleGenerator is loaded the following page is displayed:

![](https://github.com/davidhay25/FHIRSampleCreator/blob/master/images/MainUI.png)

There are 2 main modes of operation which you can select by the appropriate tab.

* Creating sample data. In this mode you enter the demographics of the patient you wish to create (they are defaulted from a randomizing function) and then create the patient and a set of sample resources by clicking the 'Create' button to the right. The sample resources are currently automatically created by randomly selecting from a fixed list. Encounters, Conditions, Appointments, Observations and a Problem List are currently created.
* Viewing existing sample data. In this mode you can select from the list of patients that the tool has created against the currently selected server and view their resources. You can also create new resources of any type by clicking the 'new resource' link to the upper right of the screen. It is this option that will invoke the Resource Builder.

## Creating base sample data

## Viewing existing resources for a patient