# *Docker*

Docker es un motor sistemas de contenedores para simular de forma virtual el software justo y necesario para armar un servicio especifico, pero sin la necesidad de instalar un `kernel`(*es decir el núcleo de un sistema operativo que conecta el hardware con las aplicaciones*) sino que utiliza el del anfitrión. La útilidad de esto es que, a diferencia de las máquinas virtuales que requieren sistema operativo completo donde el número de la cantidad de `VM` (*la abrebiación de máquina virtual en ingles*) que podemos tener prendida a la vez no supera ni los 2 dígitos, con los contenedores podemos tener un gran cantidad abierta con una buena eficiencia y que no requeriran muchos recueros, donde solo se verá limitada a la potencia de nuestros equipos.

Pero ¿qué es un contenedor?. Bueno, algo importante a aclarar es que cuando hablamos de contenedores no siempre hablamos de Docker, pero cuando hablamos de Docker siempre hablamos de contenedores. Si bien dijimos que no usan un kernel como sistema operativo, sí usan algo muy parecido, que es la ímagen.

<img src="img/VM y Con.png" alt="Comparación y diferencias entre VM y contenedores" width="960" height="">

## *Funcionamiento de Docker*

Ya vimos como qué es y para qué sirve, pero ¿cómo creamos nuestro Docker? Bueno, trataré de explicarlo con lo que he aprendido en clases respaldado con algunos videos que vi en YouTube y de ante mano pido disculpas si no abarco todo lo relacionado con el trabajo.

### *1. Creacción y contenido de los ficheros principales*

Primero instalamos el motor de Docker Engine (aunque nosotros hizmos algo más) para crear el contenedor, y después descargamos una imágen para este mismo, donde se puede especificar cual imagen y versión queremos. En nuestro caso es ***nginx:1.27-alpine***. Siendo un sistema de servidor web de código abierto que también funciona como proxy inverso, balanceador de carga y caché HTTP

<img src="img/Imagen.png" alt="Imagen" width="960" height="">

### *2. Docker Desktop*

Si Docker es el código del sistema pues Docker Desktop vendría a ser el entorno visual de ese código, aunque es más que eso ya que hace compatible Windows con Linux gracias al `WSL2` (*Windows Subsystem for Linux*) ya que Docker funciona con el Kernel de Linux. Así no se tiene que usar los comandos sino que por medio de íconos de que funcionan como botones se puede tener el mismo resultado.

<img src="img/Desktop fallando.png" alt="Odio mi suerte" width="960" height="">

### *3. Despliegue del contenedor*

Para crear el contenedor, al menos en nuestro caso, se ejecuta el siguiente comando:

```
docker compose up -d --build nginx
```
Luego nos vamos a Docker Desktop y ahí podremos ver nuestro contenedor, donde podremos ver todas las funciones que podamos hacer de forma visual e intuitiva.

<img src="img/" alt="Literal nada" width="960" height="">

