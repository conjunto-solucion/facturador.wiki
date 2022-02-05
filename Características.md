En esta página se describen qué aspectos tendrá la aplicación y los detalles de cada uno de ellos.

### *Componentes globales*
* `<Header />`: muestra el logo, y las opciones para descargar la aplicación móvil, iniciar sesión y crearse una cuenta. Si existe una sesión presente, en su lugar muestra el avatar del usuario, con un menú desplegable con las opciones de: cerrar sesión y configurar la cuenta.
* `<Footer />`: incluye el nombre, licencia y versión (con un enlace al 'changelog') de la aplicación. Contiente enlaces a el repositorio de GitHub, distintas secciones en la página de descripción: 'términos y condiciones', 'privacidad y cookies', 'acerca de'.

### *Estilo de la aplicación*
El diseño es minimalista, con mucho espacio vacío y colores planos. Prioriza el rendimiento en dispositivos móviles sobre los efectos y animaciones. Los colores principales son el blanco y distintos tonos de azul.

# **Componentes**

## *Página principal* / `<Home />`
* Es una sección sólo accesible sin haber iniciado sesión. Muestra un título y subtítulo, una forma rápida de iniciar sesión, y secciones que presentan características de la página web y la aplicación móvil para captar la atención. 

## *Crear una cuenta* /signup `<SignUp />`
* Es un formulario que pide ingresar datos de una cuenta principal y el comercio. Los datos, como máximo, son:
```
account {
  user: {
    username: string;
    email: string;
    password: string;
    avatar: File;
  };
  trader: {
    businessName: string;
    vatCategory: string;
    code: string;
    grossIncome: string;
  };
}
```
El formulario tiene dos partes, para cada objeto hijo de `account`. El atributo `code` representa un CUIL o una CUIT, y tal como el número de ingresos brutos, se podrá optar por elegir uno, o permitir a la aplicación generar uno falso, el cual será inválido en cuanto respecta al formato real de estos. Los datos del *POST request* para el formulario, así como en el resto de la aplicación, se realiza a través de strings JSON, incluyendo las imágenes, en formato `USVString`. El formulario, como todas las páginas capaces de realizar requests, debe encargarse de procesar la respuesta, mediante una función callback pasada como parámetro a la función del request. La sesión será iniciada automáticamente luego de haber recibido el string JWT.

## *Iniciar sesión* /login `<Login />`
Un formulario de autenticación para solicitar un token de acceso, proporcionando un nombre de usuario, o alternativamente una dirección de email, además de la contraseña. El token devuelto por el servidor es un string encriptado con el formato estándar JWT, usando `HS256` (base 64) como algoritmo. El payload contiene la fecha de expiración, el id de la cuenta principal y el id de la cuenta secundaria (0 si es ninguna).

## *Inicio* / `<Start />`
Contiene dos componentes: un `<SubHeader />`, que muestra información del patrimonio del comercio: activos, pasivos y el patrimonio neto. Las cifras están pesos argentinos, pero es posible mostrarlos en dólares o reales. Este componente es **sólo accesible por la cuenta principal**.
El otro componente es `<Main />`, que contiene 4 secciones y representa la interfaz principal de la aplicación. Se discutiran estas secciones por separado a continuación.

### *Operación* /operacion `<Operation />`
Ofrece 4 opciones relacionadas con las operaciones. Entiéndase operación como aquella en la que varía el patrimonio, o se relaciona con lo que podría llevar a una variación patrimonial. Las opciones son:
* Enviar: una pantalla para seleccionar documentos comerciales que emitiremos a nombre de uno de los puntos de venta a los cuales la cuenta actual tiene acceso, dirigido a un tercero. Dicho tercero puede referirse a un punto de venta específico registrado en la aplicación, que no forme parte del comercio asociado a la cuenta que realiza la operación, en tal caso, el documento llegará a la bandeja de entrada de notificaciones (refiérase a 'Recibir') del usuario raíz que esté a cargo de esa cuenta, y todos los usuarios secundarios a los cuales se les dió permiso de acceso al punto de venta. El documento comercial podrá entonces ser rechazado o aceptado por el recipiente. Los documentos comerciales son: 'factura, nota de crédito, nota de débito, orden de compra, remito, recibo, recibo X, cheque y pagaré'. La otra posibilidad en cuanto a la naturaleza de los terceros, es un punto de venta no registrado en la aplicación, y por tanto cuyos datos deben ser proporcionados. Todos los terceros de ambos tipos serán guardados como 'socios', y sus datos son parte obligatoria de cualquier operación comercial.

De manera similar al almacenamiento de socios, es posible crear grupos de terceros, que podrán ser elegidos de la base de datos de puntos de venta o de puntos de venta creados por el emisor. Al realizar una operación es posible orientarla a un punto de venta específico o a un grupo predefinido, mas no a ambos. Como se puede imaginar, las operaciones hacia grupos serán hechas llegar en un sólo movimiento a todos los puntos de venta integrantes.

Nótese que en el caso de seleccionar un cheque o pagaré como forma de pago en un documento, no se generará automáticamente este documento, sino que será necesario separadamente emitir lo que corresponda.

* Recibir: presenta dos funcionalidades. Primeramente una pantalla para visualizar las operaciones que vienen dirigidas desde otros puntos de venta registrados hacia alguno de los puntos a los cuales podemos acceder en nuestra cuenta. Desde aquí podremos decidir si aceptarlos o rechazarlos. Adicionalmente, es posible emitir documentos comerciales a nombre de uno de nuestros socios *no registrados*, es decir, creados por la cuenta raíz del receptor. Esto existe para posibilitar recibir documentos de aquellos comercios que no empleen la aplicación.
* Registrar una variación: permite elegir entre distintas opciones que producen una variación en nuestro patrimonio, sin involucrar la emisión ni la recepción de un documento comercial. Se podrá rellenar un formulario, expresando el motivo de la variación y la cantidad. Existen justificaciones predefinidas, por ejemplo, accidentes, robos, inversión de capital, pero también es posible expresar un motivo personalizado.

* Historial de operaciones: esta vista posee un cabezal de filtros y una lista de coincidencias, en lo que respecta a todos los documentos comerciales y registros de variaciones clasificados como operaciones. El cabezal de filtros contiene las siguientes opciones: año, mes, día, punto de venta (sólo en la cuenta raíz) y tipo de operación. En este último, las operaciones no correspondientes a documentos aparecerán como "otros".

Tal como después de generar un documento, para las operaciones correspondientes a documentos comerciales, es posible descargar la versión PDF de cada una de las operaciones.

### *Libros* /libro `<Book />`
Es una sección que de manera similar a lo mencionado antes, posee un cabezal de filtro, y debajo una interfaz tabular con los campos correspondientes a un libro diario. Las operaciones que produjeron directamente una variación de patrimonio son ordenadas por fecha, sin distinción de cuenta. En el cabezal existe un filtro de punto de venta (sólo en la cuenta `raíz`), un filtro de mes, un filtro de tipo, y un filtro de cuenta, que sólo aparece cuando la opción de "tipo" seleccionada es `mayor`. Cuando esta última opción está activa, el ordenamiento empezará a distinguir entre las distintas cuentas, y será posible, mediante el cuarto filtro, cambiar la cuenta a visualizar (no confundir "cuenta", siendo `equityAccount` en el código fuente, con el objeto `account` o el usuario).

### *Estadísticas* /estadisticas `<Stats />`
Es un componente capaz de recolectar datos sobre las operaciones y generar un reporte, siendo posible también aplicar filtros de tiempo y descargar como PDF el documento con al menos 3 tipos de gráficos. Los detalles precisos acerca de estas estadísticas aún deben decidirse, ya que dependen severamente de las limitaciones ofrecidas por la API a utilizar, `Kendo React`.

### *Puntos de venta* /punto-de-venta `<Point />`
Este componente cuenta con dos menús, y difiere en gran medida dependiendo de si se trata de una cuenta secundaria o la cuenta raíz. Para la cuenta raíz, permite ver una lista de puntos de venta, cada uno despliega una interfaz para modificar datos, eliminar el punto de venta, o asignar un administrador. Al hacer click en esta última opción, será redirigido a un formulario para crear una nueva cuenta, con la diferencia de que esta será registrada como 'hija' de la cuenta raíz, y podrá acceder en toda la aplicación sólo a los datos relacionados con el punto de venta correspondiente. Si uno de estos usuarios hijos ingresan a esta interfaz, verán en su lugar un resumen de las características de su punto de venta asignado, pero sin poder realizar modificaciones.

## *Administrar la cuenta* /administrar `<Manage />`
En este componente se permiten realizar algunas modificaciones a la cuenta (para todas las cuentas), y al comercio (para la cuenta raíz).