<a href="https://developer.android.com/docs" target="_blank"><img src="https://asesoriasredesycomputadores.com/wp-content/uploads/2016/06/android-logo.png" width="240px"></a>
***

## Requisitos funcionales

La aplicación Android será de temática libre y deberá ser totalmente funcional y estar lo suficientemente probada como para no contener errores. La funcionalidad de la aplicación deberá cubrir los contenidos impartidos durante el primer y segundo trimestre. No obstante, podrán incorporarse otras funcionalidades no estudiadas en clase, aunque su utilización deberá documentarse convenientemente.

En este sentido, para el desarrollo de la app deberán utilizarse:
* Material Design (**obligatoriamente**).
* Diferentes layouts y vistas (**TextView**, **EditText**, **Button**, **Switch**, **Spinner**, etc.) en función de las necesidades de la aplicación. Esto es, el alumno no deberá basarse en el mismo tipo de layouts y elementos para construir la interfaz, sino que utilizará algunos de los estudiados para demostrar su conocimiento y dotar de versatilidad la UI.
* Se utilizará correctamente el control **RecyclerView** para mostrar listas de elementos en pantalla, utilizando de manera conveniente el adaptador asociado y el patrón de diseño **ViewHolder**.
* Menú genérico de opciones.
* Menú contextual (aparece con una presión larga en la pantalla).
* Se incluirán además diálogos (**Toasts**, **Snackbar**) para mostrar mensajes al usuario siempre que sea conveniente, además de cuadros de alerta (**AlertDialog**), correctamente maquetados, para mostrar ventanas de solicitud de información
* Login sobre Firebase, Google, Facebook, Twitter o Github, utilizando para ello **FirebaseUI**.
* Botones flotantes.
* Notificaciones.
* Servicios.

## Acceso a los datos

La persistencia se puede realizar mediante una base de datos como Firebase; si se desea, también podrá utilizarse localmente SQLite. Otra opción no excluyente es hacer uso de una API realizada en Java, PHP o cualquier otro lenguaje de servidor que acceda a una Base de Datos que puede ser relacional (MySQL, MariaDB, PostgreSLQ) o NoSQL. En cualquier caso, se deberá documentar convenientemente la opción elegida. 

## Aplicación instalable

La aplicación debe estar compilada para ser instalada en un dispositivo Android. Se debe incluir obligatoriamente el fichero **apk** en el repositorio.
