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
    1. Go to the URL https://www.efactura.dgi.gub.uy/Certificacion/CertificacionCertificacion?es an upload one by one all the XML envelopes (files named "sobreDgi_XXXXXXXX.xml").
    1. Use the endpoint GET {{url}}/api/v1/empresa/{{RUT}}/resultados/{{date}} to fetch all the CFE results.
    1. Generate the daily report using endpoint POST {{url}}/api/v1/empresa/{{RUT}}/reporteDiario/{{date}} folder to save the file is passed using "Output" at the body of the call.
    1. Upload daily report to DGI. 

1. Simulation tests
    1. Preparation for test: truncate the "CFE", "sobre_emitido" and "reporte_diario" tables at the database.
    1. Use the endpoint {{url}}/api/v1/test/testing to generate 5 documents of each type (use only non contingency types).
The endpoint generates all the envelopes and save the files at the "Output" folder passed at the body of the call.
    1. Go to the URL https://www.efactura.dgi.gub.uy/Certificacion/CertificacionCertificacion?es an upload one by one all the XML envelopes (files named "sobreDgi_XXXXXXXX.xml").
    1. Use the endpoint GET {{url}}/api/v1/empresa/{{RUT}}/resultados/{{date}} to fetch all the CFE results.
    1. Generate the daily report using endpoint POST {{url}}/api/v1/empresa/{{RUT}}/reporteDiario/{{date}} folder to save the file is passed using "Output" at the body of the call.
    1. Upload daily report to DGI. 

1. Addendum tests
    1. Check in the company table that the DGI is (RUT: 214844360018) and that the _emisor_electronico_ field is true.
    1. Use the endpoint {{url}}/api/v1/pruebas/intercambio to generate both envelopes.
The endpoint generates all the envelopes and save the files at the "Output" folder passed at the body of the call.
    1. Upload both "sobreDgi_XXXXXXXX.xml" and "Sob_{{RUT}}_{{date}}_{{id}}.xml" to DGI

1. Information exchange tests

    1. Preparation for test: For this stage you must have a mailbox where you can receive/send emails.
The email connection data must be configured for the company, using IMAP protocol. If you haven't set the mailbox use the enspoint PUT {{url}}/api/v1/empresa/{{RUT}} to set "mailRecepcion", userRecepcion, "hostRecepcion", "passRecepcion" and "puertoRecepcion".
Configure DGI email address (search in the company table by DGI 219999830019) to an address of your control, later you will receive files that must be uploaded to DGI. Check that mail.log=false and responderAutomaticamenteCFE=true at application.conf
    1. Download from DGI 2 envelopes, one with valid format and another with invalid format.
    1. Send 2 emails (from any email you have) to "mailRecepcion", one with the valid format, the other one with the invalid format.
    1. Process Incoming Emails using endpoint POST {{url}}/api/v1/empresa/{{RUT}}/emailEntrantes?accion=POLL
    1. Check the mailbox configured for CFE reception, 3 files should be received:
    * Response message to the envelope with valid format
    * Result of processing the CFE inside the envelope
    * Response message to the envelope with invalid format
    1. Upload the files to DGI to pass the test.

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