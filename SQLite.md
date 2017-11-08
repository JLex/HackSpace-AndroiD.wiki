# CUP2017 Hackspace - Android

<p align="center">
	<img src="https://cdn-images-1.medium.com/max/1600/1*fMPUMki182HzyVZvo_awDw.png" width="700" style="margin: 0 auto; display: block" />
</p>

### [Documentación Android - SQLite](https://developer.android.com/training/data-storage/sqlite.html)

***

## SQLite

SQLite es sistema de gestión de Bases de Datos relacional _muy ligero_, escrito en C y además de _código abierto_. Esto me permite mantener almacenamiento de información de forma sencilla. Forma integral del programa y se guarda como un único fichero en host.

### ¿Cuál es su diferencia con otros gestores de Bases de Datos?

* **No necesita un servidor:** SQLite no ejecuta un proceso para administrar la información, sólo implementa un conjunto de librerías que se encargan de la gestión.

* **No necesita configuración:** Nos libera de cualquier tipo de configuración de puertos, tamaños, ubicaciones, etc.

* **Usa un archivo para el esquema:** Crea un archivo para el esquema completo de una base de datos, y esto preocuparnos en la seguridad, ya que las aplicaciones Android no pueden ser accedidos por contextos externos.

* **Código abierto:** Está disponible al dominio público de los desarrolladores al igual que sus archivos de compilación e instrucciones de escalabilidad.


***

### VENTAJAS
* Ocupa muy poco espacio en disco y memoria
* Muy eficiente y rápido
* Multiplataforma
* Sin administración / configuración
* Dominio público (sin costo)

### DESVENTAJAS
* No admite cláusulas anidadas (where)
* No existen usuarios (no acceso simultáneo por parte de varios usuarios a la vez)
* Falta de clave foránea cuando se crea en modo consola

***

### CONCLUSIÓN

SQLite es una tecnología cómoda para los dispositivos móviles.
Su simplicidad, rapidez y usabilidad permiten un desarrollo muy amigable.


***

### [Chat de consulta](https://gitter.im/HackSpaceTrujillo/Android)
