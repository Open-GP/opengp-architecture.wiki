
<br/>

## GP Connect API
* [GP Connect Repository](https://github.com/nhsconnect/gpconnect) - The source repository for the GP Connect specification. 
> * [Pages](https://github.com/nhsconnect/gpconnect/tree/develop/pages) - Contains numerous markdowns outlining specifications that need to be met to comply with the GP Connect standard. 
> * [Foundations](https://github.com/nhsconnect/gpconnect/blob/develop/pages/foundations/foundations.md) - Covers the basic API requirements and prerequisites needed to use the GP Connect APIs.
* [Resource structure definitions](http://orange.testlab.nhs.uk/) - Provides a detailed structure of a resource.
> * [Practitioner](https://fhir.nhs.uk/STU3/StructureDefinition/CareConnect-GPC-Practitioner-1) - Represents the healthcare professional directly or indirectly involved in the provision of healthcare related services.
> * [Location](https://fhir.nhs.uk/STU3/StructureDefinition/CareConnect-GPC-Location-1) - Provides information and details on the physical location and the services provided
> * [Patient](https://fhir.nhs.uk/STU3/StructureDefinition/CareConnect-GPC-Patient-1) - Represents the patient involved in the provision of healthcare related services
> * [Appointment](https://fhir.nhs.uk/STU3/StructureDefinition/GPConnect-Appointment-1) - Provides information on the booking of a healthcare event
> * [Slot](https://fhir.nhs.uk/STU3/StructureDefinition/GPConnect-Slot-1) - Provides time-slots on a schedule that may be available to book for an appointment.
> * [Organisation](https://fhir.nhs.uk/STU3/StructureDefinition/CareConnect-GPC-Organization-1) - Represents the organisation that employs the healthcare professional.

* [Interaction IDs](https://developer.nhs.uk/apis/gpconnect-1-2-7/integration_interaction_ids.html#foundations-interactions) - A list of GP Connect API interaction IDs

### API Definitions
> * [Register a patient](https://developer.nhs.uk/apis/gpconnect-1-2-7/foundations_use_case_register_a_patient.html) - Registering a patient with an organisation
> * [Find a patient](https://developer.nhs.uk/apis/gpconnect-1-2-7/foundations_use_case_find_a_patient.html) - Finding a patient resource by business identity
> * [Read a patient](https://developer.nhs.uk/apis/gpconnect-1-2-7/foundations_use_case_read_a_patient.html) - Reading a patient resource
> * [Find a practitioner](https://developer.nhs.uk/apis/gpconnect-1-2-7/foundations_use_case_find_a_practitioner.html) - Finding a practitioner resource by business identity
> * [Read a practitioner](https://developer.nhs.uk/apis/gpconnect-1-2-7/foundations_use_case_read_a_practitioner.html) - Reading a practitioner resource
> * [Find an organisation](https://developer.nhs.uk/apis/gpconnect-1-2-7/foundations_use_case_find_an_organisation.html) - Finding an organisation resource by business identity
> * [Read an organisation](https://developer.nhs.uk/apis/gpconnect-1-2-7/foundations_use_case_read_an_organisation.html) - Reading an organisation resource
> * [Read a location](https://developer.nhs.uk/apis/gpconnect-1-2-7/foundations_use_case_read_a_location.html) - Reading a location resource

<br/>

## GP Connect demonstrator
> An Interactive API documentation for GP Connect API 1.2.7 (STU3). Defines the expected requests and simulates response using a test server.

<br/>

* [GP Connect demonstrator code base](https://github.com/nhsconnect/gpconnect-demonstrator) - Github repo
* [Demonstrator data](http://orange.testlab.nhs.uk/demonstrator-test-data.html) - Data related to the demonstrator
* [Postman Samples](http://orange.testlab.nhs.uk/) - Allows test calls against the API reference implementation.
* [Foundations](http://orange.testlab.nhs.uk/swagger-v1-appointments.html) - Covers Metadata, Patient, Practitioner, Organisation and Location endpoints
* [Appointment Management](http://orange.testlab.nhs.uk/swagger-v1-appointments.html) Covers interacting with Slots and Appointments

## FHIR
> FHIR is a standard describing data resources and an application programming interface (API) for exchanging electronic health records 
* [Overview](http://www.hl7.org/implement/standards/fhir/STU3/overview-dev.html) - A developer-friendly introduction to the FHIR specification.
* [FHIR STU3](https://www.hl7.org/fhir/stu3/) - An introduction to the version of Fhir being used in GP Connect
* [OpenMRS FHIR (STU3)](https://github.com/openmrs/openmrs-module-fhir) - Github repo for module implementing a FHIR interface for OpenMRS
* [OpenMRS FHIR (FHIR R4)](https://github.com/openmrs/openmrs-module-fhir2) -  Currently under development and implements the latest version - FHIR R4 

<br/>

## Spine
 > Spine supports the IT infrastructure for health and social care in England.
* [Overview](https://digital.nhs.uk/services/spine) - An overview of Spine.
* [Spine Directory Service](https://developer.nhs.uk/apis/gpconnect-1-2-7/integration_spine_directory_service.html) An endpoint and identifier directory for Spine and Spine connected systems, containing information on accredited systems, services and NHS registered users

<br/>

## Other NHS specific Resources
> General helpful resources

* [Personal Demographic Service](https://developer.nhs.uk/apis/gpconnect-1-2-7/integration_personal_demographic_service.html) - Tracing of patients to obtain their NHS number, date of birth and current registered GP organisation.
* [NHS Number Validation](https://github.com/health-and-care-developer-network/health-and-care-developer-network/blob/master/source/number/number/uk/nhs/hdn/number/NhsNumber.java) Repository containing logic for NHS number validation



