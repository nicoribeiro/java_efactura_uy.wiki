# Certificate instalation

1. Once the PKCS12 is obtained, it must be exported to a PEM file.
2. The public and private key should be extracted.

3. HTTP PUT {{url}}/api/v1/empresa/{RUC} with following body

``
{
    "codigoSucursal":2,
    "departamento":"Montevideo",
    "direccion":"Somewhere 1234",
    "nombreComercial":"Company",
    "razon":"COMPANY S.A.",
    "localidad":"Montevideo",
    "telefono":"+598 1234 5678",
    "codigoPostal":"11100",
    "paginaWeb":"www.lerandgroup.com.uy",
    "logoPath":"resources/images/logo.jpg",
    "mailNotificaciones":"administration@company.com",
    "hostRecepcion":"host.company.com",
    "passRecepcion":".........",
    "puertoRecepcion":993,
    "userRecepcion":"efactura-external@company.com",
    "fromEnvio":"Company<efactura-external@company.com>",
    "certificado":"-----BEGIN CERTIFICATE-----\nMIIGdzC...ieHnKYc\n-----END CERTIFICATE-----",
    "privateKey":"-----BEGIN PRIVATE KEY-----\nMIIEvgI...FZVaMODww\n-----END PRIVATE KEY-----"
}
``