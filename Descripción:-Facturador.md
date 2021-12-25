Programa y sitio web para crear y administrar documentos comerciales y asientos contables.

## Idea:
Es difícil crear y administrar documentos comerciales y asientos contables. Requiere de muchos papeles y realizar cálculos a mano. La mayoría de software contables no están orientados a estudiantes y no tienen un generador de asientos contables.
Como solución, se creará un sitio web y una aplicación Android/iOS donde se podrán generar documentos comerciales y mantener un libro diario que se actualiza automáticamente, guardándose todo en una cuenta de usuario.

## Requisitos:
* Permite crear una cuenta de usuario con un número de CUIT, asociarlo a puntos de venta y personalizar nombres, contactos, fotos y preferencias de generación de documentos.
* Permite crear documentos comerciales (órden de compra, remito, factura, cheque, recibo, pagaré, nota de débito, nota de crédito), permitiendo elegir todas las especificaciones a la hora de generarlo.
* Permite registrar una transacción sin documento de respaldo.
* Los datos de los documentos se autocompletan en base a los datos y preferencias de la cuenta, incuyendo los colores y el logo.
* Los documentos generan automáticamente asientos en un libro diario y un libro mayor.
* Genera estadísticas en base a los datos guardados.
* Permite exportar los documentos y las estadísticas como PDF, descargarlos o enviar por correo electrónico.
* Permite guardar los datos ingresados en documentos para posteriormente autocompletar los campos.

## Roles:
* Juan Dos Santos:  Front-end (lógica y estructura), coordinación. Usando JSX, React, Ionic.
* Luis Giménez: Front-end (estilo y refinamiento). Usando SCSS, JavaScript.
* Marcos López: Back-end usando Java, Spring, MySQL.