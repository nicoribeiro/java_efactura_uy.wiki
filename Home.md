# Stages of integration to electronic invoicing

## Testing and homologation

### Testing
1. Request testing user
    1. Access to DGI online services
https://servicios.dgi.gub.uy/ServiciosEnLinea/PrincipalServiciosEnLinea
    1. Go to the option "eFactura - Solicitud de Usuario", fill in the data and select the role Testing.
DGI will send the information by email.

1. Start of the testing phase
    1. Go to the URL https://www.efactura.dgi.gub.uy/Testing/inicio-testing?es
    1. To complete this phase, 50 receipts of each type, invoice, eticket, credit and debit note must be sent to DGI.
Once this stage has been completed, the approval user must be managed, similar to step 1, but selecting the Homologation role.
    1. Use a software like [Postman](https://www.postman.com/) to invoke the endpoint POST {{url}}}/api/v1/test/testing that automatically generates the documents (invoices, etc.) and sends them to DGI.
You can see the documents sent in DGI
https://www.efactura.dgi.gub.uy/Testing/testing-consultas-envios-realizados?es
    1. Wait 10 minutes and check for the result of the documents using GET {{url}}/api/v1/empresa/{{RUT}}/resultados/{{date}} 
    1. Generate daily report that informs about the documents issued during the day using POST {{url}}/api/v1/empresa/{{RUT}}/reporteDiario/{{date}} 
    1. Process the Daily report at DGI testing environment, check that result is "procesado", if there's any error result would be "en Gestion".

### Homologation

1. Documents tests
    1. Preparation for test: truncate the "CFE" and "sobre_emitido" tables at the database.
    1. Go to URL https://www.efactura.dgi.gub.uy/Certificacion/inicio-homologacion?es
    1. Use the endpoint POST {{url}}/api/v1/test/homologacion with the documents you selected at DGI page.
The endpoint generates all the envelopes and save the files at the "Output" folder passed at the body of the call.
    1. Go to the URL https://www.efactura.dgi.gub.uy/Certificacion/CertificacionCertificacion?es an upload one by one all the XML envelopes.
    1. Use the endpoint GET {{url}}/api/v1/empresa/{{RUT}}/resultados/{{date}} to fetch all the CFE results.
    1. Generate the daily report using endpoint POST {{url}}/api/v1/empresa/{{RUT}}/reporteDiario/{{date}} folder to save the file is passed using "Output" at the body of the call.
    1. Upload daily report to DGI. 

1. Simulation tests
    1. Preparation for test: truncate the "CFE", "sobre_emitido" and "reporte_diario" tables at the database.
    1. Use the endpoint {{url}}/api/v1/test/testing to generate 5 documents of each type (use only non contingency types).
The endpoint generates all the envelopes and save the files at the "Output" folder passed at the body of the call.
    1. Go to the URL https://www.efactura.dgi.gub.uy/Certificacion/CertificacionCertificacion?es an upload one by one all the XML envelopes.
    1. Use the endpoint GET {{url}}/api/v1/empresa/{{RUT}}/resultados/{{date}} to fetch all the CFE results.
    1. Generate the daily report using endpoint POST {{url}}/api/v1/empresa/{{RUT}}/reporteDiario/{{date}} folder to save the file is passed using "Output" at the body of the call.
    1. Upload daily report to DGI. 

1. Addendum tests
    1. Check in the company table that the DGI is (RUT: 214844360018) and that the _emisor_electronico_ field is true.
    1. Run the exchange endpoint {{url}}/api/v1/pruebas/intercambio.
    1. Wait a few minutes.
    1. Run the endpoint to request the status of the documents sent to DGI. {{url}}/api/v1/empresa/<rut_number>/resultados/<yyyymmdd>
    1. Go to the database to the table _sobre_emitido_ column _xml_empresa_ and copy and paste it into a file. Do the same with _xml_dgi_ from the same table. Those file must be uploaded in the DGI site.

1. Initiation of information exchange tests

    1. For this stage you must have a mailbox where you will receive the electronic documents for the company to be approved.
The email connection data must be configured for the company, using IMAP protocol.
You must also enter the DGI email address (search in the company table by DGI 219999830019) so that it is known, that is, to be able to receive the file that would be sent to DGI.
    1. From DGI you must download 2 envelopes, one with invalid format and another one valid.
These files must be attached (separately) and sent by email to the mailbox configured for reception.
In the mailbox configured for CFE reception, 3 files will be received:
    * Response message to the envelope with valid format
    * Receipt response message
    * Response to Invalid Formatted Envelope
These files must be uploaded to DGI to pass the test.

1. Acceptance of declaration of compliance

In this last step you have to read and accept the declaration. 

Once the homologation stage has been completed, the DGI issues a resolution and notifies the applicant that it authorizes him to operate as an electronic issuer for certified CFE's, and enables him to start generating legally valid CFE's as of the date indicated in the resolution.

In addition, DGI will register the company in the payroll of companies operating in the Electronic Invoicing System.

## Production

On the first day of the month following the issuance of the Resolution the Company will be operating as an Electronic Receiver and will have a maximum of 120 days to become an Electronic Issuer. This period is called the transition period.

### Transition period

During the transition period, the Company can issue invoices with the old (non-electronic) billing system and thus be able to use the existing invoices in its possession.

In case you need new receipts, you will have to request documents in transition that will have as their expiration date the foreseen term to enter as an electronic issuer. These documents are requested with a special type called type H.

At the end of the transition period, the only printed documentation that the Company may request is the CFC or Contingency Tax Receipts.