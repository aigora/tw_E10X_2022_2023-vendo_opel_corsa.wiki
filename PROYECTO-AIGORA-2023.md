# PROYECTO AIGORA
Bienvenido/a a la wiki de nuestro trabajo, en este trabajo vamos a realizar un proyecto que analizara los datos de un fichero/archivo .csv que es la generación mensual por cada tipo de energía en España para trabajar con ellos, ya sea haciendo cálculos estadísticos, ordenación de valores, introducción de nuevos números...


Esta imagen corresponde al principio del programa, donde hay una breve introducción y un menú en el que puedes elegir lo que quieres realizar.![imagen del menu](https://github.com/aigora/tw_E10X_2022_2023-vendo_opel_corsa/blob/master/images/imagen_del_menu.png)Este menu se ha hecho con una funcion del tipo void de esta forma:
```
void menu(void)
{
    printf("1 - Cálculos Estadísticos\n");
    printf("2 - Carga de Nuevos Datos\n");
    printf("3 - Búsqueda/ordenar valores\n");
    printf("4 - Numero de líneas del fichero\n");
}
```
Al seleccionar la primera opción, 'Cálculos estadísticos', nos llevara a otro menú que nos dará otras opciones:
![Menu estadistica](https://github.com/aigora/tw_E10X_2022_2023-vendo_opel_corsa/blob/master/images/menu_estadistica.png) En este segundo menu nos da tres opciones puramente estadísticas, este menú esta codificado con un switch case que nos permite dividir cada resultado por mes y año.
```
case '1':
    for (i=0; i<24; i++)
    {
        maximo(datos[i].energia, cantidad_De_energias, &valor_maximo[i]);
        printf("En la fecha %i/%i el valor de energia maxima era %f.\n",
        test.mes[i], test.year[i], valor_maximo[i]);
    }
    system("pause");
    break;
```
Este es un ejemplo de como es el caso 1 que es el de los valores máximos, el del mínimo y el de la media con similares pero con una función diferente.


Ejemplo de la función máximo:
```
void maximo(double vector[], int n, double *max)
{
    *max=vector[0];
    int i;
    for (i=0; i<n; i++)
    {
        if(vector[i] > *max)
        {
            *max = vector[i];
        }
    }
} 
```