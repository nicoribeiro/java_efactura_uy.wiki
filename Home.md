# Testing and homologation

## Testing
1. Request testing user
    1. Access to DGI online services
https://servicios.dgi.gub.uy/ServiciosEnLinea/PrincipalServiciosEnLinea
    1. Go to the option "eFactura - Solicitud de Usuario", fill in the data and select the role Testing.
DGI will send the information by email.

1. Start of the testing phase
    1. Go to the URL https://www.efactura.dgi.gub.uy/Testing/inicio-testing?es
    1. To complete this phase, 50 receipts of each type, invoice, eticket, credit and debit note must be sent to DGI.
Once this stage has been completed, the approval user must be managed, similar to step 1, but selecting the Approval role.
    1. Use [Postman](https://www.postman.com/) to invoke the endpoint {{url}}}/api/v1/test/testing that automatically generates the receipts and sends them to DGI.
You can see the documents sent in DGI
https://www.efactura.dgi.gub.uy/Testing/testing-consultas-envios-realizados?es

## Homologation

1. Start of the approval phase
    1. Go to URL https://www.efactura.dgi.gub.uy/Certificacion/inicio-homologacion?es
    1. Use the endpoint {{url}}/api/v1/test/homologacion
The endpoint generates all the receipts to be uploaded to DGI, the receipts generated must be uploaded one by one.
Go to the URL https://www.efactura.dgi.gub.uy/Certificacion/CertificacionCertificacion?es to load them.
    1. The report must be generated and sent to be uploaded as well.
Use the endpoint {{url}}/api/v1/empresa/<rut_number>/reporteDiario/<yyyymmdd>?cantReportes=1 to generate the report. 

1. Start simulation tests
The documents (CFE) must be deleted from the database and the CAE must be loaded.
Use the endpoint {{url}}/api/v1/test/testing that generates 30 documents to be loaded in the DGI site.
The report must also be generated and uploaded to DGI.

1. Start test addendum
    1. Check in the company table that the DGI is (RUT: 214844360018) and that the _emisor_electronico_ field is true.
    1. Run the exchange endpoint {{url}}/api/v1/pruebas/intercambio.
    1. Wait a few minutes.
    1. Run the endpoint to consult the answers to the DGI.
    1. Go to the database to the table _sobre_emitido_ column _xml_empresa_ copy and paste into a file. Do the same with _xml_dgi_ from the same table.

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