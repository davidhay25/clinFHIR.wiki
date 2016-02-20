# FHIR Sample creator

This project is an Angular 'Single Page Application' that has 2 purposes (and 2 target audiences):

 * To create sample files for a FHIR server
 * To develop an angular directive for building valid FHIR resources from a 'profile' resource - ie StructureDefinition

There is an on-line version of the current release hosted [here](http://107.170.196.80/sampleCreator.html).

## Developers
There is a need in the FHIR community for a component that can generate sample fhir resources from profiles - which are actually [StructureDefinition](http://hl7.org/fhir/structuredefinition.html) resources. These are useful for educational purposes, to help a profile designer understand what the conformant instances will look like, and to generate examples that are really helpful for other developers.

## FHIR Users

# Local Installation

 1. Clone (or download) the repository
 2. Set up a simple HTTP server that will serve the files to a browser. On a mac, the file 'startServer.sh' will start up the python HTTP server that serves up pages on port 8000 by default
 3. In a browser, navigate to *http://localhost:8000/sampleCreator.html*

# Local Usage
As described above, this app is really targetted to 2 distinct sets of users.
