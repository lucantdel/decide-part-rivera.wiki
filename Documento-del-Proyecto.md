# Apartados del documento 

### Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Antoñanzas del Villar, Lucas](https://github.com/lucantdel) | 50 | 53 | 656 | 8 | 7 | Exportacion e Importacion de censos en CSV
[Garcia Garcia, Jaime](https://github.com/jaimegg177) | 45 | 21 | 309 | 6 | 6 | Exportacion e Importacion de censos en XML 
[Gomez Romero, Guillermo](https://github.com/guillegomezz8) | 45 | 29 | 429 | 6 | 7 | Frontend administracion censo, reutilizacion de censos y nuevos atributos al censo
[Moreno Perez, Juan Carlos](https://github.com/juancarlos1907) | 48 | 30 | 706 | 6 | 7 | Registro basico de usuarios en un módulo nuevo, autenticación email y página de inicio. 
[Navarro Sicre, Manuel](https://github.com/mannavsic) | 46 | 24 | 478 | 6 | 5 | Preguntas multirespuesta  
**TOTAL** | 234 | 157 | 2578 | 32 | 32 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

## Resumen ejecutivo 
Este proyecto tiene como objetivo la realización de un incremento funcional a un proyecto ya existente: Decide, un software de voto electrónico utilizado en diferentes ámbitos como la política o simples encuestas de opinión. Sin embargo, el software presenta muchas limitaciones en cuanto a funcionalidad, tiene varios bugs y una interfaz de usuario prácticamente nula.

Inicialmente, decidimos realizar este proyecto en la modalidad part, siendo 2 grupos (decide-part-rivera-1 y decide-part-rivera-2) de 3 y 6 personas respectivamente, con la finalidad de integrarnos y realizar un mayor incremento al producto. A lo largo del desarrollo del proyecto, notamos falta de actividad por parte de ciertos miembros del segundo grupo, que progresivamente se hacia notar más y más. Observamos que algunos compromisos acordados durante le las reuniones en las que asignábamos tareas y fechas límite no se cumplían, y no fue hasta el final del cuatrimestre, tras la realización del examen teórico de la asignatura, cuando 4 miembros del rivera-2 dejaron el grupo, dejando a dicho grupo con 2 personas. Dada la situación, tuvimos una reunión con el profesor, que nos recomendó reestructurarnos y unificarnos en un único grupo (decide-single-rivera), abandonando así la idea de integrar los cambios realizados. Esta unión, aunque surgió de la necesidad, resultó en una mayor eficiencia y productividad y mayor cohesión del grupo.
Nuestro trabajo se centró en la ampliación y mejora del sistema de votaciones Decide, aportando innovaciones significativas y mejoras técnicas. Entre las funcionalidades desarrolladas, destacan:
* Exportación e Importación de Censos en CSV: permite, dada la id de una votación, importar y exportar los votantes de dicha votación en formato CSV, comúnmente utilizado, permitiendo previsualizar antes de descargar.
* Exportación e Importación de Censos en XML: permite importar los votantes de una o más votaciones desde un solo archivo XML y exportar todos los votantes de todas las votaciones existentes en un solo archivo XML.
* Frontend para Administración de Censos: mejoramos la interfaz de usuario para la administración de censos y el inicio de sesión y registro de usuarios, proporcionando una experiencia más intuitiva y eficaz para los administradores del sistema.
* Reutilización de Censos y nuevos atributos: esta funcionalidad ofrece una mayor flexibilidad y profundidad en el manejo de los censos, mejorando significativamente la eficiencia del proceso electoral. Los nuevos atributos permiten implementar diferentes tipos de votaciones según dichos atributos, por ejemplo, por rangos de edad, por sexo, por lugar de residencia, etc. Aunque finalmente, este tipo de votaciones no se llegaron a realizar por el abandono de ciertos integrantes mencionado anteriormente.
* Registro Básico de Usuario: Implementamos un sistema de registro simplificado que mejora la accesibilidad para los nuevos usuarios.
* Autenticación por Email y Página de Inicio: con estas mejoras, hemos aumentado la seguridad y la comodidad para los usuarios, ofreciendo un proceso de autenticación más robusto y una interfaz de inicio más acogedora y funcional.
* Preguntas multirespuesta: permite tener una mayor variedad de preguntas dado que gracias a esta funcionalidad, ya que el usuario podrá seleccionar varias respuestas para una sola pregunta.
En el aspecto técnico, adoptamos principios de la integración continua para garantizar la eficacia y calidad de nuestro software. Utilizamos GitHub Actions para automatizar tareas como la instalación y configuración de dependencias, ejecución de pruebas, actualización y publicación de imágenes de Docker en Docker Hub. Además, integramos herramientas como Codacy para analizar la cobertura y calidad del código y revisamos el formato de los commits para mantener un alto estándar de desarrollo.

Finalmente, el despliegue de la aplicación se realizó tanto en Docker como en PythonAnywhere. 

En resumen, este proyecto no solo ha cumplido con sus objetivos técnicos y funcionales, sino que también ha sido una oportunidad de crecimiento personal y profesional para cada uno de los miembros del equipo. Nos ha permitido demostrar nuestra competencia en el desarrollo de software, la integración continua y la mejora de sistemas existentes, preparándonos para futuros desafíos en el campo de la ingeniería de software.


### Descripción del sistema (1.500 palabras aproximadamente)
# Descripción del Sistema

# Descripción del Sistema

En este documento se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

## Introducción

En este apartado, trataremos detalladamente la descripción del sistema en el que hemos trabajado como **decide-single-rivera**. Explicaremos los aspectos funcionales y arquitectónicos, describiendo de forma más técnica sus componentes, concluyendo con la relación que tienen los subsistemas entre ellos.

## Plataforma Base

El sistema en el que están basados nuestros incrementos es una versión de una plataforma de voto electrónico, llamada "Decide". El objetivo era aplicar cambios e implementar mejoras para practicar los conocimientos de la asignatura, usando este sistema que es un software libre y público cuyo código está disponible en GitHub.

## Arquitectura

La arquitectura está dividida en módulos independientes conectados mediante una API, esto ayuda a desacoplar las dependencias entre la carga de desarrollo para las tareas de los distintos integrantes del equipo. Los módulos son:

- **base**: módulo principal por defecto de Django, contiene todas las funcionalidades comunes con los demás módulos.
- **auth**: almacena la autenticación de los votantes.
- **census**: registra el censo que relaciona a los usuarios con las votaciones a las que puedan acceder y en las que pueden participar.
- **voting**: para la realización de los votos, de forma predeterminada venía solo implementada la votación básica de una sola respuesta a seleccionar. Nosotros hemos implementado la votación multirrespuesta.
- **booth**: encargada de gestionar la acción de votar por parte de los usuarios. Tiene que haberse iniciado sesión y estar incluido en el censo de la votación en cuestión.
- **mixnet**: gestiona la criptografía del sistema.
- **postproc**: hace el recuento de los votos para obtener los resultados de una votación.
- **Visualizer**: proporciona un frontend simple mostrando una tabla con los resultados, votantes…

## Nuevas Funcionalidades

Ahora, explicaremos las nuevas funcionalidades implementadas por parte de nuestro equipo en este proyecto.

- **Votación preguntas multirrespuesta**: Este tipo de votaciones, aporta la posibilidad de hacer votaciones en las que las preguntas permiten seleccionar varias respuestas de entre las posibles. Hemos tenido que adaptar la forma en la que se registraban los votos ya que ahora se tienen que recontar las opciones elegidas, dentro de las que el votante ha seleccionado.
- **Registro de usuarios**: el sistema por defecto no contaba con una funcionalidad de registro, sino más bien había que crear un usuario dentro de la consola para administradores de Django y utilizar esos datos para iniciar sesión.
- **Autenticación por email**: al registrarse se envía un correo para verificar la identidad al correo asociado.
- **Interfaz página de inicio**: el sistema no tiene una colección de interfaces desarrollada y detallada, por lo que, para gestionar las funcionalidades principales y básicas, se ha diseñado una página sencilla para el inicio.
- **Interfaz para la administración del censo**: ya que en nuestro proyecto le hemos dado mucha importancia al módulo de censo y tenemos varias funcionalidades implementadas en él, hemos añadido un frontend para gestionar todas las funcionalidades posibles.
- **Exportación e importación de censo en formato XML**: hemos implementado la posibilidad de exportar todos los registros de censo del sistema de manera sencilla a un archivo de tipo XML. También, la opción de importar entradas de censo para que se registren total o parcialmente, ya que, si el fichero introducido tiene repeticiones, no se duplican, sino que, se añaden las que no existen.
- **Exportación e importación de censo en formato CSV**: hemos implementado la posibilidad de exportar todos los registros de censo correspondientes a una votación en concreto del sistema de manera sencilla, a un archivo de tipo CSV. También se puede previsualizar antes de exportar. Igual sucede con la importación, se especifica a qué votación se quiere asociar el censo que se quiere introducir en el sistema, y se aporta el fichero .csv.
- **Reutilización de censo**: hemos añadido la posibilidad de reutilizar el censo de una votación, o varias, para otras votaciones con registros de censo existentes o no.

## Automatización e Integración Continua

Además, en nuestro proyecto le hemos dado mucha importancia a la automatización e integración continua, mejorando mucho los jobs del workflow. Hemos implementado el análisis de la cobertura de código con Codacy, la ejecución de las pruebas, el despliegue en Docker, análisis de código, instalación de dependencias, revisión de los formatos de los commits, dos versiones diferentes de Postgres y Python.

## Introducción

En este apartado, trataremos detalladamente la descripción del sistema en el que hemos trabajado como **decide-single-rivera**. Explicaremos los aspectos funcionales y arquitectónicos, describiendo de forma más técnica sus componentes, concluyendo con la relación que tienen los subsistemas entre ellos.

## Plataforma Base

El sistema en el que están basados nuestros incrementos es una versión de una plataforma de voto electrónico, llamada "Decide". El objetivo era aplicar cambios e implementar mejoras para practicar los conocimientos de la asignatura, usando este sistema que es un software libre y público cuyo código está disponible en GitHub.

## Arquitectura

La arquitectura está dividida en módulos independientes conectados mediante una API, esto ayuda a desacoplar las dependencias entre la carga de desarrollo para las tareas de los distintos integrantes del equipo. Los módulos son:

- **base**: módulo principal por defecto de Django, contiene todas las funcionalidades comunes con los demás módulos.
- **auth**: almacena la autenticación de los votantes.
- **census**: registra el censo que relaciona a los usuarios con las votaciones a las que puedan acceder y en las que pueden participar.
- **voting**: para la realización de los votos, de forma predeterminada venía solo implementada la votación básica de una sola respuesta a seleccionar. Nosotros hemos implementado la votación multirrespuesta.
- **booth**: encargada de gestionar la acción de votar por parte de los usuarios. Tiene que haberse iniciado sesión y estar incluido en el censo de la votación en cuestión.
- **mixnet**: gestiona la criptografía del sistema.
- **postproc**: hace el recuento de los votos para obtener los resultados de una votación.
- **Visualizer**: proporciona un frontend simple mostrando una tabla con los resultados, votantes…

## Nuevas Funcionalidades

Ahora, explicaremos las nuevas funcionalidades implementadas por parte de nuestro equipo en este proyecto.

- **Votación preguntas multirrespuesta**: Este tipo de votaciones, aporta la posibilidad de hacer votaciones en las que las preguntas permiten seleccionar varias respuestas de entre las posibles. Hemos tenido que adaptar la forma en la que se registraban los votos ya que ahora se tienen que recontar las opciones elegidas, dentro de las que el votante ha seleccionado.
- **Registro de usuarios**: el sistema por defecto no contaba con una funcionalidad de registro, sino más bien había que crear un usuario dentro de la consola para administradores de Django y utilizar esos datos para iniciar sesión.
- **Autenticación por email**: al registrarse se envía un correo para verificar la identidad al correo asociado.
- **Interfaz página de inicio**: el sistema no tiene una colección de interfaces desarrollada y detallada, por lo que, para gestionar las funcionalidades principales y básicas, se ha diseñado una página sencilla para el inicio.
- **Interfaz para la administración del censo**: ya que en nuestro proyecto le hemos dado mucha importancia al módulo de censo y tenemos varias funcionalidades implementadas en él, hemos añadido un frontend para gestionar todas las funcionalidades posibles.
- **Exportación e importación de censo en formato XML**: hemos implementado la posibilidad de exportar todos los registros de censo del sistema de manera sencilla a un archivo de tipo XML. También, la opción de importar entradas de censo para que se registren total o parcialmente, ya que, si el fichero introducido tiene repeticiones, no se duplican, sino que, se añaden las que no existen.
- **Exportación e importación de censo en formato CSV**: hemos implementado la posibilidad de exportar todos los registros de censo correspondientes a una votación en concreto del sistema de manera sencilla, a un archivo de tipo CSV. También se puede previsualizar antes de exportar. Igual sucede con la importación, se especifica a qué votación se quiere asociar el censo que se quiere introducir en el sistema, y se aporta el fichero .csv.
- **Reutilización de censo**: hemos añadido la posibilidad de reutilizar el censo de una votación, o varias, para otras votaciones con registros de censo existentes o no.

## Automatización e Integración Continua

Además, en nuestro proyecto le hemos dado mucha importancia a la automatización e integración continua, mejorando mucho los jobs del workflow. Hemos implementado el análisis de la cobertura de código con Codacy, la ejecución de las pruebas, el despliegue en Docker, análisis de código, instalación de dependencias, revisión de los formatos de los commits, dos versiones diferentes de Postgres y Python.

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
En esta sección, proporcionaremos una panorámica del proceso seguido y las herramientas empleadas durante el desarrollo del proyecto. Desde el inicio, nos encontramos con la peculiaridad de comenzar como dos grupos, pero hacia el final de la entrega, cuatro personas abandonaron el proyecto. Esto nos llevó a replantear nuestro enfoque y tomar la decisión de trabajar todos en un grupo en lugar de mantener la estructura inicial de dos grupos.

Durante el desarrollo del proyecto, nos encontramos con una serie de desafíos que pusieron a prueba la capacidad del equipo para adaptarse y encontrar soluciones efectivas. La disolución de los dos grupos iniciales hacia el final de la entrega, con la partida de cuatro miembros, fue un punto de inflexión que nos llevó a replantear nuestro enfoque y adoptar una estrategia de trabajo en un único grupo. Esta transición no solo requirió ajustes logísticos, sino también una reevaluación de nuestras metas y asignación de tareas.

El reparto de tareas resultó ser un proceso exitoso, a pesar de los cambios inesperados en la composición del equipo. Cada miembro contribuyó de manera destacada, superando las expectativas incluso en medio de las dificultades. La gestión de la carga de trabajo se realizó con eficiencia, y la fuerte integración originalmente planeada entre los grupos se adaptó a la nueva estructura de trabajo individual.

Una de las decisiones destacadas fue la implementación de una página de inicio que reemplazara la consulta del proyecto desplegado. Esta página incluía un registro de usuarios básico y botones adicionales para mejorar la accesibilidad. Aunque originalmente planeamos implementar un login para los usuarios registrados, nos encontramos con dificultades técnicas que impidieron su realización. También agregamos un atajo conveniente para el login del administrador, simplificando el acceso a funciones clave.

Para ilustrar mejor el proceso de desarrollo, consideremos la funcionalidad de registro de usuarios. Decidimos crear una interfaz intuitiva que permitiera a los usuarios registrarse fácilmente en nuestra plataforma. Sin embargo, durante la implementación, nos enfrentamos a desafíos específicos relacionados con la validación de datos y la integración con otras partes del sistema. Estos desafíos se abordaron mediante la colaboración estrecha entre los miembros del equipo y la realización de pruebas exhaustivas para garantizar la calidad del código.

En lugar de seguir el enfoque GitFlow, optamos por inspeccionar detenidamente el código y realizar merges directos en la rama principal (master). Esta decisión se tomó después de una cuidadosa evaluación de nuestras necesidades y la dinámica del equipo. Presentamos diversas alternativas de políticas de ramas y, tras una votación, elegimos seguir la estrategia definida en el diario de equipo.

En cuanto a la gestión de incidencias, se estableció un protocolo claro para su manejo. La creación de issues se simplificó con plantillas personalizadas y un proceso paso a paso que involucra asignación de tareas, asignación de milestones y seguimiento de estados. Además, definimos un conjunto de normas para los commits, facilitando la colaboración y manteniendo la coherencia en el desarrollo del código.

Gestión de Issues:

1.Crear Issue con nombre de la funcionalidad.
2.Asignarse la issue cada miembro.
3.Asignar el milestone correspondiente.
4.Mover la issue al estado correspondiente (inicialmente Todo o In Progress).
5.Una vez implementada la funcionalidad, mover a In Review.
6.Crea una PR y asignar un compañero para su revisión.
7.El compañero asignado revisa, comenta, mergea, mueve la issue a Done y la cierra

Guía de commits:

Separación del Título y el Cuerpo:
Utiliza una línea en blanco entre el título del commit y el cuerpo.
Limita el título a 50 caracteres y el cuerpo a 72 caracteres por línea.

feat: Agregar nueva funcionalidad

Descripción más detallada de la nueva funcionalidad y cómo se implementa.

Tipos de Commit:
Utiliza palabras clave en el título para indicar el propósito del commit:
-feat (Feature):
Se utiliza para indicar la adición de una nueva característica o funcionalidad al proyecto.
-feat: Agregar funcionalidad de búsqueda por categoría
-fix:
Indica la corrección de un error o bug en el código.
-fix: Corregir manejo incorrecto de excepciones en el formulario de registro
-docs:
Utilizado cuando se realiza una modificación o adición a la documentación del proyecto.
-docs: Actualizar la documentación del API con ejemplos claros
-style:
Refiere a cambios que no afectan la lógica del código (espacios en blanco, formato, punto y coma, etc.).
-style: Alinear código según estándares de estilo
-refactor:
Indica una modificación en el código que no corrige errores ni añade nuevas características, sino que mejora la estructura o eficiencia del código existente.
-refactor: Reorganizar la estructura de archivos para mejorar la legibilidad
-test:
Se refiere a la adición o modificación de pruebas unitarias o pruebas de integración.
-test: Agregar casos de prueba para la funcionalidad de autenticación
-chore:
Utilizado para cambios en el código que no afectan la lógica de negocio ni las pruebas. Pueden ser tareas de construcción, configuración, etc.
chore: Actualizar dependencias del proyecto

Título Explicativo:
El título debe ser conciso pero informativo, describiendo el cambio en términos claros y comprensibles.

Cuerpo Informativo:
Proporciona detalles adicionales en el cuerpo del commit.
Explica el porqué del cambio y cualquier información relevante.

Plantilla:
tipo: asunto
cuerpo
tipo
- feat (nueva funcionalidad)
- fix (corrección de bugs)
- research (incorporación de código experimental, puede ser no funcional)
- refactor (refactorización de código)
- docs (actualización de documentación)
- test (incorporación o modificación de tests)
- conf (modificación de archivos de configuración)

Asunto:
Consiste en una breve descripción del problema que se ha tratado y que debe de comenzar con un verbo en participio.
Se referenciará la issue correspondiente (en caso de existir) tal que: `#<ID_issue>`

Cuerpo (opcional):
Se utilizará en caso de que el asunto no sea suficientemente descriptivo.

Ejemplo
conf : Actualizado docker-compose.yml #1

Y la politica de nombramiento de ramas:
UVUS/[número de issue]-nueva_funcionalidad (palabras separadas por barras bajas y en minúsculas omitiendo artículos y palabras no relevantes)

La estrategia de pruebas adoptada incluyó un enfoque en errores conocidos y valores límite. Además de las pruebas unitarias, incorporamos pruebas con Selenium para garantizar el correcto funcionamiento de las funcionalidades a nivel de usuario. Este enfoque integral nos permitió identificar y abordar posibles problemas de manera proactiva, asegurando una mayor calidad del código.

### Entorno de desarrollo (800 palabras aproximadamente)

El entorno de desarrollo para "decide-rivera" se ha centrado en el uso de Django, aprovechando sus capacidades para el desarrollo rápido y seguro de aplicaciones web. Se han utilizado versiones específicas de Django, la cual ha sido la versión 4.1 y para Python hemos usado la versión 3.10 para poder garantizar la compatibilidad y seguridad del sistema.

El equipo de desarrollo optó por utilizar Visual Studio Code como su Entorno de Desarrollo Integrado (IDE) principal debido a sus múltiples beneficios en comparación con otros IDEs similares. Una de las principales ventajas de Visual Studio Code es su flexibilidad, permitiendo a los desarrolladores personalizar su entorno de trabajo a través de la instalación de extensiones específicas para Python y otras herramientas útiles para el trabajo en equipo. Estas extensiones han sido cruciales para mejorar la eficiencia en el desarrollo.

Para instalar y configurar el sistema, se han seguido pasos detallados que incluyen la configuración del entorno de desarrollo, la instalación de dependencias mediante el archivo requirements.txt el cual incluye todas las dependencias del proyecto con sus respectivas versiones y la configuración de bases de datos la cual es PostgreSQL que  es un sistema de gestión de bases de datos relacional y objeto-relacional de código abierto. Es conocido por su robustez, escalabilidad, y soporte a estándares y funciones avanzadas. El equipo ha utilizado en su totalidad maquinas virtuales de Ubuntu en las cuales cada desarrollador se creaba un entorno virtual de Python. A continuación tenemos el proceso para poder desplegar decide detallado:

1. Creación y ejecución del entorno:
   - `python3.10 -m venv egcenv`
   - `source egcenv/bin/activate`

2. Instalación del proyecto:
   - Accedemos a la carpeta del proyecto e instalamos [`requirements.txt`](https://github.com/lucantdel/decide-part-rivera/blob/master/requirements.txt) con el siguiente comando: `pip install -r requirements.txt`
   - Creamos nuestra base de datos siguiendo los siguientes pasos:
     - `sudo -u postgres psql`
     - `psql -c "create user decide with password 'decide'"`
     - `psql -c "create database decide owner decide"`
   - Realizamos las migraciones del proyecto:
     - `./manage.py makemigrations`
     - `./manage.py migrate`
   - Creamos un super usuario para acceder al panel de administración de admin:
     - `./manage.py createsuperuser`
   - Creamos nuestro archivo `local_settings.py` a la altura del archivo `local_settings.example.py` creado como referencia para ajustarlo a nuestra propia configuración. Concretamente cambiaremos los siguientes campos:

```python
MODULES = [
    'authentication',
    'base',
    'booth',
    'census',
    'mixnet',
    'postproc',
    'store',
    'visualizer',
    'voting',
    'customuser',
]

BASEURL = 'http://0.0.0.0:8000'

APIS = {
    'authentication': BASEURL,
    'base': BASEURL,
    'booth': BASEURL,
    'census': BASEURL,
    'mixnet': BASEURL,
    'postproc': BASEURL,
    'store': BASEURL,
    'visualizer': BASEURL,
    'voting': BASEURL,
    'customuser': BASEURL,
}

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'decidedb',
        'USER': 'decideuser',
        'PASSWORD': 'decidepass123', 
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```
3. Ejecutar el proyecto:
   - `./manage.py runserver`

### Ejercicio de propuesta de cambio
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

Un ejercicio de propuesta de cambio seria por ejemplo implementar la exportacion de censos a excel.Para su implementacion habria que crear una funcion 
en el archivo view.py del modulo census, tambien deberiamos crear una template en html para hacer mas facil de ejecutar la funcionalidad asi como un form para poder seleccionar un censo en concreto a exportar.Una forma de crear esta funcionalidad seria mediante el modulo csv de python con el cual podemos construir un csv con la informacion de un censo y asi poder exportarlo.

Para realizar esta propuesta debemos seguir los siguientes pasos:

1. Crear una issue en el repositorio de git usando la plantilla de Feauture Request, rellenamos la plantilla deberia quedar una cosa como esta:

![image](https://github.com/lucantdel/decide-part-rivera/assets/72858091/80af377d-7f02-4963-b106-70a1b6fa281a)


2. Al crear esta issue en el git, en nuestro apartado projects del repositorio estara en la columna de To Do.Para empezar a trabajar en esta implementacion abriremos la consola de Visual Studio Code y nos moveremos a nuestra rama master y ejecutaremos el comando `git pull` para tener la ultima version de nuestro proyecto y posteriormente crearemos la rama donde desarrollaremos la funcionalidad con el comando `git checkout -b rama_nueva` siguiendo el convenio establecido para nombrar nuestra rama `UVUS/descripccion_breve`

3. Una vez tenemos la rama, moveremos nuestra issue de To Do a In progress en el tablero de Projects de Git y comenzaremos con la implementacion.

4. Una vez hemos creada la funcionalidad, es necesario realizar migraciones en la base datos. Esto se realizará utilizando el comando `./manage.py makemigrations`, y posteriormente `./manage.py migrate`.

5. Una vez hemos creado estos módulos, es necesario realizar migraciones en la base datos. Esto se realizará utilizando el comando `./manage.py makemigrations`, y posteriormente `./manage.py migrate`.

6. Si probamos a ejecutar `./manage.py runserver`, podremos comprobar que los censos se pueden exportar pasandole el id de una votacion concreta a traves de un form en la template de exportacion a excel.

7. Una vez terminadas las funcionalidades, se deben añadir con `git add .`, crear un commit con `git commit`, para que nos muestre la plantilla de commit y poder rellenarla quedaria algo asi: 

![image](https://github.com/lucantdel/decide-part-rivera/assets/72858091/41879b33-36a1-4c29-89ed-359231d40d54)

   Cuando la rellenemos podremos enviar los cambios a la rama en el repositorio con `git push`.

8. Para finalizar crearemos una Pull Request para mergear nuestra rama sobre la rama master, esta rama debera pasar los jobs configurados en Actions y luego debera ser revisado por otro de los miembros del equipo de trabajo, si la Pull Request pasa el Actions y el revisor comprueba que funciona correctamente sera aceptada y mergeada a master.

### Conclusiones y trabajo futuro
Como conclusiones, podriamos decir que se ha llevado a cabo un  buen trabaja a pesar de los contratiempos que hemos sufrido ya que en primer momento eramos 2 equipos uno de 3 personas y otro de 6 personas pero por diferentes motivos el segundo equipo ha acabo con solo 2 integrantes por lo que hemos decidido pasar a ser un solo grupo y que nuestro proyecto pasara de part a single, así que aun estos contratiempos hemos logrado desarrollar varias funcionalidades a parte de haber seguido todas la politicas establecidas respecto a commits, gestion de incidencias etc...