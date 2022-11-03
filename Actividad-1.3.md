# Introducción
En los primeros años de las computadoras sólo se tenía un procesador, actualmente la mayoría de las computadoras tienen más de un núcleo para poder satisfacer las necesidades del usuario al realizar diversas tareas al mismo tiempo, esto se le llama paralelismo.

# Desarrollo
Para saber cómo nuestra computadora personal trabaja con los procesadores, se ejecutará el código de muestra Fig. 1.1 con 3, 6, 9, 12, 15 y 18 threads. Para cada caso, se ejecutará el programa al menos 15 veces y se realizará una gráfica mostrando la forma en cada uno de los threads solicitados atiende el llamado de servicio. Para poder acceder a los threads se utiliza la librería de **OpenMP.**

Código en lenguaje C para comprobar el llamado de servicio a los procesadores:

```C
#include <stdio.h>
#include <omp.h>
#define NUM_THREADS 3 //Probar con 3, 6, 9, 12, 15 y 18 threads.

int main()
{
        omp_set_num_threads(NUM_THREADS);
#pragma omp parallel
    {
        int ID = omp_get_thread_num();
        printf("\nProcesadores(%d) ", ID);
        printf("Multiples(%d) ", ID);
        printf("en accion(%d) ", ID);
    }
}
```

# Resultados
A continuación, se muestran las gráficas con 3, 6, 9, 12, 15 y 18 threads después de correr el código 15 veces:

![image](https://user-images.githubusercontent.com/75114333/198919369-d82fef18-d5db-4554-96cf-53f59c685904.png)

![image](https://user-images.githubusercontent.com/75114333/198919385-0702fea7-4634-4692-829c-2500d0a71224.png)

![image](https://user-images.githubusercontent.com/75114333/198919396-c988ac39-3ba5-441c-8fef-8d5e7be4b0a7.png)

![image](https://user-images.githubusercontent.com/75114333/198919412-de457e96-04ef-4de5-86fc-8a325b4af0ca.png)

![image](https://user-images.githubusercontent.com/75114333/198919423-047de7c9-6f91-4c48-a37a-d7aa9ad20176.png)

![image](https://user-images.githubusercontent.com/75114333/198919456-4a72ebd1-6952-4045-a052-1de3ccacf113.png)

# Conclusiones
Como se pueden observar en las gráficas, los procesadores que se llegan a liberar o atender el llamado de servicio primero son los primeros procesadores, en ocasiones y de manera poco probable, los procesadores intermedios llegan a atender el llamado, pero regularmente lo hacen los primeros procesadores. Dicho de otra forma, entre menos hilos sean siempre parecerá que son los mismos procesadores que atienden el llamado, pero mientras se van aumentando se nota que se llegan a desocupar primero los procesadores iniciales.
