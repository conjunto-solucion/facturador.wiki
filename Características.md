En esta página se describen qué aspectos tendrá la aplicación y los detalles de cada uno.

### *Componentes globales*
* `<Header />`: muestra el logo, y las opciones para descargar la aplicación móvil, iniciar sesión y crearse una cuenta. Si existe una sesión presente, en su lugar muestra el avatar del usuario, con un menú desplegable con las opciones de: cerrar sesión, configurar la cuenta y crear una cuenta secundaria.
* `<Footer />`: incluye el nombre, licencia y versión (con un enlace al 'changelog') de la aplicación. Contiente enlaces a el repositorio de GitHub, distintas secciones en la página de descripción: términos y condiciones, privacidad y cookies, acerca de.

### *Estilo de la aplicación*
El diseño es minimalista, con mucho espacio vacío y colores planos. Prioriza el rendimiento en dispositivos móviles sobre los efectos y animaciones. Los colores principales son el blanco y distintos tonos de azul.

### *Página principal* / `<Home />`
* Es una sección sólo accesible sin haber iniciado sesión. Muestra un título y subtítulo, una forma rápida de iniciar sesión, y secciones que presentan características de la página web y la aplicación móvil para captar la atención. 

### *Crear una cuenta* /signup `<SignUp />`
* Es un formulario que pide ingresar datos de una cuenta principal y el comercio. Los datos como máximo son:
