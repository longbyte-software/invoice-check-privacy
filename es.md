# PageSafe PDF - Política de privacidad

PageSafe PDF («PageSafe» dentro de la aplicación) se llamaba Invoice Check hasta la versión 1.0.1. Es la misma aplicación.

[English](README.md) · [Deutsch](de.md) · **Español** · [Français](fr.md) · [Italiano](it.md) · [Nederlands](nl.md) · [Polski](pl.md) · [Português](pt.md) · [Tiếng Việt](vi.md) · [日本語](ja.md)

**Editor:** LongByte Software
**Última actualización:** 25 de diciembre de 2026
**Contacto:** longle.152.work@gmail.com

## Sus archivos

PageSafe abre y modifica sus PDF, imágenes y facturas en su ordenador. Los archivos, el texto de las páginas, las contraseñas, los nombres de archivo, los nombres de carpeta, los nombres de proveedores, los importes, los datos bancarios y los números de IVA nunca se envían a ningún sitio.

Algunos datos se guardan en su ordenador, en la carpeta propia de la aplicación (`%APPDATA%\com.invoicecheck.app`):

- los datos bancarios que usted decidió marcar como de confianza, por proveedor;
- los números e importes totales de las facturas que comprobó, para detectar duplicados;
- cuántos archivos ha comprobado este mes (plan Gratuito);
- su configuración;
- las rutas de los últimos archivos que abrió (se muestran como archivos recientes; puede borrar la lista);
- las firmas que creó (como imágenes, para poder volver a usarlas; puede eliminar cada una en la aplicación);
- las páginas que escaneó y aún no guardó como PDF, con su orden, giros y recortes, para que un cierre inesperado no las pierda (en la carpeta `scans`). Se eliminan cuando guarda el PDF o elimina el escaneo;
- el último escáner y los ajustes de escaneo que usó, y los escáneres que añadió por dirección;
- copias de los archivos adjuntos de facturas de los correos electrónicos que comprobó, para poder mostrarlos. Se eliminan la próxima vez que se inicie la aplicación.

Al desinstalar la aplicación se elimina esta carpeta.

## Escaneo

El escaneo funciona solo entre su ordenador y su escáner. Mientras la vista de escaneo está abierta, la aplicación pregunta a Windows por los escáneres instalados y pregunta a su red local qué escáneres hay (una consulta mDNS estándar que pueden ver los dispositivos de la misma red). Después se comunica directamente con el escáner que usted elige, para leer lo que puede hacer, iniciar el escaneo y recibir las páginas.

La aplicación se conecta solo a direcciones de su red local. Rechaza las direcciones de internet. Las páginas escaneadas van del escáner a su ordenador y a ningún otro sitio. Antes de que abra la vista de escaneo, la aplicación no busca escáneres.

## Comprobación de IVA en línea (opcional, desactivada por defecto)

Si activa "Comprobar números de IVA de la UE en línea (VIES)" (“Check EU VAT numbers online (VIES)”) en Configuración, la aplicación envía los números de IVA que encuentra en una factura al servicio VIES de la Comisión Europea para comprobar si están registrados. No se envía nada más: ningún archivo, ningún importe, ningún dato bancario. Consulte la [declaración de privacidad de VIES](https://ec.europa.eu/taxation_customs/vies/).

## Comprobación de ABN en línea (opcional, desactivada por defecto)

Si activa "Comprobar ABN australianos en línea (ABN Lookup)" (“Check Australian ABNs online (ABN Lookup)”) en Configuración, la aplicación envía los números de empresa australianos (ABN) que encuentra en una factura al servicio ABN Lookup del Registro de Empresas de Australia, para comprobar si están activos y a quién pertenecen. No se envía nada más. Consulte la [información de privacidad de ABN Lookup](https://abr.business.gov.au/).

## Aspecto de las facturas

Para avisar cuando una factura tiene un aspecto distinto al de las anteriores de un proveedor, la aplicación guarda, por proveedor, el nombre del programa que generó cada factura, los nombres de las fuentes y el tamaño del papel. Estos datos permanecen en la carpeta de la aplicación (o en su carpeta compartida), igual que el resto de los datos del proveedor.

## Línea de comandos (Pro)

La línea de comandos funciona como la aplicación: lee archivos en su ordenador y muestra o guarda el resultado en su ordenador. No envía nada.

## Carpeta compartida (opcional)

Si elige una carpeta compartida en Configuración, los datos bancarios de confianza, el historial de facturas y las notas de devolución de llamada se almacenan en esa carpeta, en lugar de solo en este ordenador. Quien pueda abrir esa carpeta podrá leerlos. La aplicación no sube la carpeta a ningún sitio; lo hace su servicio de sincronización (por ejemplo, OneDrive), conforme a sus propias condiciones.

## Datos de uso anónimos (opcional, desactivado por defecto)

La aplicación le pregunta antes de enviar nada. Si usted está de acuerdo, envía eventos anónimos como "una comprobación ha finalizado", "una comprobación ha fallado", "no se pudo abrir la vista previa", "se abrió un PDF" (con el número de páginas), "se usó una herramienta" (con el nombre de la herramienta) o "la aplicación se cerró inesperadamente en el archivo X, línea Y". Nos ayudan a encontrar y corregir problemas.

Cada evento puede incluir: el nombre del evento, la versión de la aplicación, el idioma configurado en Windows, un número de sesión aleatorio que cambia cada vez que se inicia la aplicación, y códigos breves como el color del resultado, el tipo de archivo (por ejemplo, `pdf`) o un código de error.

Los eventos nunca incluyen contenido de archivos, nombres de archivo, rutas, nombres, importes, ni números bancarios o fiscales. La aplicación elimina cualquier valor que no parezca un código breve antes de enviarlo.

Los eventos se envían a Aptabase ([aptabase.com](https://aptabase.com)), alojado en la UE o en EE. UU. Aptabase no utiliza cookies ni identificadores de dispositivo.

Puede desactivar esta opción en cualquier momento con el interruptor "Enviar datos de uso anónimos" (“Send anonymous usage data”) situado en la parte inferior izquierda de la aplicación.

## Actualizaciones

Las actualizaciones proceden de Microsoft Store. La aplicación puede preguntar a la Store si hay una actualización disponible. La declaración de privacidad de Microsoft cubre este aspecto.

## Compras

Las compras se realizan a través de Microsoft Store. No vemos sus datos de pago.

## Comentarios

El botón "Comentarios" (“Feedback”) abre su propia aplicación de correo electrónico con su mensaje, su puntuación en estrellas, la versión de la aplicación y el idioma de la aplicación ya rellenados. No se envía nada hasta que usted pulse Enviar en su aplicación de correo. No se adjunta ninguna factura ni archivo. Utilizamos su correo electrónico únicamente para responderle y para mejorar la aplicación.

Si los datos de uso anónimos están activados, la aplicación también registra que se enviaron comentarios, solo con la puntuación en estrellas y el tema (por ejemplo, "idea"), nunca su mensaje.

Las valoraciones y reseñas se realizan a través de Microsoft Store, conforme a las condiciones de Microsoft.

## Menores

PageSafe no está pensado para menores. No recopilamos conscientemente datos de menores.

## Cambios

Si esta política cambia, la nueva versión se publicará en esta misma dirección con una nueva fecha.

## Contacto

¿Preguntas? Escriba a longle.152.work@gmail.com.
