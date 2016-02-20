# FHIR Sample creator

This project is an Angular  'Single Page Application' that has 2 purposes (and 2 target audiences):

 * To create sample files for a FHIR server
 * To develop an angular directive for building valid FHIR resources from a 'profile' resource - ie StructureDefinition

# Installation

 1. Clone (or download) the repository
 2. Set up a simple HTTP server that will serve the files to a browser. On a mac, the file 'startServer.sh' will start up the python HTTP server that serves up pages on port 8000 by default
 3. In a browser, navigate to *http://localhost:8000/sampleCreator.html*

# Usage
As described above, this app is really targetted to 2 distinct sets of users.

## Developers
There is a need in the FHIR community for a component that can generate sample fhir resources from profiles (StructureDefinition resources). These are useful for educational purposes, to help a profile designer understand what the conformant instances will look like, and to generate examples that are really helpful for other developers.

The current app goes some way towards meeting this need, but suffers from a number of bugs with the more complex resource types and doesn't manage extensions at all well. The hope is that a small community of developers will add their expertise to enhancing the component - effectively moving it from the current 'single developer' project to one supported by a community.

## FHIR Users