Welcome to the eDAIRY GitHub Wiki home page.

# Introduction, background

## The use case
eDAIRY is developed in The Nederlands as a standard interface for data exchange with dairy companies.
The eDAIRY REST Json interface is to be used for digital machine-to-machine data exchange with dairy companies (cow milk as well as goat milk), for instance between:

* the farmer’s management information system (FMIS) and the dairy company
* the farmer's accountant and the dairy company
* the farmer’s feed supplier and the dairy company
* the farmer’s breeding organisation and the dairy company

## eDAIRY message types
To be able to provide the DAIRY data, depending on the role and the permissions of the requesting party, three different message types are specified:

* eDAIRY Delivery message
* eDAIRY Quality message
* eDAIRY Invoice message

The Delivery message is to retrieve data about each milk delivery by each farmer; it is mainly about the delivery date-time and the quantity of delivered milk.
The Quality message is to retrieve data about the quality of the delivered milk; it concerns for instance the amount of protein, fat, lactose, etc.
The Invoice message reports the details about the payments of each milk delivery.

All three messages are based on the same overall data model (the same UML class model).

## Transition, from EDI-Zuivel to eDAIRY
The eDAIRY message set is developed to replace, in time, the existing Dutch EDI-Zuivel standard messages.
Besides the standard eDAIRY REST Json messages, eDAIRY also covers the agreements about the architecture / infrastructure and protocol to be used for sharing the data.
For this, functional and technical requirements were drafted (only available in Dutch language):

* [EDI-Zuivel nw berichtenset, uitgangspunten & randvoorwaarden](https://github.com/AgroConnect-Dairy/Home/blob/main/guidelines/design%20principles/180625.EDI-Zuivel%20nw%20berichtenset%2C%20uitgangspunten%20%26%20randvoorwaarden.pdf)
* [Requirements Berichtenset EDI-Zuivel nw](https://github.com/AgroConnect-Dairy/Home/blob/main/guidelines/design%20principles/181025.Requirements%20Berichtenset%20EDI-Zuivel%20nw%2C%20v18p13.pdf)
* [Specificatie datauitwisseling EDI-Zuivel nw](https://github.com/AgroConnect-Dairy/Home/blob/main/guidelines/design%20principles/190301.Specificatie%20datauitwisseling%20EDI-Zuivel%20nw%2C%20v19p04.pdf)

# eDAIRY design
## eDAIRY class model
The eDAIRY class model is developed using Enterprise Architect as a modelling and publishing tool. The Enterprise Architect source file is to be downloaded as an EA-file. The definitions of the classes and of all data elements are published in a pdf-report as well (the ‘eDAIRY Class Model’ report is an export from the EA-source file). 
The class diagrams of the three main messages (Delivery , Quality and Invoice) are published as separate diagrams.
Occasionally a data element definition refers to a specific code list (enumeration) that is to be used. The eDAIRY code lists are published in a separate zip-file.

Documentation:

* [Enterprise Architect source file eDAIRY class model](https://github.com/AgroConnect-Dairy/Home/blob/main/enterprise%20architect/20210627.Class%20Model%20eDAIRY_v2021p01.eap)
> * [Class diagram eDAIRY Delivery message](https://github.com/AgroConnect-Dairy/Home/blob/main/enterprise%20architect/class%20diagrams/210104.Class%20Model%20eDAIRY%20Delivery.png)
> * [Class diagram eDAIRY Quality message](https://github.com/AgroConnect-Dairy/Home/blob/main/enterprise%20architect/class%20diagrams/210104.Class%20Model%20eDAIRY%20Quality.png)
> * [Class diagram eDAIRY Invoice message](https://github.com/AgroConnect-Dairy/Home/blob/main/enterprise%20architect/class%20diagrams/200504.Class%20Model%20eDAIRY%20Payment.png)
* [eDAIRY Class Model, pdf-report](https://github.com/AgroConnect-Dairy/Home/blob/main/enterprise%20architect/pdf%20reports/210104.ClassDiagram%20eDAIRY%2C%20v2021p01.pdf)
* [eDAIRY Class Model, htm-version](https://github.com/AgroConnect-Dairy/Home/blob/main/enterprise%20architect/htm%20versions/20210104%2CeDAIRY%20Class%20Model%20html.zip). After downloading and un-packing the zip-file, use Internet Explorer to open the htm-version (allow blocked content) and to browse through the content. Start with EARoot → EA1.htm.
* [eDAIRY code lists](https://github.com/AgroConnect-Dairy/Home/tree/main/enums)

## eDAIRY architecture
It is agreed is that different dairy companies support exactly the same REST Json calls to publish and gather their data, but they are free in how their web-services should be approached; via an intermediate platform or peer-to-peer. For the Dutch situation several dairy companies use the cloud routing service JoinData to allow third party applications to retrieve data, other dairy companies might allow a direct connection to their web services.

The messages need to be pulled by the data consumer from the data sources, in this case from the REST Json services of the dairy company.

# Standard messages
## Json standard messages
Based on the class model, three standard Json messages are implemented. See the [examples of the Json standard messages](https://github.com/AgroConnect-Dairy/Home/tree/main/examples): 

* Json example eDAIRY Delivery
* Json example eDAIRY Quality
* Json example eDAIRY Invoice

These Json examples are based on the following [Json schema’s](https://github.com/AgroConnect-Dairy/Home/tree/main/resources):

* Json schema eDAIRY Delivery
* Json schema eDAIRY Quality
* Json schema eDAIRY Invoice

In case of using JoinData as a data-hub to exchange dairy-data, relevant links are:

* [Developer Center JoinData](https://www.join-data.nl/developers): provides a full instruction of how to implement the JoinData REST Json API’s.
* [Available JoinData API's for Dairy](https://integration.join-data.net/api/docs#datahub-api): provides an overview of the available JoinData API-calls that are relevant for dairy production, including the specifications of the REST Json calls.
* [GitHub Specifications ICAR standards](https://github.com/adewg/ICAR/wiki).

For error messaging and other types of responses to requests, the global standard response to a REST call is leading:
Each call results in either:

* a response with the requested payload (a body with content);
* a standard status message, indicating the status of the processing of the request (successful of not successful).

For the specifications of the standards REST status codes see: https://restfulapi.net/http-status-codes/ .

## UBL standard invoice
The digital self billing invoice from the dairy company to the farmer or to his accountant, can be retrieved in two different syntaxes:

* as the Json eDAIRY Invoice
* as a UBL-xml eDAIRY Invoice

UBL stands for Universal Business Language (an OASIS standard message). The UBL standard messages (Order, DespatchAdvice, Invoice) are globally used at a large scale for digital data exchange in supply chains.

Documentation UBL-xml eDAIRY Invoice:

* [Mapping keuzes Zuivel-factuur naar UBL v2.1 (pdf format)](https://github.com/AgroConnect-Dairy/Home/blob/main/ubl-invoice/design%20principles/200225.Mapping%20keuzes%20Zuivel-factuur%20naar%20UBL%20v2.1%2C%20v20p01.pdf)
* [Implementation guideline UBL-xml eDAIRY (pdf format)](https://github.com/AgroConnect-Dairy/Home/blob/main/ubl-invoice/implementation%20guideline/201008.UBL-invoice%20v2.1%2C%20implementation%20guideline%20eDAIRY.pdf)
* [Xml schema definitions UBL-xml eDAIRY message (plus example) for the UBL-xml eDAIRY invoice (zip file)](https://github.com/AgroConnect-Dairy/Home/tree/main/ubl-invoice/schema%20definitions%2C%20xsd's)

# Onboarding, step by step
 

## Use case “data consumer solution provider”

As a data consumer, I would like to make use of the new REST Json API to get data about the milk deliveries of my clients and to exchange other type of data with my client’s dairy company.

The dairy data are provided by either:

1. Royal Friesland Campina (RFC)
1. Elda (goat milk)
1. Qlip (Partico members and other dairy companies)

### In case of RFC
RFC makes use of JoinData to exchange data with third parties.

* As a data consumer solution provider, make sure you are connected to JoinData. If not so, contact JoinData to get connected.
* As a data consumer solution provider, make sure that your clients are connected to JoinData. If they are not, inform them to contact JoinData to get connected.
* As a data consumer solution provider, use JoinData to get the clients permissions to exchange the clients data between the application of the solution provider and the dairy company.
* If there are existing EDI-Zuivel permissions that need to be transferred to JoinData eDAIRY permissions, then there is the option to import the existing permissions batch-wise into the JoinData register. Please contact JoinData about the exact procedure to do so.
* Be aware of the fact that the eDAIRY web-services provide a set separate API’s to GET or POST data (Delivery, Quality, Invoice, FocusPlanet, etc.). The client needs to give the data consumer solution provider separate permissions for each of these API’s.
* As a data consumer solution provider, implement the standard eDAIRY REST Json interface:
* Study the documentation and specifications as mentioned on this web-page. If there are any questions, contact the AgroConnect-support service.
* As a solution provider, develop the API connection.
* As a solution provider contact JoinData to get instructions about the Development, Testing, Acceptance and Production (DTAP) process; schedule these phases.

### In case of Qlip

…..

### In case of Elda

…..

The table below shows the persons involved in developing and maintaining the standards and in supporting the implementation.

* Royal FrieslandCampina, Gerrit Smeenk: As chairman of the eDAIRY-working group and maintenance committee. gerrit.smeenk@frieslandcampina.com
* Royal FrieslandCampina, Jan Hoogenberg: For support in connection to the RFC eDAIRY data service. jan.hoogenberg@frieslandcampina.com
* Qlip, Wim Kwakman: For support in connection to Qlip’s eDAIRY data service. Qlip provides the data for the Partico dairy companies.
kwakman@qlip.nl
* CRV, Erwin Speybroeck: As REST Json expert in data exchange with breedingorganization CRV and for implementing the ICAR standard. erwin.speybroeck@crv4all.com
* Elda, VSM, Johan Vloet: For support in connecting to the Elda data services for goat dairy data. johan@ruma-vsm.nl
* JoinData, Arjan Lamers: For explaining how to implement JoinData for managing permissions and getting access to the web services of the data providers. 
arjan@join-data.nl
* AgroConnect, Conny Graumans: For explaining the eDAIRY class model, and the Json standard eDAIRY messages. info@agroconnect.nl 


## Issue and change management
Change requests regarding the content of the standard messages can be addressed to the secretary of the AgroConnect work group Dairy at info@agroconnect.nl.

Issues regarding connecting to the application / platform that provides the dairy data should be addressed to respectively JoinData, Qlip, Elda. 
JoinData, for instance, uses a special issue ticketing system to keep track of all the pending issues.

 
