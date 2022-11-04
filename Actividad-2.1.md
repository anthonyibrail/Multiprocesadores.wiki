# Introducción
Los hilos o threads, en los sistemas operativos, son una secuencia de ejecuciones de tareas encadenadas muy pequeñas. Con ello, permite realizar varias tareas a la vez ya que comparten recursos como el espacio de memoria, etc. 
En esta ocasión se recurre a los hilos, obtenidos con la librería de **OpenMP** para el procesamiento de imagen en formato bmp.

# Desarrollo
Primero se obtiene dos muestras de imágenes en formato bmp, las siguientes medidas son:
1.	Formato normal: 700x700 pixeles.
2.	Gran formato: más de 2,000 pixeles en ancho o alto.

Se utilizó el siguiente código para obtener las imágenes en escala de grises, rojo, azul y verde, y las siguientes imágenes de muestra para probar el código:

```C
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>

#define NUM_THREADS 20

void imageGray(char inputImageName[], char outputImageName[]);
void imageBlue(char inputImageName[], char outputImageName[]);
void imageGreen(char inputImageName[], char outputImageName[]);
void imageRed(char inputImageName[], char outputImageName[]);

int main()
{   
    #pragma omp parallel
    {
        #pragma omp sections
        {
            #pragma omp section
                imageGray("4.bmp", "imageGray_4.bmp");
            #pragma omp section
                imageBlue("4.bmp", "imageBlue_4.bmp");
            #pragma omp section
                imageGreen("4.bmp", "imageGreen_4.bmp");
            #pragma omp section
                imageRed("4.bmp", "imageRed_4.bmp");
        }
    }
    return 0;
}

void imageGray(char inputImageName[], char outputImageName[]){
    // Obtiene el número de threads
    omp_set_num_threads(NUM_THREADS);
    // Declare pointers for image & new image
    FILE *image, *outputImage, *lecturas;
    image = fopen(inputImageName,"rb");          //Imagen original a transformar
    outputImage = fopen(outputImageName,"wb");    //Imagen transformada
    long ancho;
    long alto;
    int nthreads;

    unsigned char r, g, b;               //Pixel

    // Read first 54 header's line and move img memory counter
    unsigned char xx[54];
    for(int i=0; i<54; i++){
        xx[i] = fgetc(image);
        fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
    }

    // Calculate the width & height of the original image    
    ancho = (long)xx[20]*65536 + (long)xx[19]*256 + (long)xx[18];
    alto = (long)xx[24]*65536 + (long)xx[23]*256 + (long)xx[22];
    long n = ancho * alto * 3;
    // printf("n %li\n", n);

    // Measure initial time (startTime)
	const double startTime = omp_get_wtime();

    // Convert original img to gray scale
    nthreads = omp_get_num_threads();
    #pragma omp parallel for      
        for (int i = 0; i < n; i++){
        //while(!feof(image)){                                        //Grises
            b = fgetc(image);
            g = fgetc(image);
            r = fgetc(image);
            
            // Create new pixel in gray scale
            unsigned char pixel = 0.21*r + 0.72*g + 0.07*b;
            fputc(pixel, outputImage);  //b
            fputc(pixel, outputImage);  //g
            fputc(pixel, outputImage);  //r
        }

    // Measure final time (endTime)
	const double endTime = omp_get_wtime();

	// Print how much time did it take
	printf("Tiempo imagen gris = %f\n", endTime-startTime);

    // Close original image
    fclose(image);
    // Close new image
    fclose(outputImage);
}

void imageBlue(char inputImageName[], char outputImageName[]){
    // Obtiene el número de threads
    omp_set_num_threads(NUM_THREADS);
    // Declare pointers for image & new image
    FILE *image, *outputImage, *lecturas;
    image = fopen(inputImageName,"rb");          //Imagen original a transformar
    outputImage = fopen(outputImageName,"wb");    //Imagen transformada
    long ancho;
    long alto;
    int nthreads;

    unsigned char r, g, b;               //Pixel

    // Read first 54 header's line and move img memory counter
    unsigned char xx[54];
    for(int i=0; i<54; i++){
        xx[i] = fgetc(image);
        fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
    }

    // Calculate the width & height of the original image    
    ancho = (long)xx[20]*65536 + (long)xx[19]*256 + (long)xx[18];
    alto = (long)xx[24]*65536 + (long)xx[23]*256 + (long)xx[22];
    long n = ancho * alto * 3;
    // printf("n %li\n", n);

    // Measure initial time (startTime)
	const double startTime = omp_get_wtime();

    // Convert original img to gray scale
    nthreads = omp_get_num_threads();
    #pragma omp parallel for      
        for (int i = 0; i < n; i++){
        //while(!feof(image)){                                        //Grises
            b = fgetc(image);
            g = fgetc(image);
            r = fgetc(image);
            
            // Create new pixel in gray scale
            unsigned char pixel = 0.21*r + 0.72*g + 0.07*b;
            fputc(b, outputImage);  //b
            fputc(0, outputImage);  //g
            fputc(0, outputImage);  //r
        }

    // Measure final time (endTime)
	const double endTime = omp_get_wtime();

	// Print how much time did it take
	printf("Tiempo imagen azul = %f\n", endTime-startTime);

    // Close original image
    fclose(image);
    // Close new image
    fclose(outputImage);
}

void imageGreen(char inputImageName[], char outputImageName[]){
    // Obtiene el número de threads
    omp_set_num_threads(NUM_THREADS);
    // Declare pointers for image & new image
    FILE *image, *outputImage, *lecturas;
    image = fopen(inputImageName,"rb");          //Imagen original a transformar
    outputImage = fopen(outputImageName,"wb");    //Imagen transformada
    long ancho;
    long alto;
    int nthreads;

    unsigned char r, g, b;               //Pixel

    // Read first 54 header's line and move img memory counter
    unsigned char xx[54];
    for(int i=0; i<54; i++){
        xx[i] = fgetc(image);
        fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
    }

    // Calculate the width & height of the original image    
    ancho = (long)xx[20]*65536 + (long)xx[19]*256 + (long)xx[18];
    alto = (long)xx[24]*65536 + (long)xx[23]*256 + (long)xx[22];
    long n = ancho * alto * 3;
    // printf("n %li\n", n);

    // Measure initial time (startTime)
	const double startTime = omp_get_wtime();

    // Convert original img to gray scale
    nthreads = omp_get_num_threads();
    #pragma omp parallel for      
        for (int i = 0; i < n; i++){
        //while(!feof(image)){                                        //Grises
            b = fgetc(image);
            g = fgetc(image);
            r = fgetc(image);
            
            // Create new pixel in gray scale
            unsigned char pixel = 0.21*r + 0.72*g + 0.07*b;
            fputc(0, outputImage);  //b
            fputc(g, outputImage);  //g
            fputc(0, outputImage);  //r
        }

    // Measure final time (endTime)
	const double endTime = omp_get_wtime();

	// Print how much time did it take
	printf("Tiempo imagen verde = %f\n", endTime-startTime);

    // Close original image
    fclose(image);
    // Close new image
    fclose(outputImage);
}

void imageRed(char inputImageName[], char outputImageName[]){
    // Obtiene el número de threads
    omp_set_num_threads(NUM_THREADS);
    // Declare pointers for image & new image
    FILE *image, *outputImage, *lecturas;
    image = fopen(inputImageName,"rb");          //Imagen original a transformar
    outputImage = fopen(outputImageName,"wb");    //Imagen transformada
    long ancho;
    long alto;
    int nthreads;

    unsigned char r, g, b;               //Pixel

    // Read first 54 header's line and move img memory counter
    unsigned char xx[54];
    for(int i=0; i<54; i++){
        xx[i] = fgetc(image);
        fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
    }

    // Calculate the width & height of the original image    
    ancho = (long)xx[20]*65536 + (long)xx[19]*256 + (long)xx[18];
    alto = (long)xx[24]*65536 + (long)xx[23]*256 + (long)xx[22];
    long n = ancho * alto * 3;
    // printf("n %li\n", n);

    // Measure initial time (startTime)
	const double startTime = omp_get_wtime();

    // Convert original img to gray scale
    nthreads = omp_get_num_threads();
    #pragma omp parallel for      
        for (int i = 0; i < n; i++){
        //while(!feof(image)){                                        //Grises
            b = fgetc(image);
            g = fgetc(image);
            r = fgetc(image);
            
            // Create new pixel in gray scale
            unsigned char pixel = 0.21*r + 0.72*g + 0.07*b;
            fputc(0, outputImage);  //b
            fputc(0, outputImage);  //g
            fputc(r, outputImage);  //r
        }

    // Measure final time (endTime)
	const double endTime = omp_get_wtime();

	// Print how much time did it take
	printf("Tiempo imagen rojo = %f\n", endTime-startTime);

    // Close original image
    fclose(image);
    // Close new image
    fclose(outputImage);
}
```

![image](https://user-images.githubusercontent.com/75114333/199860429-68284c83-350e-47a5-89c4-2458618af5de.png)

![image](https://user-images.githubusercontent.com/75114333/199860473-81b27355-ab46-4737-9276-3ac0b6be46c9.png)

![image](https://user-images.githubusercontent.com/75114333/199860532-4a6229cb-3a4a-490e-b102-c2b867f1f9d2.png)

![image](https://user-images.githubusercontent.com/75114333/199860603-5631483e-1aa0-4a9e-b243-1cbde1a3ab88.png)

![image](https://user-images.githubusercontent.com/75114333/199865474-1cc727ce-2f1f-4a0b-bbf1-b3b66f385a18.png)

# Resultados
Las imágenes de muestra quedaron de la siguiente manera:

![image](https://user-images.githubusercontent.com/75114333/199851832-bb1410ac-80f3-48ba-9926-cb1d35e79e72.png)

![image](https://user-images.githubusercontent.com/75114333/199852049-f55473a7-8a16-449b-bd45-10c2d94f3924.png)

![image](https://user-images.githubusercontent.com/75114333/199852188-122d01fc-bd1b-4a4d-9500-f4575e04891b.png)

![image](https://user-images.githubusercontent.com/75114333/199852331-8d32e7f7-aeaa-441d-bf7e-1b058a9b3fbe.png)

![image](https://user-images.githubusercontent.com/75114333/199865221-ffec4aef-047a-4554-aa86-a9e97f37544e.png)
_Estas últimas imágenes no se pudieron subir al repositorio dado que excedían los 25Mb que deja subir GitHub._

Estos fueron algunos de los tiempos en que se tardaron en procesar las imágenes para el cambio de color a escala de grises, azul, verde y rojo:

![Tiempos](https://user-images.githubusercontent.com/75114333/199865340-89ce6f78-23f0-439b-a69f-6d3c71bc4313.jpg)

Los tiempos más largos fueron de las imágenes 4 y 5 dado que superaban los 3,000 px tanto de ancho y de alto, la que más se tardó fue la última foto ya que se llevó alrededor de los 34 minutos y el archivo original pesaba 95.7Mb, después de que se procesara la foto llegó a pesar 287Mb. En la siguiente imagen se puede ver la prueba de ello:

![image](https://user-images.githubusercontent.com/75114333/199866061-8bb5e1e9-1329-4281-adb7-a9fe15b91393.png)


**Nota:** Las rotaciones ya no se pudieron lograr por lo que se utilizaría un editor para llevar a cabo esa tarea.

# Conclusiones
El procesamiento de imágenes es muy útil en el área del arte y entretenimiento, utilizar este tipo de métodos de paralelización disminuye el tiempo de ejecución de la tarea para la edición de las imágenes y esto puede reducir el tiempo de trabajo de los editores. Dicho lo anterior, se requiere conocer el tipo de formato que se utilizara de la imagen para tomar en cuenta cuánto será el tamaño del encabezado y de ahí en adelante el manejo de los pixeles para poder manipular las orientaciones y los tonos de color que se quieran editar.