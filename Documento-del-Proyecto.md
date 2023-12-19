El documento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en clases. 

Debe tener claramente identificados los nombres y apellidos de cada componente, grupo al que pertenecen (1, 2, o 3 mañana o tarde), curso académico, nombre del proyecto (seguir la política de nombres). Use este [[modelo de portada]] para el documento del proyecto y alójelo en su repositorio o en una página del [wiki](https://1984.lsi.us.es/wiki-egc/) de la asignatura.  

Debe ser un documento elaborado en formato [wiki]. 

Debe ser un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y profesional.

Este curso se recomienda que el documento se aloje o bien en el [wiki de la asignatura](https://1984.lsi.us.es/wiki-egc/) o bien en el repositorio del proyecto usando para ello el lenguaje de [markdown](https://guides.github.com/features/mastering-markdown/) que ofrece github. 

Tenga en cuenta los siguientes comentarios generales: 

* Siempre diferencie claramente las secciones y subsecciones y para ello use etiquetas de encabezado como las que se disponen en los lenguajes tipo _markdown_

# Apartados del documento 

El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:

### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Antoñanzas del Villar, Lucas](https://github.com/lucantdel) | 50 | 40 | 401 | 8 | 7 | Exportacion y Importacion de censos en CSV
[Garcia Garcia, Jaime](https://github.com/jaimegg177) | 45 | 11 | 259 | 6 | 6 | Exportacion y Importacion de censos en XML 
[Gomez Romero, Guillermo](https://github.com/guillegomezz8) | 45 | 26 | 402 | 6 | 7 | Frontend administracion censo, reutilizacion de censos y nuevos atributos al censo
[Moreno Perez, Juan Carlos](https://github.com/juancarlos1907) | 48 | 25 | 706 | 6 | 7 | Registro basico de usuarios en un módulo nuevo, autenticación email y página de inicio. 
[Navarro Sicre, Manuel](https://github.com/mannavsic) | 46 | XX | YY | ZZ | II | Descripción breve  
**TOTAL** | 234 | tXX | tYY | tZZ | tII 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

## Resumen ejecutivo (800 palabras aproximadamente)
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información: 
  * Objetivos
  * Incrementos
  * Procedimientos y herramientas

### Descripción del sistema (1.500 palabras aproximadamente)
Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

"El desarrollo del proyecto "decide-rivera" ha seguido un enfoque iterativo y colaborativo. Utilizando herramientas como Git para el control de versiones y la integración continua, el equipo ha podido trabajar de manera eficiente y cohesiva."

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