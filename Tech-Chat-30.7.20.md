## Topics

* Review of [Tech Chat actions from last week](https://github.com/Open-GP/opengp-architecture/wiki/Tech-Chat-21.7.20)

* **QA: Search a practitioner story** - Trystan/Stephanie/Olivia

   -- **Question: Capability Statement test - should we have a test that makes a request to the /metadata/ endpoint? If so, where? (I created this test in the PractitionerProviderWebTest for now, but wonder if it belongs elsewhere.)** - Trystan

     > Yes - as there is a feature test for the capability statement for each action and resource combination, we should have a separate web test for hitting this endpoint.

   -- **Question: @ParameterizedTest JUnit5 annotation - we can use it to give parameters to tests if we want to reduce the test file length, but at what cost for readability?** - Trystan

     > 

   -- **Showcase and feedback: Operation outcome refactoring - creation of GPConnectCoding enum and creation of test helpers. Question: Is it possible to have a test class that is shared between modules?** - Trystan

     >

   -- **Question: Should we move the logic currently contained in the interceptors in to a validation package within our API?** - Trystan

     >

* **In Dev: Add SDS Role Profile Identifier field to Practitioner story** - Olivia/Mircea/Trystan

   -- **Question: How should we approach [inconsistencies](https://docs.google.com/spreadsheets/d/16brri4-WBnP8GMCAlsT4FEaHN6vxdHYHg2vBKMRJCT4/edit?usp=sharing) between docs and feature tests, as we're coming up against them increasingly frequently** - Olivia

     >

   -- **Question: Should we swap the roles/responsibilities of resource services and mappers classes?** - Trystan

     >

* **Tests: Provider test have a dependancy on: https://orange.testlab.nhs.uk/gpconnect-demonstrator/v1/fhir**

   -- **Question: Should make a local copy of the data, so we no-longer have that dependancy?** - Joel 


## Actions

-- Create separate web test file for metadata endpoint - Trystan

-- Move edge test cases down from the web test level to the unit test level for all resources - Team

-- Document any inconsistencies that arise in the [spreadsheet](https://docs.google.com/spreadsheets/d/16brri4-WBnP8GMCAlsT4FEaHN6vxdHYHg2vBKMRJCT4/edit#gid=0) - Team

- [x] Create a card to make a copy of our test demonstrator data locally for tests - Joel