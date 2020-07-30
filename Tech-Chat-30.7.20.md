## Topics

* Review of [Tech Chat actions from last week](https://github.com/Open-GP/opengp-architecture/wiki/Tech-Chat-21.7.20)

* **QA: Search a practitioner story** - Trystan/Stephanie/Olivia

   -- **Question: Capability Statement test - should we have a test that makes a request to the /metadata/ endpoint? If so, where? (I created this test in the PractitionerProviderWebTest for now, but wonder if it belongs elsewhere.)** - Trystan

     > Yes - as there is a feature test for the capability statement for each action and resource combination, we should have a separate web test for hitting this endpoint - it should be moved to its own web test file.

   -- **Question: @ParameterizedTest JUnit5 annotation - we can use it to give parameters to tests if we want to reduce the test file length, but at what cost for readability?** - Trystan

     > The @ParameterizedTest should only be used for a test that has multiple data points to input/expect, but has the same logic applied each time. Therefore in our web tests scenario, it shouldn't be used for now as we make different assertions for each test case. However, the problem of a long test file actually comes from the fact that many of the cases belong to a different testing layer - the unit testing level, rather than the web test level in this case.

   -- **Showcase and feedback: Operation outcome refactoring - creation of GPConnectCoding enum and creation of test helpers. Question: Is it possible to have a test class that is shared between modules?** - Trystan

   -- **Question: Should we move the logic currently contained in the interceptors in to a validation package within our API?** - Trystan

     > Interceptors should only deal with request specific logic, such as authentication and headers, not domain logic. Therefore as long as we only deal with request specific logic, we can use interceptors to validate the request. If the logic is linked with an identifier, this is domain specific and therefore needs to be dealt with elsewhere (probably near the endpoint).

* **In Dev: Add SDS Role Profile Identifier field to Practitioner story** - Olivia/Mircea/Trystan

   -- **Question: How should we approach [inconsistencies](https://docs.google.com/spreadsheets/d/16brri4-WBnP8GMCAlsT4FEaHN6vxdHYHg2vBKMRJCT4/edit?usp=sharing) between docs and feature tests, as we're coming up against them increasingly frequently** - Olivia

     > We should document inconsistencies/issues as a team so that we can talk about them and resolve them as a team.

   -- **Question: Should we swap the roles/responsibilities of resource services and mappers classes?** - Trystan

     > The responsibilities of the different classes will likely change with the cards that are currently in dev, so it would be best to deal with this question once these have been done.

* **Tests: Provider test have a dependancy on: https://orange.testlab.nhs.uk/gpconnect-demonstrator/v1/fhir**

   -- **Question: Should make a local copy of the data, so we no-longer have that dependancy?** - Joel

     > Yes we should - mainly because the data that we are extracting from the endpoint is small and it would prevent us from being blocked on cards (e.g. if the test demonstrator went down again).

## Actions

- [ ] Create separate web test file for metadata endpoint - **Trystan**

- [ ] Move edge test cases down from the web test level to the unit test level for all resources - **Team**

- [ ] Document any inconsistencies that arise in the [spreadsheet](https://docs.google.com/spreadsheets/d/16brri4-WBnP8GMCAlsT4FEaHN6vxdHYHg2vBKMRJCT4/edit#gid=0) - **Team**

- [x] Create a card to make a copy of our test demonstrator data locally for tests - **Joel**