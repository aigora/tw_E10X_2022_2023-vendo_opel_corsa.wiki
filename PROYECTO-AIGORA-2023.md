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
## Al seleccionar la primera opción, 'Cálculos estadísticos' 
Nos llevara a otro menú que nos dará otras opciones:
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

## Al seleccionar la opción número 2,'Carga de nuevos datos'
Saldrá otro menú mas grande con cada tipo de energía, enumeradas del 0 al 16 que al seleccionar una de ellas nos saldrá otro menú más con distintas opciones:![carbon_carga](https://github.com/aigora/tw_E10X_2022_2023-vendo_opel_corsa/blob/master/images/imagen_carga_de_nuevos_datos_carbon.png)

Este menú nos permite cambiar cada dato por mes y año pulsando su respectivo número:
![carbon dato nuevo](https://github.com/aigora/tw_E10X_2022_2023-vendo_opel_corsa/blob/master/images/cambio_dato_carbon.png)

En este ejemplo anterior he cambiado el dato de mayo de 2021 de generación de energía del carbón por 34,67.Todo este codigo esta estructurado como otro switch case en el que dependiendo del valor de dos variables llamadas cambio1 y cambio2 cambiara el valor de las componentes del vector `datos[cambio1].energia[cambio2]`
```
case '2':
    printf("Has seleccionado el modo para cargar datos\n");
    printf("Selecione la energia: \n");
    menu_energias();
                
    do
    {
        scanf("%i", &cambio1);
    } while (cambio1>16);

    for (i=0; i<24; i++)
    {
        printf("Pulsa %i si quiere cambiar un dato de la fecha %i/%i\n ", i,
        test.mes[i], test.year[i]);
    }

    printf("\n");

    do 
    {
    scanf("%i", &cambio2);
    } while (cambio2>23);

    printf("Escriba el numero que quieras poner:\n");
    scanf("%lf", &datos[cambio2].energia[cambio1]);
    system("pause");
    break;
```

## Al seleccionar la opción número 3,'Búsqueda/ordenar valores'
El programa nos ofrecerá dos opciones 'Buscar valores' o 'Ordenar valores':
### Buscar valores
Al elegir la opción numero 1 nos saldrá otro menú con todas las energías para que elijas de cual quieres encontrar un valor:
![buscar valores menu](https://github.com/aigora/tw_E10X_2022_2023-vendo_opel_corsa/blob/master/images/menu_buscar_valores.png)

En este ejemplo hemos elegido la energía solar fotovoltaica, tras eso nos pide que elijamos el mes y año de dicho valor que queremos encontrar, después de seleccionarlo nos devolverá el valor buscado:
![solar valor](https://github.com/aigora/tw_E10X_2022_2023-vendo_opel_corsa/blob/master/images/buscar_valor_solar.png)

### Ordenar valores
Al elegir la opción número 2, el programa nos dará a elegir entre dos opciones, 'de mayor a menor' o 'de menor a mayor', seleccionando una de ellas nos pedirá que seleccionemos una energía y nos devolverá los datos ordenados de la forma en que se la hayamos pedido:
![ordenacion](https://github.com/aigora/tw_E10X_2022_2023-vendo_opel_corsa/blob/master/images/ordenacion_valores_motor_diesel.png)

El código de la función que ordena de menor a mayor es el siguiente:
```
void ordena_menor(double v[], int n)
{
    int i, j;
    float mayor;
    for (i=0; i<n; i++)
    {
        for (j=0; j<i; j++)
        {
            if(v[j]>v[i])
            {
                mayor=v[j];
                v[j]=v[i];
                v[i]=mayor;
            }
        }
    }
}
```