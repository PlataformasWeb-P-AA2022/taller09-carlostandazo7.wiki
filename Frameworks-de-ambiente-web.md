# Frameworks de ambiente web
Al hablar sobre el desarrollo web, es crucial mencionar los frameworks. Los estándares de las aplicaciones web están aumentando a medida que pasa el tiempo y la complejidad de la tecnología también. Frameworks trae bibliotecas con código pre-escrito y características adicionales, que permiten a los desarrolladores crear aplicaciones web ricas e interactivas.

A continuación hablaremos sobre algunos frameworks de ambiente web, sus ventajas, instalación y documentación:
## Django
Django es un framework de aplicaciones web gratuito y de código abierto escrito en Python.
### Ventajas
* Tiene caracteristicas completas se puede llevar una gran cantidad de herramientas y marcos de uso común como la paginación, la autenticación, la gestión de permisos, y demás, adecuados para el desarrollo rápido de los sitios empresariales.
* Tiene una amplia gama de casos prácticos y documentos en línea perfectos.
* Viene con los componentes de la base de datos ORM, lo que hace que los desarrolladores operen en la base de datos sin aprender el idioma SQL.
### Desventajas
* Para algunos de los módulos funcionales que no se requieren para algunas aplicaciones livianas, también se incluye Django, no es tan ligero para el matraz.
* Se han encapsulado muchas clases y métodos, y se utilizan directamente, pero es más difícil cambiarlo.
* La plantilla de Django implementa el código y el estilo completamente separados, y no permite el código de Python en la plantilla.
### ORM Usado
El ORM de Django es una implementación del concepto de mapeo de objeto relacional, que le permite interactuar con su base de datos, como lo haría con instrucciones SQL. De hecho, el ORM de Django es sólo una forma pitónica de crear SQL para consultar y manipular su base de datos y obtener resultados de una manera pitónica.
### Instalación
Dentro de una máquina virtual que empleamos para mantener cierto orden dentro de nuestro computador procedemos a la instalación del framework de Djang, antes de ellos debemos asegurarnos de tener la versión actualizada de pip, el software que utilizamos para instalar Django.
`pip install django`
### Documentación oficial
Django se usa generalmente para el rápido desarrollo de API y aplicaciones web. Sin embargo, funciona mucho mejor para aplicaciones web con una sólida administración de back-end, y si manejas mucho tráfico en tu sitio o aplicación, Django es la mejor opción.

Django se convierte en una excelente opción para la gestión de inventario, el sistema CRM y los sitios de redes sociales. [SimilarTech](https://www.similartech.com/technologies/django) afirma que 98,402 sitios web están utilizando el framework Django. Estas son algunas de las empresas más populares que usan Django:
* Opera
* Pixaby
* Prezi
* Disqus
* Instagram

## Spring
Es un framework de Modelo-Vista-Controlador para aplicaciones basadas en Java.
### Ventajas
* Buena separación entre componentes de front-end y la lógica de Java.
* Desarrollo orientado a componentes estilo swing.
* Su uso son Java y html simples los conceptos de java se utilizan a gran nivel.
### Desventajas
* Se actualiza muy constantemente y puede ocasionar mucho re trabajo en migración a versiones nuevas.
* Tiene variedad y bastantes componentes, lo que puede provocar un desorden en el código y sus elementos.
* Limitado a paginas simples debido a sus elementos predefinidos.
### ORM usado
En el módulo de acceso a datos, se utilizan frameworks ORM como Hibernate y JPA, se utiliza una versión de JDBC con menos código y más sencillo de utilizar gracias a las helper clases.
### Instalación
Para proceder a instalar el framework de Spring procedemos a ejecutar simples códigos, para ello seguimos los siguientes pasos:
Añadimos el repositorio: `sudo add-apt-repository ppa:webupd8team/java sudo apt update`.

Instalamos OracleJDK 8: `sudo apt install oracle-java8-installer`. 

También sería bueno que instaláramos Maven con este comando: `sudo apt install maven`.
### Documentación oficial
Spring Framework proporciona un modelo integral de programación y configuración para aplicaciones empresariales modernas basadas en Java, en cualquier tipo de plataforma de implementación.

Un elemento clave de Spring es el soporte de infraestructura a nivel de aplicación: Spring se enfoca en la "plomería" de las aplicaciones empresariales para que los equipos puedan enfocarse en la lógica comercial a nivel de aplicación, sin vínculos innecesarios con entornos de implementación específicos.

**Características**

* Tecnologías centrales: inyección de dependencia, eventos, recursos, i18n, validación, enlace de datos, conversión de tipos, SpEL, AOP.
* Pruebas: objetos simulados, marco TestContext, Spring MVC Test, WebTestClient.
* Acceso a datos: transacciones, soporte DAO, JDBC, ORM, Marshalling XML.
* Marcos web Spring MVC y Spring WebFlux.
* Integración: comunicación remota, JMS, JCA, JMX, correo electrónico, tareas, programación, caché.
* Idiomas: Kotlin, Groovy, lenguajes dinámicos.
## Laravel
Es el mejor framework de desarrollo web de PHP que sigue el patrón Modelo-vista-controlador y un marco de fondo completo.
### Ventajas
* Laravel como su marco es que proporciona seguridad de clase alta.
* Comunidad de soporte dedicada y de código abierto.
* Las migraciones permiten a los desarrolladores deshacer fácilmente los cambios realizados en la base de datos.
### Desventajas
* La instalación se hace mediante Composer, no es tan fácil como CodeIgniter.
* Está pensado para las últimas versiones de PHP y solo soporta a partir de PHP 5.4.
* La curva de aprendizaje es más lenta de CodeIgniter.
### ORM usado
Para trabajar con bases de datos en Laravel no necesitamos escribir SQL de forma manual, ni siquiera utilizar el constructor de consultas. Laravel nos permite interactuar con la base de datos a un nivel mucho más alto a través del ORM Eloquent.

### Instalación
Para instalar Laravel utilizamos el comando: `composer create-project laravel/laravel curso-laravel-styde "x.*"`

Este comando de instalación consta de las siguientes partes:

`create-project` es el comando de Composer para crear un nuevo proyecto.

`laravel/laravel` se corresponde al nombre del proyecto en Packagist. Este nombre se comprende de 2 partes divididas por una barra diagonal. La primera es el nombre de la organización, la segunda es el nombre del proyecto.

`curso-laravel-styde` es el nombre del proyecto, esto puedes personalizarlo a la cadena que quieras, ten en cuenta que este también será el directorio donde Composer instalará tu proyecto, por lo cual si el directorio ya existe y no está vacío, se producirá un error.

`"x.*"` es la versión de Laravel que queremos instalar, si no la especificas se instalará la última versión disponible del framework.
### Documentación oficial
Laravel es un marco de aplicación web con una sintaxis expresiva y elegante. Un marco web proporciona una estructura y un punto de partida para crear su aplicación, lo que le permite concentrarse en crear algo increíble mientras nos preocupamos por los detalles.

Laravel se esfuerza por brindar una experiencia de desarrollador increíble al mismo tiempo que brinda características poderosas, como una inyección de dependencia completa, una capa de abstracción de base de datos expresiva, colas y trabajos programados, pruebas unitarias y de integración, y más.

Ya sea que sea nuevo en los marcos web PHP o tenga años de experiencia, Laravel es un marco que puede crecer con usted. Lo ayudaremos a dar sus primeros pasos como desarrollador web o lo impulsaremos a medida que lleva su experiencia al siguiente nivel. No podemos esperar a ver lo que construyes.

## Angular
Este framework de frontend fue desarrollado por Google, que actualmente posee con una alta demanda. Se ejecuta en JavaScript, que es realmente útil para crear sitios web de una sola página.
### Ventajas
* Implementación de la arquitectura MVC.
* Angular simplifica la forma de administrar estos componentes incluso si un nuevo programador se une al proyecto después de que el proceso de desarrollo ya ha comenzado.
* Angular resuelve el problema de la explotación de funciones globales al limitar el alcance de todas las funciones al módulo en el que se definió y utilizó.
### Desventajas
* Un gran inconveniente de usar Angular son las opciones limitadas de SEO y la poca accesibilidad para los rastreadores de motores de búsqueda.
* Si incorporas a nuevos desarrolladores que están familiarizados con JavaScript para usar el nuevo Angular, les resultará difícil en comparación con o incorporación de Vue.
* La documentación de CLI carece de detalles
### ORM usado
Angular nos permite interactuar con la base de datos a un nivel mucho más alto a través del ORM TypeScript.
### Instalación
Angular CLI es una herramienta NodeJS, es decir, para poder instalarla necesitaremos contar con NodeJS instalado en nuestro sistema operativo, algo que podemos conseguir muy fácilmente yendo a la página de https://nodejs.org y descargando el instalador para nuestro sistema. Además se instala vía "npm".
### Documentación oficial
Este tema puede ayudarlo a comprender Angular: qué es Angular, qué ventajas ofrece y qué puede esperar al comenzar a crear sus aplicaciones.

Angular es una plataforma de desarrollo, construida sobre

 TypeScript. Como plataforma, Angular incluye:
* Un marco basado en componentes para crear aplicaciones web escalables.
* Una colección de bibliotecas bien integradas que cubren una amplia variedad de funciones, incluido el enrutamiento, la gestión de formularios, la comunicación cliente-servidor y más.
* Un conjunto de herramientas de desarrollo para ayudarlo a desarrollar, compilar, probar y actualizar su código.

Con Angular, está aprovechando una plataforma que puede escalar desde proyectos de un solo desarrollador hasta aplicaciones de nivel empresarial. Angular está diseñado para que la actualización sea lo más sencilla posible, así que aproveche los últimos desarrollos con el mínimo esfuerzo. Lo mejor de todo es que el ecosistema de Angular consta de un grupo diverso de más de 1,7 millones de desarrolladores, autores de bibliotecas y creadores de contenido.

Los componentes son los bloques de construcción que componen una aplicación. Un componente incluye una clase de TypeScript con un decorador, una plantilla HTML y estilos. El decorador especifica la siguiente información específica de Angular: `@Component()`

* Un selector de CSS que define cómo se usa el componente en una plantilla. Los elementos HTML de su plantilla que coincidan con este selector se convierten en instancias del componente.
* Una plantilla HTML que le indica a Angular cómo representar el componente
* Un conjunto opcional de estilos CSS que definen la apariencia de los elementos HTML de la plantilla

# Referencias
* J. (2018, 26 febrero). ¿Qué es un ORM? campusMVP.es. Recuperado 24 de junio de 2022, de https://www.campusmvp.es/recursos/post/que-es-un-orm.aspx
* G. (2020, 14 noviembre). TOP FRAMEWORKS DE DESARROLLO WEB EN EL 2020. Glajumedia. https://blog.glajumedia.com/top-frameworks-de-desarrollo-web-en-el-2020/
* The web framework for perfectionists with deadlines | Django. (s. f.). Django. Recuperado 24 de junio de 2022, de https://www.djangoproject.com/
* Spring Framework. (s. f.). Spring. Recuperado 24 de junio de 2022, de https://spring.io/projects/spring-framework
* Laravel - The PHP Framework For Web Artisans. (s. f.). Laravel. Recuperado 24 de junio de 2022, de https://laravel.com/docs/9.x
* Angular. (s. f.). Angular. Recuperado 24 de junio de 2022, de https://angular.io/guide/what-is-angular