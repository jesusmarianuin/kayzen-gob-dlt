# Los OID (object identifier, identificador de objeto): el sistema de identificadores que sostiene la firma electrónica, con ejemplos españoles

Post: <https://inza.blog/2026/12/24/los-oid-object-identifier-identificador-de-objeto-el-sistema-de-identificadores-que-sostiene-la-firma-electronica-con-ejemplos-espanoles/>

Fecha: 2026-12-24

Un [OID](https://inza.blog/2025/02/08/que-son-los-oid-y-que-papel-juegan-en-ellos-los-pen-private-enterprise-numbers/) es una secuencia de números que identifica un objeto de forma única: un algoritmo, un atributo, una extensión o una política de certificación. Se organizan en árbol, y quien recibe un nodo gestiona lo que cuelga de él.

En España se obtienen sobre todo por dos vías: el [registro de empresas de IANA](https://www.iana.org/assignments/enterprise-numbers.txt) y el [arco nacional 2.16.724](https://oid-base.com/get/2.16.724), que usan la Administración, la Policía, la Justicia y la sanidad.

- Un certificado suele declarar varias políticas: la del prestador, la de la Administración y la europea.
- Los OID de ETSI, bajo 0.4.0, indican si un certificado es cualificado, de qué tipo y si su clave está en un dispositivo cualificado. El Reglamento de Ejecución (UE) 2025/1943 aplica las normas que los definen.
- El DNIe y Cl@ve estrenan OID en 2026 ([DPC del DNIe v4.0](http://pki.policia.es/dnie/ecc/publicaciones/dpc/Politicas_de_Certificacion_v4.0.pdf)).
- Los algoritmos poscuánticos, como ML-DSA y ML-KEM, tienen OID propios asignados por el NIST.

Entre las buenas prácticas, el autor cita mantener un registro único y público, no reutilizar nunca un OID y prever la migración de algoritmos.

En una frase: los OID son los identificadores que permiten saber qué algoritmo, política y garantías tiene un certificado o una firma.

---
