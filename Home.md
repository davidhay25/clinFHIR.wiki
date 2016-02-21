# FHIR Sample creator

This project is an Angular 'Single Page Application' that has 3 main purposes (and 2 target audiences):

* To create and display sample files for a FHIR server
* Display the relationships between resources
* To develop an angular directive for building valid FHIR resources from a 'profile' resource - ie StructureDefinition

There is an on-line version of the current release hosted [here](http://107.170.196.80/sampleCreator.html).

[This link](http://fhirblog.com/category/clinfhir/) is to a number of posts in fhirblog.com that talks about talks about the clinFHIR tool.  A number of them also discuss the Resource Builder.


## For Developers
There is a need in the FHIR community for a component that can generate sample fhir resources from profiles - which are actually [StructureDefinition](http://hl7.org/fhir/structuredefinition.html) resources. These are useful for educational purposes, to help a profile designer understand what the conformant instances will look like, and to generate examples that are really helpful for other developers.

## For Clinicians & Analysts
The tool serves primarily an educational purpose by allowing users to create sample resources and then to view the resources themselves and the relationship between the resources. There are a number of views provided:
* the structure of each resource (selected from a list)
* the references between resources. When a resource is selected, the references from that resource to others (outgoing) and to that resource from others (incoming) are displayed and can be selected.
* a 'vitals' view that takes specific observation codes and displays a table of those values changing over time

# Local Installation

 1. Clone (or download) the repository
 2. Set up a simple HTTP server that will serve the files to a browser. On a mac, the file 'startServer.sh' will start up the python HTTP server that serves up pages on port 8000 by default
 3. In a browser, navigate to *http://localhost:8000/sampleCreator.html*


