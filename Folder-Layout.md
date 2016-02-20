# Folder layout

## artifacts
Configuration files such as *options.json* which contains options for the sample generation (eg resources to use, sample codesets etc)

## css
Style sheerts and image files
## fonts
Fonts
## includes
HTML files that are 'included' in the main html file
## js
JavaScript files used by the sample creator (not the resource builder ).

* *appConfigSvc.js* - returns the configuration object - noteably the servers to use. Also used by the resource builder
* *controllers.js* - the controller for the sample creator
* *filters.js* - filter definitions
* *resourceSvc.js* - a service that is used for instantiated resoruces. Currently generates the inwards and outwards resource references that are displayed when an existing resource is selected in the sample creator
* *services.js* - services used by the resource creator.

## prTemplates
HTML 'include' files that are used by the resource builder and are specific for each datatype. They are included by the renderProfile.html file.

## resourceBuilder
 The files used by the resource Builder directive.
  * *allResources.json* - a list of the base resources in fhir. Used when displaying the list of standard resource types  for a user to select. If 'reference' is true, then that indicates a resource type that is not referenced by a patient.
  * *confirmNewResource.html* - used when saving a new resource
  * *rbFrameCtrl.js* - the controlled file used by the sample creator when 'hosting' the resource builder directive. The directive requires a number of properties to be set, and exposes a number of events during its operation. This controller manages those funtions.
   * *rsServices.js* - A service that exposes functions used by the resource builder. An attempt to keep the resource builder size reasonable!
   * *renderProfile.js* - the javascript code used by the resource builder.
   * *renderProfile.html* - the directive html file. It includes the prTrmplates used to generate the UI
   * *vsBrowser.html/js* - the ValueSet browser files. Allows a user to example a valueset to see what it contains.
