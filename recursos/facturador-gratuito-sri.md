# Cómo usar el Facturador del SRI: guía paso a paso (2026)

> Aprende a usar el Facturador gratuito del SRI: requisitos, cómo emitir tu primera factura con capturas reales y qué hacer cuando ya no te alcanza.

Fuente: https://uvacloud.com/recursos/facturador-gratuito-sri/ (Uva, 2026-09-14)

Si acabas de sacar el RUC y buscas “facturador SRI”, lo primero que debes saber es que **sí
existe una herramienta gratuita del SRI para emitir facturas electrónicas**, que funciona desde el
navegador y que no tiene límite de comprobantes. Lo segundo es que tiene un alcance muy concreto:
emite y guarda comprobantes, y nada más. Esta guía te cuenta las dos cosas sin letra chica, para
que decidas con calma si te alcanza o no.

## Qué es el Facturador SRI

Es la aplicación web del Servicio de Rentas Internas para **emitir, firmar y enviar comprobantes
electrónicos**. No se instala: entras en
[facturadorsri.sri.gob.ec](https://facturadorsri.sri.gob.ec/portal-facturadorsri-internet/) con tu
RUC y tu clave de SRI en Línea, configuras tu firma y tus productos, y facturas.

Según la [página oficial del facturador](https://www.sri.gob.ec/facturador-sri):

- Es **gratis** y el soporte del SRI también.

- **No tiene límite** en la cantidad de comprobantes.

- Pueden usarlo todas las personas naturales y sociedades, **excepto los grandes contribuyentes**.

- Notifica por correo al comprador, y permite consultar, descargar, **anular y reenviar** lo emitido.

## Qué comprobantes puedes emitir

Los seis documentos electrónicos que existen en Ecuador:



|
 Comprobante |
 Para qué sirve |

|
 **Factura** |
 Vender bienes o servicios |

|
 **Nota de crédito** |
 Anular o descontar una factura ya emitida (devoluciones, errores) |

|
 **Nota de débito** |
 Cobrar intereses o recuperar costos sobre una factura |

|
 **Comprobante de retención** |
 Las retenciones que tú haces a tus proveedores |

|
 **Guía de remisión** |
 Trasladar mercadería |

|
 **Liquidación de compra** |
 Comprar a quien no puede emitir factura |

## Lo único que sí cuesta: la firma electrónica

El facturador es gratis, pero **no funciona sin un certificado de firma electrónica**, y ese
certificado lo compras a una entidad certificadora acreditada (el Banco Central, el Registro Civil,
el Consejo de la Judicatura y varias empresas privadas). Se paga por vigencia, cuesta decenas de
dólares según la entidad y los años, y el facturador exige el formato **archivo** (el .p12 que
guardas en tu computador), no el token USB. Cómo sacarla, cuánto cuesta y qué poner en la
solicitud está en [firma electrónica en Ecuador](https://uvacloud.com/recursos/firma-electronica-ecuador/).

Cada comprobante que emites se firma con ese archivo antes de irse al SRI. Si el certificado vence,
el facturador deja de emitir hasta que lo renueves, así que anota la fecha.

## Requisitos antes de la primera factura

El SRI lo resume en tres cosas: computador, internet y firma electrónica vigente. En la práctica
hay un cuarto paso que frena a casi todo el mundo:

- **Autorización de emisión en ambiente de producción.** Se solicita en SRI en Línea, no en el
facturador. Sin ella, el facturador no te deja emitir nada real.

- **Perfil y firma.** En Configuración subes el logo (opcional) y registras el archivo de la firma.

- **Mis productos y servicios.** Cargas lo que vendes, con código, nombre, precio y tarifa de IVA,
según la actividad registrada en tu RUC. Es tu catálogo; luego lo buscas al facturar.

## Cómo se emite una factura

Una vez configurado, la factura tiene cuatro bloques:

- **Cabecera**: establecimiento y punto de emisión (los de tu RUC), fecha, y si aplica, el número
de guía de remisión.

- **Adquirente**: cédula, RUC o pasaporte del cliente, razón social, dirección, teléfono y correo.
El correo es obligatorio porque ahí llega el comprobante. Para ventas pequeñas está la opción
*Consumidor final*.

- **Detalle**: buscas el producto en tu catálogo, pones cantidad, precio y descuento. El
facturador calcula solo los subtotales por tarifa (IVA 15 %, 5 %, tarifa especial, 0 %, no
objeto y exento), el ICE y la propina del 10 % si la marcas.

- **Formas de pago y campos adicionales**: efectivo, tarjeta de débito, de crédito u otras; y los
campos libres de información adicional (una referencia, una orden de compra).

Con *Firmar y enviar* el comprobante se firma con tu certificado y viaja al SRI. *Guardar sin
firmar* lo deja en pendientes para terminarlo después.

Tres tropiezos típicos de la primera vez:

- **“No tiene autorización”**: falta el paso 1 en SRI en Línea, o pediste el ambiente de pruebas en
vez de producción.

- **Clave de la firma incorrecta o certificado vencido**: el archivo .p12 tiene su propia clave,
distinta de la de SRI en Línea.

- **Producto sin tarifa correcta**: si cargaste el producto con IVA 0 % y debía ser 15 %, la
factura sale mal y toca nota de crédito. Revisa el catálogo antes de la primera venta.

## Lo que el facturador no hace

Aquí está la parte que ningún anuncio te cuenta. El Facturador SRI **emite comprobantes**; todo lo
que pasa antes y después de la factura queda fuera:

- **No sabe cuánto te deben.** No lleva cartera de clientes ni cobros: una factura a crédito es
igual a una pagada. El seguimiento lo haces en un cuaderno o en Excel.

- **No lleva inventario.** No descuenta lo vendido ni te avisa cuando algo se acaba.

- **No hace contabilidad.** No genera asientos, ni balances, ni el libro diario que tu contador
necesita. El contador tendrá que re-digitar tus ventas.

- **No prepara tus declaraciones.** Ni el IVA mensual ni el [ATS](https://uvacloud.com/recursos/ats-anexo-transaccional-simplificado/)
salen de ahí; los arma tu contador con tus reportes.

- **No registra tus compras.** Las facturas que te emiten a ti no viven en el facturador, así que
tampoco calcula el crédito tributario ni las retenciones que te hicieron.

- **Es de una sola persona.** No hay usuarios con permisos: quien factura entra con tu clave de SRI
en Línea, la misma con la que se declaran impuestos.

Nada de esto es una falla. El SRI construyó una herramienta para que nadie se quede sin poder
facturar electrónicamente, y en eso cumple.

## Cuándo te queda chico

No es un tema de límite de comprobantes, porque no lo hay. Es un tema de **cuánto trabajo queda
fuera del facturador**. Nuestra referencia, después de ver muchos negocios pasar por esto: a partir
de **50 a 100 facturas al mes** ya conviene un sistema. Con ese volumen aparecen, casi siempre
juntas, estas necesidades:

- Varias facturas a crédito y la pregunta de cada lunes: ¿quién me debe y desde cuándo?

- Stock que se agota sin aviso, o que compras de más porque no sabes qué hay.

- Más de una persona emitiendo, y ninguna debería tener tu clave del SRI.

- Retenciones que te hacen tus clientes y que hay que cruzar contra cada factura.

- Un contador que te pide “el reporte de ventas” y lo único que tienes es la lista del facturador.

El costo real del facturador no es cero: es el tiempo de digitar cada comprobante a mano y de volver
a digitarlo en otro lado para contabilizarlo. Con pocas facturas al mes, ese tiempo no importa. Con
cien, es una parte del sueldo de alguien.

## Novedad de septiembre 2026: el registro de proveedores de facturación

El SRI publicó la resolución **NAC-DGERCGC26-00000027** (Registro Oficial del 28 de julio de 2026),
que regula a las empresas que venden sistemas de facturación electrónica. Tres cosas te afectan
como usuario:

- Todo proveedor de un sistema de facturación debe registrar en su RUC un **establecimiento
exclusivo** para esa actividad.

- Desde **octubre de 2026** el SRI publica en su portal el **listado de proveedores registrados**.
Antes de contratar un sistema, búscalo ahí.

- Desde el **26 de septiembre de 2026**, cada comprobante emitido con un sistema de terceros lleva
en su información adicional el campo **“RUC Proveedor”** con el RUC de la empresa del sistema.
Es automático: el sistema lo pone por ti. Si lo tuyo no lo trae, pregúntale a tu proveedor.

Si facturas con el Facturador SRI, nada de esto te toca: no hay proveedor de por medio. Si usas un
sistema de terceros, es la forma más simple de saber si está en regla. (Uva cumple las tres cosas
desde antes del plazo.)

## En resumen

El Facturador SRI es la mejor forma de empezar a facturar electrónicamente sin gastar más que la
firma: gratis, sin límite, con los seis comprobantes. Úsalo mientras tus facturas se cuentan con
los dedos. Cuando empieces a necesitar saber cuánto te deben, qué tienes en bodega o qué le entregas
al contador, ya no es un problema de facturación sino de sistema, y ahí conviene cambiar antes de
que el desorden cueste más que la herramienta.

Y sea con el facturador o con un sistema, las fechas siguen siendo las mismas: revisa el
[calendario tributario 2026](https://uvacloud.com/recursos/calendario-tributario-ecuador/) y
[cuándo te toca declarar según tu RUC](https://uvacloud.com/recursos/fechas-declaracion-sri-2026-noveno-digito/), porque
emitir bien no sirve de nada si [declaras tarde](https://uvacloud.com/recursos/multas-sri-declaracion-tardia/).

## ¿Tu empresa necesita orden?

En Uva ayudamos a empresas ecuatorianas a sistematizar su operación: inventario, contabilidad, facturación electrónica y procesos — con asesoría continua, no solo un software.

[Conversemos de tu empresa](https://uvacloud.com/demo/) [Solicitar una cuenta](https://app.uvacloud.com/solicitar-cuenta)

[← Volver al blog](https://uvacloud.com/recursos/)
