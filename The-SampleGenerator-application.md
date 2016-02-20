# Sample Generator User Interface
When the SampleGenerator is loaded the following page is displayed:

![](https://github.com/davidhay25/FHIRSampleCreator/blob/master/images/MainUI.png)

There are 2 main modes of operation which you can select by the appropriate tab.

* Creating sample data. In this mode you enter the demographics of the patient you wish to create (they are defaulted from a randomizing function) and then create the patient and a set of sample resources by clicking the 'Create' button to the right. The sample resources are currently automatically created by randomly selecting from a fixed list. Encounters, Conditions, Appointments, Observations and a Problem List are currently created.
* Viewing existing sample data. In this mode you can select from the list of patients that the tool has created against the currently selected server and view their resources. You can also create new resources of any type by clicking the 'new resource' link to the upper right of the screen. It is this option that will invoke the Resource Builder.

## Creating base sample data
Currently this is a very simple UI. If the demographics are acceptable, then click the 'Create' button to the left, followed by the 'Create Sample Data' button that will be shown. The Patient resource will be created, followed by the sample resources. Following this, the patient will appear in the selection box for the second mode (View existing data).

Make sure that you have selected the server where you wish the data to be stored first from the selection to the upper right. The 'Local Server' option will only work if the application is running in a local environment, and there is a FHIR server also running locally on port 8080. You can add new servers to the list by updating the config object in the appConfigSvs.js file.

## Viewing existing resources for a patient
When this mode is selected, there will be a combo box to the upper left with all the Patient resources that were created by the tool against the currently selected server (These are patients whose 'managingOrganization' property is the Organization resource that represents the sample generator tool).

Selecting a patient will display a set of buttons with all the resource types currently associated with this patient. Selecting a type will display a list of all of the concrete resources of that type, and selecting a resource will show the contents of the resource in json form, and the incoming and outgoing references to/from that resource. Selecting one of the referenced resources will place it in focus (along with it's references), allowing you to quickly navigate the 'network' of resources associated with this patient.

![](https://github.com/davidhay25/FHIRSampleCreator/blob/master/images/resourceSelected.png)

Selecting the 'Vitals' tab to the lower left will display a table of vitals - Observations that are in a specific set of codes (see the observations array in services.js for the list). The purpose of this is simply to demonstrate how Vitals are represented in FHIR.

![](https://github.com/davidhay25/FHIRSampleCreator/blob/master/images/vitals.png)

### Building a new resource
The link 'new resource' will display the resource builder. There is a drop down on the left where a resource type can be selected. After selection, the structure of the resource type is shown as it if for the main clinFHIR application.

![](https://github.com/davidhay25/FHIRSampleCreator/blob/master/images/builder.png)

Note that not all of the clinFHIR functionality is yet enabled - for example only base resource types can be selected (no profiles or extensions) and parking a resource won't work. These features will progressively be added.

For more details, there is [a wiki page](https://clinfhir.atlassian.net/wiki/display/CLIN/Introduction) which is a wee bit out of date, and a number of [posts in FHIRBlog](http://fhirblog.com/category/clinfhir/)

(but is fair to say that documentation lags behind development!


  