* FHIR (Fast Healthcare Interoperability Resources) is a standard for exchanging healthcare information electronically.

* FHIR is the old implementation and FHIR2 is the more recent implementation of the FHIR standard- the one we care about.

* r3 and r4 are versions of FHIR.

* FHIR2 is built for the r4 version but has support for the r3 version too.

* GPConnect uses r3 and OpenMRS uses r4.

* Therefore when we retrieve an OpenMRS resource, we need to convert it to an r4 FHIR resource, then to an r3 FHIR resource so that it is consistent with the version being used by GPConnect.

* The conversion of r4 FHIR resource --> r3 FHIR resource is handled by a convertor in the HAPI Library that we make use of.
<br/>

### This example uses the flow for reading a patient

1. OpenMRS Patient Resource is retrived from the patient table in the database

2. OpenMRS Patient Resource is converted to a Fhir(r4) Patient Resource by `toFhirResource()` in PatientTranslator.java

3. Fhir(r4) Patient Resource is converted to Fhir(r3) Patient Resource by `Patient30_40.convertPatient` convertor that is part of the HAPI Library

4. Fhir(r3) Patient Resource is enhanced in `GPConnectPatientProvider.java`: `nhsPatientMapper.enhance(patient)`

<br/>
<br/>
<img src="https://raw.githubusercontent.com/Open-GP/opengp-architecture/master/Diagrams/FHIR-r4-r3-patient.png" width="650"/>