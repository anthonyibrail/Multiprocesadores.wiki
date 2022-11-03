# Introducción
Los hilos o threads, en los sistemas operativos, son una secuencia de ejecuciones de tareas encadenadas muy pequeñas. Con ello, permite realizar varias tareas a la vez ya que comparten recursos como el espacio de memoria, etc. 
Dicho lo anterior, se va a recurrir a los hilos con diferente destino de uso de recursos, en un código se usará la RAM, en otro el Disco Duro y éstos dos se compararán con la caché para medir tiempos y ver cuál sería el más tardado. Al igual que se verá si algunas operaciones matemáticas son más tardadas que otras.

# Desarrollo
Se utilizará 6 threads y un número de pasos de 100000. Para poder acceder a los threads se utiliza la librería de **OpenMP**, también se utilza ```#pragma omp parallel``` y ```#pragma omp sections``` para la paralelización de la tarea mediante los threads obtenidos.

Para el código de caché se obtuvo el siguiente tiempo:

* Tomó: 0.012 segundos

El código es el siguiente:
```C
/*CACHÉ*/
#include <stdio.h>
#include <omp.h>
static long num_pasos= 1000000000;
double paso; 
#define NUM_THREADS 6
void main(){
    int i, nthreads;
    double pi, sum [NUM_THREADS], t1, t2, tiempo;
    paso = 1.0/num_pasos,
    omp_set_num_threads(NUM_THREADS);
    const double startTime = omp_get_wtime();
    t1 = omp_get_wtime();
    #pragma omp parallel
    {
        int i, id, nthrds;
        double x;
        id = omp_get_thread_num();
        nthrds = omp_get_num_threads();
        if (id==0) nthreads = nthrds;

        for (i=id, sum[id]=0.0; i<num_pasos; i=i+nthrds){
            x=(i+0.5)*paso;
            sum[id]+=4.0/(1.0+x*x);
        }
    }

    for (i=0, pi=0.0;i<nthreads;i++){
        pi+=sum[i]*paso;
    }
    
    t2 = omp_get_wtime();
    tiempo =t2-t1;
    printf("pi = (%lf)\n", pi);
    printf("tomo (%lf) segundos \n", tiempo);
}
```
1) Velocidad de lecto-escritura de la memoria RAM de su equipo mediante threads en comparación con la cache
* Tomó: 0.014 segundos
* Diferencia de: 0.002 segundos

El código es el siguiente:
```C
/*RAM*/
#include <stdio.h>
#include <omp.h>
#include <math.h>
FILE *fptr;

#define NUM_THREADS 6

int main()
{
int N = 6000000;
fptr=fopen("Euler_n_02.txt","w");
printf("Numero de pasos:%d \n", N);
fprintf(fptr, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
    double h,t[N],w[N],ab;
    int thrd[N];
    double w0=0.5,a=0,b=2;
    double t1, t2, tiempo;
    int i;
   // fprintf(fptr, "%f\t %f\n", a, w);
   omp_set_num_threads(NUM_THREADS);
    t1 = omp_get_wtime();
    #pragma omp parallel
    { // inicia pragma    
    h=(b-a)/N;
    w[0] = w0;
    t[0] = a;
    for(i=0;i<N;i++){
        thrd[i] = omp_get_thread_num();
        t[i]=a+(h*i);
        w[i]=w[i-1]+h*(1+t[i-1]*t[i-1]-w[i-1]);
       }
    }// end pragma
    t2 = omp_get_wtime();
        tiempo =t2-t1;
  
    for(i=0;i<N;i++){
        fprintf(fptr, "%f\t %lf\t thread: %d\n", t[i], w[i], thrd[i]);
    }
    printf("tomo (%lf) segundos \n", tiempo);
fclose(fptr);
}
```
2) Velocidad de lecto-escritura del disco duro de su equipo mediante threads en comparación con la cache
* Tomó: 0.014 segundos
* Comparación: 0.002 segundos

El código es el siguiente:
```C
#include <stdio.h>
#include <omp.h>
#include <math.h>
#define NUM_THREADS 6

   FILE *fptr;
   FILE *fptr1;
   FILE *fptr2;
   FILE *fptr3;
   FILE *fptr4;
   FILE *fptr5;
void iteracion(int N,FILE *x);

int main()
{  omp_set_num_threads(NUM_THREADS);

   fptr=fopen("Euler_n_0.txt","w");
   fptr1=fopen("Euler_n_1.txt","w");
   fptr2=fopen("Euler_n_2.txt","w");
   fptr3=fopen("Euler_n_3.txt","w");
   fptr4=fopen("Euler_n_4.txt","w");
   fptr5=fopen("Euler_n_5.txt","w");
   
   const double startTime = omp_get_wtime();

   #pragma omp parallel
{
     #pragma omp sections
    {
       #pragma omp section
         (void)iteracion(100000,fptr);//20//2000900
       #pragma omp section
         (void)iteracion(100000,fptr1);//200//2000400
       #pragma omp section
         (void)iteracion(100000,fptr2);//2000//2000700
       #pragma omp section
         (void)iteracion(100000,fptr3);//20000//2000800
       #pragma omp section
         (void)iteracion(100000,fptr4);//200000//2000500
       #pragma omp section
         (void)iteracion(100000,fptr5);//2000000//2000100
   }
}
   const double endTime = omp_get_wtime();
   printf("tomo (%lf) segundos\n", (endTime - startTime));

   fclose(fptr);
   fclose(fptr1);
   fclose(fptr2);
   fclose(fptr3);
   fclose(fptr4);
   fclose(fptr5);
   return (0);}
void iteracion(int N, FILE *x)
{
	  printf("Numero de pasos:%d Atendido por thread:%d\n", N,omp_get_thread_num());
	  fprintf(x, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
        double h,t,w,ab;
        double w0=0.5,a=0,b=2;
        int i;
        w=w0;
        fprintf(x, "%f\t %f\n", a, w);
        for(i=0;i<N;i++){
            h=(b-a)/N;
            t=a+(h*i);
            ab=t*t;
            w=w+h*(1+sqrt(t-w));
            fprintf(x, "%f\t %f \t numero de thread:%d\n", t+h, w,omp_get_thread_num());
        } 
}
```
3) La operación matemática (exponencial, potencia, trigonométrica, etc.) más lenta en comparación con la suma.

Para esta sección se utilizó el código que utiliza la lecto-escritura para comparar los tiempos de diferentes operaciones matemáticas que se pueden ver en la siguiente tabla:

```C
#include <stdio.h>
#include <omp.h>
#include <math.h>
#define NUM_THREADS 6

   FILE *fptr;
   FILE *fptr1;
   FILE *fptr2;
   FILE *fptr3;
   FILE *fptr4;
   FILE *fptr5;
void iteracion(int N,FILE *x);

int main()
{  omp_set_num_threads(NUM_THREADS);

   fptr=fopen("Euler_n_0.txt","w");
   fptr1=fopen("Euler_n_1.txt","w");
   fptr2=fopen("Euler_n_2.txt","w");
   fptr3=fopen("Euler_n_3.txt","w");
   fptr4=fopen("Euler_n_4.txt","w");
   fptr5=fopen("Euler_n_5.txt","w");
   
   const double startTime = omp_get_wtime();

   #pragma omp parallel
{
     #pragma omp sections
    {
       #pragma omp section
         (void)iteracion(100000,fptr);//20//2000900
       #pragma omp section
         (void)iteracion(100000,fptr1);//200//2000400
       #pragma omp section
         (void)iteracion(100000,fptr2);//2000//2000700
       #pragma omp section
         (void)iteracion(100000,fptr3);//20000//2000800
       #pragma omp section
         (void)iteracion(100000,fptr4);//200000//2000500
       #pragma omp section
         (void)iteracion(100000,fptr5);//2000000//2000100
   }
}
   const double endTime = omp_get_wtime();
   printf("tomo (%lf) segundos\n", (endTime - startTime));

   fclose(fptr);
   fclose(fptr1);
   fclose(fptr2);
   fclose(fptr3);
   fclose(fptr4);
   fclose(fptr5);
   return (0);}
void iteracion(int N, FILE *x)
{
	  printf("Numero de pasos:%d Atendido por thread:%d\n", N,omp_get_thread_num());
	  fprintf(x, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
        double h,t,w,ab;
        double w0=0.5,a=0,b=2;
        int i;
        w=w0;
        fprintf(x, "%f\t %f\n", a, w);
        for(i=0;i<N;i++){
            h=(b-a)/N;
            t=a+(h*i);
            ab=t*t;
            w=w+h*(1+sqrt(t-w)); /*Aquí se modifica la función matemática sustituyendo el sqrt por alguna otra*/
            fprintf(x, "%f\t %f \t numero de thread:%d\n", t+h, w,omp_get_thread_num());
        } 
}
```

![image](https://user-images.githubusercontent.com/75114333/198921552-d1f28e32-3802-4bc2-803e-7a7d01f4e459.png)

Tabla 1.  Operaciones matemáticas y sus tiempos de ejecución.

![image](https://user-images.githubusercontent.com/75114333/198921856-216b9742-710b-4b0e-a25b-64578990934c.png)

Gráfica 1. Operaciones matemáticas vs tiempo(s)

# Resultados
Como se puede observar, la operación matemática que tomó más tiempo en ejecutarse fue la raíz cuadrada, y los que menos tiempo se hicieron, y que sus tiempos fueron muy parecidos, son la potencia, el seno y el arcotangente. Aunque la suma usando los recursos de la memoria caché sigue siendo más rápido que las demás operaciones.

# Conclusiones
Con la obtención de los tiempos de cada sección, se puede observar que las operaciones en la que los recursos ocupa la memoria caché fueron más rápidos en comparación a la memoria RAM y al Disco Duro. Dado que la memoria caché se obtienen los datos de una manera más rápida dado a que están más cerca del procesador y porque son más pequeños en contraste a la RAM y Disco Duro que están más alejados del procesador y son más grandes que el caché.
