***

# INTRODUCCIÓN
Se utiliza el servicio de **Google Cloud** para crear una máquina virtual en la nube utilizando el sistema operativo Linux, en este caso Ubuntu 18.04 LTS. En la máquina virtual creada, se desarrollan todas las actividades que se realizaron durante el curso en las que está involucrado OpenMP (Actividades 1.3, 1.4, 1.5, 2.1 y 2.2) y se ejecutan, con el propósito de comparar los resultados de mi equipo con respecto al servidor que se tiene en operación.

***

# DESARROLLO
## 1. Crear una Cuenta Nueva
Entrar a la página [cloud.google.com](https://cloud.google.com/) y dar click en **Comenzar sin costo**:

![01](https://user-images.githubusercontent.com/75114333/200703683-45da8a13-876c-4301-8f5f-0a7d27d4924e.jpg)

Se procede al llenado de datos y se da click en **CONTINUAR**:

![02](https://user-images.githubusercontent.com/75114333/200703860-16344891-cab0-49ab-858d-43302b63ed06.jpg)

Se llenan los datos solicitados:

![03](https://user-images.githubusercontent.com/75114333/200703868-f18eff76-01ef-42a3-9249-db15bb8373d0.jpg)

Se da click en **INICIAR PRUEBA GRATUITA**:

![04](https://user-images.githubusercontent.com/75114333/200703873-19a7d0e1-ed27-4f65-98b6-d3e8677332fb.jpg)

Luego de completar el proceso de Crear una Cuenta Nueva, aparecerá la siguiente página: 

![05](https://user-images.githubusercontent.com/75114333/200704576-b2608a41-0a25-4e67-bbf7-8275303d0bf5.jpg)

## 2. Crear una instancia de Máquina Virtual

Para poder crear una nueva instancia de Máquina Virtual, se busca en la barra lateral izquierda y se sigue la siguiente ruta **Compute Engine** > **Instancias de VM** y se da click en esa opción:

![06](https://user-images.githubusercontent.com/75114333/200704815-42bb3f1a-c4ea-4ae6-96e7-8d26d678e7d0.jpg)

Click en **HABILITAR**:

![07](https://user-images.githubusercontent.com/75114333/200705061-0e873f3e-691d-43f4-838d-d7a10983c01f.jpg)

Click en **CREAR INSTANCIA**:

![08](https://user-images.githubusercontent.com/75114333/200705081-0bcdb053-7405-4e02-9c6f-bc880092f81a.jpg)

Se le da un nombre a la Máquina Virtual y se escogen los detalles:

![09](https://user-images.githubusercontent.com/75114333/200705091-8f1986d8-bbf3-4fd0-8571-2ee9acd26917.jpg)

Se escoge Ubuntu para el Disco de arranque, se seleccionan los últimos detalles y se da click en **CREAR**:

![10](https://user-images.githubusercontent.com/75114333/200705118-21ec161f-dd68-4f0f-a27e-5e2bc775289b.jpg)

Listo, ya tendrás creada tu Máquina Virtual creada en Google Cloud.

## 3. Primeros pasos con la Máquina Virtual

En el Dashboard de Compute Engine se puede ver la Máquina Virtual creada con el nombre que se seleccionó, para poder abrir la terminal de la Máquina Virtual se selecciona que el tipo de conexión sea SSH y se da click en el triángulo hacia abajo seguido de **Abrir en otra ventana del navegador**:
 
![11](https://user-images.githubusercontent.com/75114333/200705125-317f13a9-2730-4929-b119-4fb13f1fc953.jpg)

Se abrirá en otra ventana la terminal de la Máquina Virtual.

**NOTA:** Antes de instalar gcc se recomienda hacer una actualización con el comando ```sudo apt-get update```, también se recomienda instalar nano para poder modificar los códigos que se suban a la Máquina Virtual, esto se hace con el comando ```sudo apt-get install nano```. Una vez hecho esto se procede a instalar gcc con el siguiente comando ```sudo apt-get install gcc``` y luego se teclea Y como se ve en la siguiente imagen: 

![12](https://user-images.githubusercontent.com/75114333/201400150-0bc40366-d26a-408b-9b8e-38dc7240a73d.jpg)

Una vez realizadas las previas instalaciones se procede a subir el archivo como se ve en la siguiente imagen: 

![14](https://user-images.githubusercontent.com/75114333/201402044-c840167b-68e5-436a-bae8-b957bf555dcc.jpg)

Una vez que se subió se ve una notificación de que se subió el archivo correctamente

![15](https://user-images.githubusercontent.com/75114333/201400305-e883f1be-9a68-4f97-8bd0-0316c74cefbe.jpg)

Para corroborar que se subió el archivo se puede ejecutar ```ls``` y se ve la lista de archivos, una vez que confirma que está el archivo procedemos a ejecutar el código que se subió, en este caso se compila con el comando ```gcc -o act1_3 -fopenmp act1_3.c``` y para ejecutar es con el comando ```./act1_3```, el ejemplo se puede ver en la siguiente imagen: 

![16](https://user-images.githubusercontent.com/75114333/201411361-75eeafb3-1b84-4c10-bc77-808b1c0877b0.jpg)

Si se requiere modificar el código se utiliza nano, para ello se ejecuta el siguiente comando con el nombre del archivo que se quiere modificar ```nano act1_3```, en este caso se cambió el número de hilos como se puede ver a continuación: 

![17](https://user-images.githubusercontent.com/75114333/201412265-ffea9a92-9907-41b8-bd98-126a5ed3e51a.jpg)

Una vez que se efectuaron los cambios se teclea ```Ctrl + X```, luego ```Y``` para confirmar los cambios y por último ```Enter``` para confirmar que se guarde el archivo con el mismo nombre. Se vuelve a compilar y ejecutar para ver si se guardaron los cambios, ejemplo en la siguiente imagen: 

 
![18](https://user-images.githubusercontent.com/75114333/201812465-24b5feed-f106-4c09-a793-f4462469a09f.jpg)

Como se puede ver, ahora se visualizan 6 hilos cuando se ejecuta el código. Este proceso de modificar el código se repite para las siguientes actividades.

***

# RESULTADOS
A continuación, se hará la comparativa de los resultados de los códigos ejecutados en Máquina Virtual vs Mi PC. Para ello se hará una breve comparación de las características de ambas máquinas:

| Características | Máquina Virtual | Mi PC | Fer PC |
| --------------- | --------------- | ----- | ------ |
| Sistema Operativo | Linux: Ubuntu 18.04 LTS | Windows 11 Home | Windows 11 Home |
| Procesador | Intel(R) Xeon(R) CPU @ 2.20GHz |Intel(R) Core(TM) i7-7700HQ CPU @ 2.80GHz   2.81 GHz | AMD Ryzen 7 3700U with Radeon Vega Mobile Gfx 2.30 GHz |
| Núcleos | 2 | 8 | 4 |
| Memoria RAM | 4.00 Gb | 8.00 Gb | 8.00 Gb |
| Almacenamiento | 10 Gb | 1 Tb | 512 Gb |

**Nota:** La comparación con Fer PC sólo se harán en las Actividades 1.4 y 1.5.

Los códigos para las siguientes actividades se encuentran en el siguiente link: [Haz click aquí](https://github.com/anthonyibrail/Multiprocesadores)

## Actividad 1.3
En esta Actividad se compararán cómo trabajan ambas máquinas con los procesadores, se ejecutará el [código](https://github.com/anthonyibrail/Multiprocesadores/blob/main/Act%201.3/act1_3.c) con 3, 6, 9, 12, 15 y 18 threads. Para cada caso, se ejecutará el programa al menos 15 veces y se realizará una gráfica mostrando la forma en cada uno de los threads solicitados atiende el llamado de servicio. Para poder acceder a los threads se utiliza la librería de **OpenMP**.

Para mayor información de lo que trata la actividad puedas dar click [aquí](https://github.com/anthonyibrail/Multiprocesadores/wiki/Actividad-1.3).

Comportamiento de ambas máquinas con **3 threads**:

![image](https://user-images.githubusercontent.com/75114333/201821714-5f1a5fdd-b7eb-4480-9bf4-208bb1630d76.png)

Comportamiento de ambas máquinas con **6 threads**: 

![image](https://user-images.githubusercontent.com/75114333/201821733-096824d2-77bb-4c67-905d-965db25d39a7.png)

Comportamiento de ambas máquinas con **9 threads**: 

![image](https://user-images.githubusercontent.com/75114333/201821762-f752acf3-8bc4-4d60-845d-9257b4f586da.png)

Comportamiento de ambas máquinas con **12 threads**: 

![image](https://user-images.githubusercontent.com/75114333/201821792-0863e78c-c889-43d6-86e3-847d6f99262f.png)

Comportamiento de ambas máquinas con **15 threads**: 

![image](https://user-images.githubusercontent.com/75114333/201821813-4f6fc511-e724-4a2f-a7db-ba31144f4e23.png)

Comportamiento de ambas máquinas con **18 threads**: 

![image](https://user-images.githubusercontent.com/75114333/201821837-6dc43508-21f2-46ac-be0e-8d06b066f51e.png)

Cómo se puede observar en las gráficas, la Máquina virtual tiende a llamar los primeros 3 threads (0, 1 y 2) para la iniciación de la paralelización mientras que en Mi PC en la mayoría de las ejecuciones también empezaba con los primeros 3 threads pero por lo menos en 1 o 2 ejecuciones de 15 empezaba por un thread de los últimos o de en medio. Esta variación de las llamadas de los threads puede influir el Sistema Operativo, es decir, el más organizado o más consistente es el Sistema Operativo de Linux mientras que Windows llega a tomar un hilo aleatorio alto en algunas veces.

## Actividad 1.4
Usando el [código](https://github.com/anthonyibrail/Multiprocesadores/blob/main/Act%201.4/act1_4.c) del área bajo la curva, se determinará el número de threads óptimo para el cálculo de la solución con el mayor número de puntos que permita la arquitectura del procesador. Se mostrará una tabla y gráfica que permita observar cómo se determinó el resultado y la selección de número de threads en cada prueba. Para poder acceder a los threads se utiliza la librería de **OpenMP**, también se utilza ```#pragma omp parallel``` para la paralelización de la tarea mediante los threads obtenidos.

Para mayor información de lo que trata la actividad puedas dar click [aquí](https://github.com/anthonyibrail/Multiprocesadores/wiki/Actividad-1.4).

![image](https://user-images.githubusercontent.com/75114333/198921099-de03c5fd-be10-4741-9c9a-3a13ab5e553b.png)

Se fue probando desde 500 números de pasos hasta que el tipo de dato long aceptó alrededor de 2,000,000,000 de pasos y fue alrededor de 8.3s con un thread con lo que se empezó a aumentar los threads para ir disminuyendo el tiempo.

| Threads | Tiempo (segundos) Máquina Virtual | Tiempo (segundos) Mi PC | Tiempo (segundos) Fer PC | 
| :-----: | :-------------------------------: | :---------------------: | :----------------------: |
| 1 | 32.29 | 8.32 |
| 2 | 25.72 | 21.24 |
| 3 | 24.32 | 21.04 |
| 4 | 26.22 | 22.29 |
| 5 | 26.46 | 19.84 |
| 10 | 18.26 | 16.77 | 11.394 |
|20 | 19.07 | 10.96 | 8.564 |
| 50 | 16.77 | 6.34 | 5.337 |
| 75 | 16.39 | 5.47 | 4.155 |
| 100 | 16.57 | 5.1 | 4.014 |
| 125 | 16.44 | 4.64 | 3.787 |
| 150 | 16.52 | 4.81 | 3.944 |
| 175 | 16.63 | 4.09 | 4.004 |
| 200 | 16.45 | 4.54 | 4.167 |
| 225 | 16.6 | 4.23 |
| 250 | 16.64 | 4.25 |
| 275 | 16.46 | 3.93 |
| 300 | 16.58 | 4.1 | 

![image](https://user-images.githubusercontent.com/75114333/203232035-b178a679-2e82-409e-ab3b-f586551fcc5a.png)

**Nota:** Fer utilizó 2,500,000 números de pasos mientras que mi Mi PC y mi Máquina Virtual se utilizaron  2,000,000,000 de pasos.

Como se puede ver en la tabla e imagen, con pocos threads fue subiendo el tiempo pero se fue reduciendo y estabilizando el tiempo entre los 3.9 y 4.1 segundos cuando los threads eran entre los 275 y 300 por lo que trabajar entre este rango de hilos serían buenos para trabajar con Mi PC mientras que en la Máquina Virtual se puede ver casi el mismo comportamiento con Mi PC pero con mayor cantidad de tiempo, tomando en cuenta los datos se puede ver que sería bueno trabajar con 75 threads con la Máquina Virtual. Esta variación de tiempo con diferentes hilos puede ser por la velocidad del procesador o la cantidad de memoria RAM, es decir, en este caso es más rápido Mi PC en comparación de la Máquina Virtual. En cuanto a los tiempos de Fer son menores que ambas máquinas pero utiliza menos números de pasos por lo que se pueden modificar todavía los tiempos.

## Actividad 1.5
Los hilos o threads, en los sistemas operativos, son una secuencia de ejecuciones de tareas encadenadas muy pequeñas. Con ello, permite realizar varias tareas a la vez ya que comparten recursos como el espacio de memoria, etc.

Dicho lo anterior, se va a recurrir a los hilos con diferente destino de uso de recursos, en un código se usará la RAM, en otro el Disco Duro y éstos dos se compararán con la caché para medir tiempos y ver cuál sería el más tardado. Al igual que se verá si algunas operaciones matemáticas son más tardadas que otras.

Para mayor información de lo que trata la actividad puedas dar click [aquí](https://github.com/anthonyibrail/Multiprocesadores/wiki/Actividad-1.5).

Se utilizará 6 threads y un número de pasos de 100000 utilizando los siguientes [códigos](https://github.com/anthonyibrail/Multiprocesadores/tree/main/Act%201.5):

| Concepto | Máquina Virtual | Mi PC |
| -- | :--: | :--: |
| Threads | 6 | 6 |
| No. de pasos | 100000 | 100000 |

Para el [código](https://github.com/anthonyibrail/Multiprocesadores/blob/main/Act%201.5/act1_5_C.c) de caché se obtuvo el siguiente tiempo:
| Concepto | Máquina Virtual | Mi PC |
| -- | :--: | :--: |
| Tiempo (segundos) Caché | 0.001126 | 0.002 |

**1) Velocidad de lecto-escritura de la memoria RAM ([código](https://github.com/anthonyibrail/Multiprocesadores/blob/main/Act%201.5/act1_5_R.c)) de su equipo mediante threads en comparación con la caché:**

| Concepto | Máquina Virtual | Mi PC |
| -------- | :-------------: | :---: |
| Tiempo (segundos) RAM | 0.007472 | 0.012 |

**2) Velocidad de lecto-escritura del disco duro ([código](https://github.com/anthonyibrail/Multiprocesadores/blob/main/Act%201.5/act1_5_DD.c)) de su equipo mediante threads en comparación con la caché:**

| Concepto | Máquina Virtual | Mi PC |
| -------- | :-------------: | :---: |
| Tiempo (segundos) Disco duro | 0.318341 | 0.33 |

**3) La operación matemática (exponencial, potencia, trigonométrica, etc.) más lenta en comparación con la suma:**

Para esta sección se utilizó el [código](https://github.com/anthonyibrail/Multiprocesadores/blob/main/Act%201.5/act1_5_DD.c) que utiliza la lecto-escritura para comparar los tiempos de diferentes operaciones matemáticas que se pueden ver en la siguiente tabla.

| Función matemática | Máquina Virtual | Mi PC | Tiempo (segundos) Fer PC | 
| ------------------ | :-------------: | :---: | :----------------------: |
|Potencia^2 | 0.318341s | 0.330s | 0.327s |
|Exponencial | 0.309918s | 0.331s | 0.256s |
|Seno | 0.312136s | 0.315s | 0.223s |
|Coseno | 0.312169s | 0.327s | 0.196s |
|Tangente | 0.317564s | 0.325s |
|Arcoseno | 0.312642s | 0.321s |
|Arcocoseno | 0.232288s | 0.331s |
|Arcotangente | 0.314400s | 0.316s |
|Raíz Cuadrada | 0.220334s | 0.325s | 0.13 |

![image](https://user-images.githubusercontent.com/75114333/203234289-24c9b3cb-64a2-45ec-b185-17a748ba6831.png)

**Nota:** Fer trabajó con 2,500,000 y yo con 100,000 número de pasos, pero ambos con 6 threads.

Como se puede observar con en la tabla junto a la gráfica, la Máquina Virtual tuvo un mejor rendimiento que Mi PC y esto puede variar ya sea por la compilación del Sistema Operativo que puede ser lo más probable dado que Mi PC tiene mejores prestaciones en cuanto a procesador, núcleos y RAM. Mientras que la compu de Fer tuvo mejor rendimiento aún con mayor número de pasos ya que fue menor el tiempo de ejecución.

## Actividad 2.1
Usando  los siguientes [códigos e imágenes](https://github.com/anthonyibrail/Multiprocesadores/tree/main/Act%202.1), se procesarán dichas imágenes en formato ```.bmp``` para cambiar su color a escala de grises, rojo, azul y verde con formatos de pixelaje pequeños y grandes. Se utiliza la librería de **OpenMP**, también se utiliza ```#pragma omp parallel``` y ```#pragma omp sections``` para la paralelización de la tarea.


Para mayor información de lo que trata la actividad puedas dar click [aquí](https://github.com/anthonyibrail/Multiprocesadores/wiki/Actividad-2.1).

Los tiempos de ejecución para ambas máquinas son los siguientes:

| Imagen | Tamaño | Color | Máquina Virtual | Mi PC |
| ------ | :------: | ----- | :---------------: | :-----: |
| 1.bpm | 640x640 | Gris | 3.177158 | 32.141 |
| 1.bpm | 640x640 | Azul | 3.17766 | 32.387 |
| 1.bpm | 640x640 | Verde | 3.137564 | 32.412 |
| 1.bpm | 640x640 | Rojo | 3.150919 | 32.228 |
| 2.bpm | 1080x624 | Gris | 5.237860 | 37.096 |
| 2.bpm | 1080x624 | Azul | 5.234367 | 36.439 |
| 2.bpm | 1080x624 | Verde | 5.245602 | 36.612 |
| 2.bpm | 1080x624 | Rojo | 5.234277 | 37.115 |
| 3.bpm | 1920x1440 | Gris | 21.632123 | 173.611 |
| 3.bpm | 1920x1440 | Azul | 21.625113 | 175.093 |
| 3.bpm | 1920x1440 | Verde | 21.508829 | 173.014 |
| 3.bpm | 1920x1440 | Rojo | 21.560056 | 172.607 |
| 4.bpm | 3000x2076 | Gris | 74.504184 | 334.454 |
| 4.bpm | 3000x2076 | Azul | 74.521745 | 340.235 |
| 4.bpm | 3000x2076 | Verde | 98.732761 | 336.042 |
| 4.bpm | 3000x2076 | Rojo | 98.714229 | 332.102 |
| 5.bpm | 7087x4724 | Gris | 437.216303 | 2022.793 |
| 5.bpm | 7087x4724 | Azul | 430.45848 | 2064.259 |
| 5.bpm | 7087x4724 | Verde | 550.223827 | 2036.827 |
| 5.bpm | 7087x4724 | Rojo | 551.509813 | 2064.931 |

![image](https://user-images.githubusercontent.com/75114333/203181546-7f0682e3-57b6-429e-8867-6a98a48c3dad.png)

Los tiempos más largos fueron de las imágenes 4 y 5 dado que superaban los 3,000 px tanto de ancho y de alto, la que más se tardó fue la última foto ya que se llevó alrededor de los 34 minutos y el archivo original pesaba 95.7Mb, después de que se procesara la foto llegó a pesar 287Mb. En la siguiente imagen se puede ver la prueba de ello:

![image](https://user-images.githubusercontent.com/75114333/199866061-8bb5e1e9-1329-4281-adb7-a9fe15b91393.png)

Lo anterior fue en Mi PC, pero para la Máquina Virtual primero visualizaremos si se produjeron dichas imágenes, para ello en la terminal se ejecuta el siguiente comando ```ls``` para ver qué archivos se encuentran:

![image](https://user-images.githubusercontent.com/75114333/203182034-c7512df4-7c17-4e8d-9ee2-047ef540bab6.png)

Ya que se corroboró que las imágenes se crearon se procede a la descarga de archivos y se guarda en la carpeta de su conveniencia, para ello se le da click a ```DESCARGAR ARCHIVO``` que se encuentra aun lado de SUBIR ARCHIVO como se vio en la sección de primeros pasos de esta Wiki.

![image](https://user-images.githubusercontent.com/75114333/203182267-8839030e-b035-4de6-8b43-abf08c31fcc6.png)

Una vez que le demos click nos pide la ruta del archivo, en este caso como se encuentra en la raíz basta con colocar el nombre del archivo y dar click en Descargar:

![image](https://user-images.githubusercontent.com/75114333/203184014-65bd140f-e2c2-4b5e-85ab-89aac6a27049.png)

Te notificará cuando el archivo se haya descargado y primeramente se colocará en la carpeta de Descargas, de ahí en adelante puedes colocar el archivo donde desees:

![image](https://user-images.githubusercontent.com/75114333/203184386-9c5145ea-849e-4f9c-b225-1a5df80b0d73.png)

Se aconseja ir descargando un archivo en un archivo dado que da problemas de seguridad por descargar varios archivos al mismo tiempo, una vez descargados los archivos se puede ver que crearon las imágenes BMP de manera satisfactoria:

![image](https://user-images.githubusercontent.com/75114333/203209470-1ffb6f53-8a0a-467d-8a61-67280ef88334.png)

Como se puede observar en la tabla y gráfica previas el procesamiento de imágenes se ejecuta de manera más rápida en la Máquina Virtual y se nota un aumento de tiempo en ambas máquinas a partir de la imagen 3 que aumenta considerablemente su tamaño pero en la Máquina Virtual es ligero el cambio mientras que en Mi PC aumenta demasiado al igual que en la imagen 4 y 5. Una vez más la Máquina Virtual ejecutó de manera más rápido el código en comparación a Mi PC, y como se mencionó en la actividad anterior puede ser por el sistema operativo y cómo compila de código C a lenguaje máquina.

## Actividad 2.2
Finalmente, en esta actividad se realizará el proceso de la imagen bmp a escala de grises aplicando gradualmente un desenfoque y también se volteará la imagen aplicando el mismo efecto para llevar a cabo un GIF. 

Dicho lo anterior, primero se quitarán las fotos que estaban precargadas de la Actividad 2.1 para volver a cargar las fotos para esta Actividad 2.2, para eliminar archivos ejecutamos el siguiente comando ```rm fileName``` y confirmamos al ver la lista con ```ls```, también se aprovecha para subir el [código](https://github.com/anthonyibrail/Multiprocesadores/blob/main/Act%202.2/act2_2.c) de dicha Actividad, como se puede ver en la siguiente imagen:

![image](https://user-images.githubusercontent.com/75114333/203222402-d588ef57-a934-4572-9ac2-c4b9bd1c600b.png)

Para mayor información de lo que trata la actividad puedas dar click [aquí](https://github.com/anthonyibrail/Multiprocesadores/wiki/Actividad-2.2).

Los tiempos son los siguientes:

| Imagen | Máquina Virtual | Mi PC |
| ------ | :---------------: | :-----: |
| 1.bpm | 18.937520 | 4.787 |
| 2.bpm | 14.593880 | 3.714 |
| 3.bpm | 7.922069 | 2.152 |
| 4.bpm | 27.655816 | 7.031 |
| 5.bpm | 19.853129 | 5.108 |

![image](https://user-images.githubusercontent.com/75114333/203225946-7a6f8d51-793b-4c66-999c-c3b8376d3f78.png)

Para corroborar que se crearon las imágenes se vuelve a ejecutar ```ls``` para ver la lista:

![image](https://user-images.githubusercontent.com/75114333/203224652-49364f35-f828-4492-a633-ddea11fb3e85.png)

Ya que se tienen los archivos creados se proceden a su descarga para realizar los GIFS:

![image](https://user-images.githubusercontent.com/75114333/203228198-1f4b8dab-8b53-4a10-ba7d-854d90a049b1.png)

Los GIFS creados son los siguientes:

![1](https://user-images.githubusercontent.com/75114333/199834557-75ffd335-1474-4977-a19d-59fd0dc8f6f0.gif)

![2](https://user-images.githubusercontent.com/75114333/199834593-5f615ac5-a1fb-478a-ab84-c7db840e491c.gif)

![3](https://user-images.githubusercontent.com/75114333/199834619-c69928a7-58f6-4aca-8e77-16b504d0b11e.gif)

![4](https://user-images.githubusercontent.com/75114333/199834642-78685973-f94d-4de3-bab8-27f0df2f3e98.gif)

![5](https://user-images.githubusercontent.com/75114333/199834659-7d150620-8ee9-4ad4-b0a0-432acd953b20.gif)

En esta ocasión Mi PC fue más rápida para procesar las imágenes para aplicar el desenfoque, esta vez puede que haya influido la memoria RAM y los núcleos para la creación de más imágenes, dado que en la actividad anterior eran 4 imágenes creadas por cada BMP, en este caso fueron 19 y por ello puede por las mejoras en comparación a la Máquina Virtual haya sido más rápido Mi PC.

***

# CONCLUSIÓN
Gracias a la librería de **OpenMP** se pueden optimizar los algoritmos o códigos que utilizamos diariamente y que no nos damos cuenta que no aprovechamos todos los recursos de nuestro equipo de cómputo hasta que tomamos en cuenta los tiempos de ejecución, con ello, al paralelizar las tareas se notaba la reducción de tiempo al aprovechar de una mejor manera los recursos. Para la reducción de los tiempos no solamente basta con paralelizar ya que también influye la velocidad del procesador, el sistema operativo, el número de núcleos, el tipo de disco de almacenamiento y la memoria RAM, que son las variables de cada equipo de cómputo como se pudo observar. 

***
