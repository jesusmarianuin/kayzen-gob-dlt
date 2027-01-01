# El reto de gestionar dos apellidos compuestos en los sistemas de gestión de identidad: MRZ, certificados cualificados y PID

Post: <https://inza.blog/2026/12/02/el-reto-de-gestionar-dos-apellidos-compuestos-en-los-sistemas-de-gestion-de-identidad-mrz-certificados-cualificados-y-pid/>

Fecha: 2026-12-02

Ni la zona de lectura mecánica (MRZ) del DNI, ni el campo `surname` de los certificados cualificados, ni el PID de la Cartera de Identidad Digital Europea tienen un campo propio para el segundo apellido. Con apellidos compuestos no se sabe dónde acaba el primero.

Cómo lo trata cada sistema:

- MRZ: usa `<` tanto entre apellidos como dentro de ellos, y pierde tildes y eñes.
- DNIe: el segundo apellido se deduce restando `sn` del `CN`.
- FNMT, otros prestadores y [perfil 2.0 de las Administraciones Públicas](https://administracionelectronica.gob.es/ctt/resources/Soluciones/239/Descargas/Perfiles-de-certificados-electronicos-2-0.pdf): atributos con OID propios en `subjectAltName`, sin ambigüedad pero de alcance nacional.
- PID: `family_name` es texto libre, según el Reglamento de Ejecución (UE) 2024/2977.

El autor recuerda su [propuesta en dos fases](../09/17-como-incluir-nombres-y-dos-apellidos-espanoles-compuestos-en-el-pid-dip-de-la-cartera-idue-eudi-wallet.md): de forma provisional, usar `/` como separador en un atributo nacional o en `family_name_birth`; de forma definitiva, añadir al ARF y al Reglamento un submapa opcional `family_name_unit`. Lo relaciona con los [números de identidad](../10/24-encoding-citizens-identity-numbers-from-qualified-certificates-to-the-eudi-wallet-pid.md).

En una frase: España ya separa los dos apellidos en varios de sus certificados, y el autor pide llevar esa solución al PID antes de que cada emisor invente la suya.

---
