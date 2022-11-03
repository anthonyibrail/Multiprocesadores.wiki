# Introducción
Los hilos o threads son una característica que permite a una aplicación realizar varias tareas a la vez, por lo que es muy útil cuando se anda trabajando con diversas tareas y el procesamiento de ellas sea lo más rápido posible.

# Desarrollo
Usando el programa del área bajo la curva, se determinará el número de threads óptimo para el cálculo de la solución con el mayor número de puntos que permita la arquitectura del procesador. Se mostrará una gráfica que permita observar cómo se determinó el resultado y la selección de número de threads en cada prueba. Para poder acceder a los threads se utiliza la librería de **OpenMP**, también se utilza ```#pragma omp parallel``` para la paralelización de la tarea mediante los threads obtenidos.

Código en lenguaje C que realiza el área bajo la curva:
```C
#include <stdio.h>
#include <math.h>
#include <omp.h>
static long num_pasos = 2000000000; // (2,000,000,000) Definimos número de pasos.
double paso;
#define NUM_THREADS 275

void main() 
{
    int i, nthreads;
    double pi, sum[NUM_THREADS], t1, t2, tiempo; // Definimos constantes.
    paso = 1.0 / num_pasos; // Definimos el paso a evaluar.

    omp_set_num_threads(NUM_THREADS);

    const double startTime = omp_get_wtime();
    t1 = omp_get_wtime();

    #pragma omp parallel
    {
        int i, id, nthrds;
        double x;
        
        id = omp_get_thread_num();
        // Capturar la etiqueta del thread que está entrando en esa sección del código
        nthrds = omp_get_num_threads();

        if (id == 0) nthreads = nthrds;

        for (i=id, sum[id]=0.0 ; i < num_pasos; i=i+nthrds)
        {
            x = (i + 0.5) * paso; // Definimos el punto a evalar en función.
            sum[id] += 4.0 / (1.0 + x*x);
        }
        printf("ID Thread [%d]  |  Value [%f]\n", id, sum[id]);
    }

    for (i=0, pi = 0.0; i < nthreads; i++)
    {
        pi += sum[i]*paso;
    }

    t2 = omp_get_wtime();
    tiempo = t2 - t1;
    
    printf("NUM_THREADS = (%d)\n", NUM_THREADS);
    printf("num pasos = (%d)\n", num_pasos);
    printf("pi = (%lf)\n", pi);
    printf("tomo (%lf) segundos\n", tiempo);
}
```

![image](https://user-images.githubusercontent.com/75114333/198921099-de03c5fd-be10-4741-9c9a-3a13ab5e553b.png)

Se fue probando desde 500 números de pasos hasta que el tipo de dato _long_ aceptó alrededor de 2,000,000,000 de pasos y fue alrededor de 8.3s con un thread con lo que se empezó a aumentar los threads para ir disminuyendo el tiempo.

# Resultados

![image](https://user-images.githubusercontent.com/75114333/198920804-391a3c4d-07b5-436a-97ad-2ec5ab5e8596.png)     ![image](https://user-images.githubusercontent.com/75114333/198920605-081614b7-d3f0-46a0-96df-03e14f11bcf2.png)

Como se puede observar en la gráfica y en la tabla en los primeros 5 threads el tiempo subió, pero conforme se fueron subiendo los threads se fue estabilizando el tiempo alrededor de los 3.9 y 4.1 segundos.

# Conclusiones
Como se puede ver en la imagen, con pocos threads fue subiendo el tiempo pero se fue reduciendo y estabilizando el tiempo entre los 3.9 y 4.1 segundos cuando los threads eran entre los 275 y 300 por lo que trabajar entre este rango de hilos serían buenos para trabajar con esta computadora.
