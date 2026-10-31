
¿Qué diferencia hay entre una imagen y un contenedor? ¿Y entre un volumen y la capa de escritura del contenedor?

Entonces, la diferencia entre una imagen y un contenedor es que la imagen es como la plantilla para crear un contenedor, la imagen contiene las instrucciones y capas necesarias para contenerizar la aplicación. Yo puedo crear varios contenedores en base a una misma imagen. Es decir, el contenedor es una instancia activa de la imagen, ya la aplicación ejecutándose como tal con las instrucciones de contenerización descritas en la imagen. Por ejemplo, en el taller, cuando corríamos la imagen del proyecto, estabamos ejecutando esas instrucciones de contenerización de la imagen y corría la app.
Y con respecto a la principal diferencia entre un volumen y la capa de escritura del contenedor, es que el volumen persiste a través del tiempo, sin importar si el contenedor también lo hace. En cambio, la capa de escritura del contenedor está ligada al tiempo de vida del contenedor. Es decir, que si yo guardo algo en la capa de escritura del contenedor, esta cosa se va a eliminar cuando yo elimine el contenedor (no si lo detengo, si lo detengo la información sí permanece guardada). Sin embargo, si las guardo en un volumen y apago el contenedor, esa información igual se va a guardar, a menos que yo borre como tal el volumen. Por ejemplo, cuando se eliminaba el contenedor de Minecraft y se volvía a crear, los mundos creados permanecían, pues estaban en el volumen, pero cuando se eliminaba el volumen, ya no se podía acceder a ellos.


¿Por qué el orden de las instrucciones del Dockerfile afecta el tiempo de construcción?

 Lo que pasa es que en el Docker file se encuentran las instrucciones como la receta para empaquetar y construir una imagen. Y este proceso de Dockerfile tiene un sistema de caché que le permite reutilizar instrucciones previamente ejecutadas, así reduciendo los tiempos de construcción y empaquetamiento.

¿Por qué 5 réplicas en una sola máquina no dan alta disponibilidad?

Debido a que una disponibilidad aceptable tiene que ver con poder acceder a la información cada vez que se necesite por las personas autorizadas. Y esto usualmente se logra por hacer redundancia de dispositivos para que si uno se cae, el otro pueda soportarlo y de esta manera sigan disponibles los datos o la información. pero en ese caso sugerido de 5 réplicas en una sola máquina, solo habíra redundancia a nivel de aplicación y no de máquina porque toda la información llega a la misma máquina. Entonces, si esta máquina se me caen las 5 instancias de la imagen que tengo en esa máquina, lo que se le podría conocer como un punto único de fallo.


¿Qué riesgos de seguridad tiene una imagen que corre como root o que incluye herramientas de compilación?

entre los riesgos más grandes que se pueden notar de este caso es que si por alguna razón un atacante se aprovecha de una vulnerabilidad del contenedor en raíz, ya estaría con permisos de root, es decir, permisos de administrador, con privilegios para hacer "lo que quiera". Y también, si incluye herramientas de compilación Y el atacante logra aprovecharse de alguna vulnerabilidad de este contenedor, es más probable que pueda installar y poner a funcionar algún tipo de malware o virus que no podría sin herramientas de compilación.