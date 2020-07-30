## Topics

* Review of [Tech Chat actions from last week](https://github.com/Open-GP/opengp-architecture/wiki/Tech-Chat-14.7.20)

* **QA: Search a practitioner story questions** - Trystan/Stephanie/Olivia

   -- **Interceptor organisation and how they work with the server** - Trystan/Stephanie/Olivia

     > Each interceptor that is created should be request-driven - split in to url problems, header problems, etc.

   -- **How should we assert on Operation Outcomes (currently two ways to do it)** - Trystan/Stephanie

     > We should be checking the structure and content of the Operation Outcome - in one method in one place, so that it's reusable.

   -- **What the no argument endpoint should return for each resource (/Patient/, /Practitioner/, /Location/, etc)** - Trystan/Olivia

     > According to the GPConnect feature tests, these endpoints should return an Operation Outcome explaining that exactly one identifier needs to be provided.

   -- **Validation for SDS user id for Search for a practitioner - should this be done and how?** - Trystan/Olivia

     > No - validation does not need to be done in the context of searching for a practitioner - as there are only two cases:
       1. If the SDS user id is invalid or is valid but is not mapped to a practitioner, the search will return an empty list.
       2. If the SDS user id is valid and mapped to a practitioner, the search will return a list with the practitioner inside.
       Therefore the search only needs to know these cases, rather than the validity of the SDS user id.

   -- **Test coverage (combination of web tests and unit tests)** - Trystan/Olivia

     > For unit tests, test coverage of what they are testing (usually one method in a class) should be 100%.

* **A new test coverage tool** - Joel

   > For anyone who wishes to use the VSCode editor to develop, there is a test coverage tool called [Jacoco](https://mvnrepository.com/artifact/org.jacoco/jacoco-maven-plugin).

* **Separate business logic from the providers** - Joel/Mircea

   > The business logic for the patient provider has been moved out to a patient service class - this can be done in further stories to other resources.

* **GPConnectExceptions** - Mircea

   > There is now a GPConnectExceptions class which will generate common exceptions, like a bad request exception. We should use this class elsewhere going forward.

* **Test Strategy diagram** - Mircea

   > This diagram can be seen [here](https://github.com/Open-GP/opengp-architecture/blob/master/Diagrams/test-strategy.jpg).

## Actions

-- [x] **Create a wiki page for this tech chat session** - Trystan - **DONE**

* **Create request-driven interceptors going forward** - Team - **DONE**

* **Assert on Operation Outcomes in the more comprehensive way and reuse this method** - Team - **DONE**

* **Research if it’s possible to catch requests in the Provider instead of creating Interceptors** - Trystan - **DONE**

* **Find out what the no argument endpoint should return for each resource** - Trystan - **DONE**

* **Add integration tests placeholder card** - Trystan - **DONE**