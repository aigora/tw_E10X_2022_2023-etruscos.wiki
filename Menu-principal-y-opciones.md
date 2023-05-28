Como se indica en el diagrama de flujo, lo primero q se ve al iniciar el programa es el menú principal, donde el usuario veras las 3 opciones que puede elegir. Las opciones que aparecen son fecha, tipo de energía y año. A continuacion se detallará que hace cada opción.

# Menu principal

En la siguiente imagen se muestra lo que el usuario ve al ejecutar el programa.

![image](https://github.com/aigora/tw_E10X_2022_2023-etruscos/assets/79969759/48dde4f5-e205-42f1-92c7-6f68f38e9a5e)

# Opciones
### 1. Fecha

Esta opcion se iniciara cuando el usuario pulse el numero 1 en el teclado. Una vez iniciada aparecera en pantalla tres opciones: comparar dos fechas,
consumo total de un mes especifico y salir como se muestra en la imagen a continuacion.

![image](https://github.com/aigora/tw_E10X_2022_2023-etruscos/assets/79969759/14e9a86e-9186-472c-af55-c4a8f924cdc7)

#### 1.1. Comparar dos fechas
El programa al intriducir un 1 te imprime un menu con las fechas numeradas del 1 al 24 y te pide que elijas dos metiendo su numero correspondiente, despues te imprime por pantalla el consumo total de cada uno de los meses seleccionados. Esto lo hace mediante la funcion _"calcularConsumo(registros, fecha1 - 1, fecha2 - 1)"_
#### 1.2. Consumo total de un mes especifico
El programa al intriducir un 2 te imprime un menu con las fechas numeradas del 1 al 24 y te pide que elijas una introduciendo su numero correspondiente, despues te imprime por pantalla el consumo total del mese seleccionado. Esto lo hace mediante la funcion _"calcularConsumoTotal(registros, fechaSeleccionada)"_

Foto de la tabla de fechas que imprime el programa:

![image](https://github.com/aigora/tw_E10X_2022_2023-etruscos/assets/79969759/f86acfe4-b0e3-4393-9ccf-584373b335c4)


#### 1.3. Salir
Al elegir esta opción introduciendo un 3 por teclado, el programa vuelve al menú principal

### 2. Tipo de energía

Esta opcion se iniciara cuando el usuario pulse el numero 2 en el teclado. Una vez iniciada aparecera en pantalla todos los tipos de energía que se analizan como muestra la siguiente imagen 

![image](https://github.com/aigora/tw_E10X_2022_2023-etruscos/assets/79969759/48ed1d97-a0d5-43f7-b786-e673b9118580)

El usuario deberá introducir el número correspondiente a la energía que quiera analiza. Una vez elegida la energía accedera a un menú con las siguientes 6 opciones: mostrar datos, media mensual de gastos, comparar dos energías, mes y año de menor gasto, mes y año de mayor gasto y salir, como se muestra en la imagen a continuación.

![image](https://github.com/aigora/tw_E10X_2022_2023-etruscos/assets/79969759/98bb7e66-e664-49d8-977b-76916973a017)


#### 2.1.-Mostrar datos
Tras haber elegido una energia, al introducir un 3 por teclado, el programa imprimira los datos de energía gastada en cada mes en los años 2021 y 2022. Lo hará ejecutando la función _"mostrar_datos_numericos(nombre_archivo, opcion_energia)"_
#### 2.2.-Media mensual de gastos
Tras haber elegido una energia, al introducir un 1 por teclado, el programa imprimirá le media mensual gastada de ese tipo de energía. Lo hará ejecutando la función _"media_mensual(opcion_energia, registros)"_
#### 2.3.-Comparar dos energias
Tras haber elegido una energia, al introducir un 3 por teclado, el programa te preguntará con que otra energia de la lista quieres comparar la elegida y te pedira que introduzcas su número correpondiente. Una vez introducido te imprimira en la consola los GWh consumidos por cada energía elegida. Para llevar a cabo esta acción el programa utiliza la función _"comparar_energias(opcion_energia, registros)"_
#### 2.4.-Mes y año de menor gasto
Tras haber elegido una energia, al introducir un 4 por teclado, el programa imprimira en pantalla el mes con menor gasto e imprimira tambien el gasto asociado. Para ello utiliza una funcion denominada _"mes_min(opcion_energia,registros)"_
#### 2.5.-Mes y año de mayor gasto
Tras haber elegido una energia, al introducir un 5 por teclado, el programa imprimira en pantalla el mes con mayor gasto e imprimira tambien el gasto asociado. Para ello utiliza una funcion denominada _"mes_max(opcion_energia,registros)"_ 
#### 2.6.-Salir
Al elegir esta opción introduciendo un 6 por teclado, el programa vuelve al menú principal

### 3. Año
Esta opcion se iniciara cuando el usuario pulse el numero 3 en el teclado. Una vez iniciada aparecera en pantalla un menú con las siguientes 8 opciones: ordenar los meses en funcion de cuando se gasta mas, energias ordenadas de mayor a menor en funcion del gasto en el año 2021, media de gastos del año 2021, mes con mayor consumo en el año 2021, energias ordenadas de mayor a menor en funcion del gasto en el año 2022, media de gastos del año 2022, mes con mayor consumo en el año 2022 y salir. Se muestra en la siguiente imagen como se ve en pantalla.

![image](https://github.com/aigora/tw_E10X_2022_2023-etruscos/assets/79969759/833d1e24-1b05-4dc1-a4d0-122622e7ac61)

#### 3.1.-Ordenar los meses en función de cuando se gasta mas
Al introducir un 1 por teclado, el programa ejecuta la función _"mostrar_meses("generacion_por_tecnologias_21_22_puntos_simplificado.csv")"_ y muestra por pantalla ordenados de mayor a menor por gasto energético, los meses de los años 2021 y 2022 con su respectivo gasto total al lado.
#### 3.2.-Energias ordenadas de mayor a menor en función del gasto en el año 2021
Al introducir un 2 por teclado, el programa ejecuta la función _"Energiaconsumida2021(nombre_archivo)"_ que muestra por pantalla en un orden descendiente de mayor a menor, que energías han sido mas utilizadas en el año 2021
#### 3.3.-Media de gastos del año 2021
Al introducir un 3 por teclado, el programa ejecuta la función _"calcularMediaGasto2021()"_ que calcula cual ha sido la media de gasto de energía del 2021
#### 3.4.-Mes con mayor consumo en el año 2021
Al introducir un 4 por teclado, el programa ejecuta la función _"MesConMayorConsumo2021()"_ que calcula en que mes de 2021 ha habido un mayor consumo de energía
#### 3.5.-Energias ordenadas de mayor a menor en función del gasto en el año 2022
Al introducir un 5 por teclado, el programa ejecuta la función _"Energiaconsumida2022(nombre_archivo)"_ que muestra por pantalla en un orden descendiente de mayor a menor, que energías han sido mas utilizadas en el año 2022
#### 3.6.-Media de gastos del año 2022
Al introducir un 6 por teclado, el programa ejecuta la función _"calcularMediaGasto2022()"_ que calcula cual ha sido la media de gasto de energía del 2022
#### 3.7.-Mes con mayor consumo en el año 2022
Al introducir un 7 por teclado, el programa ejecuta la función _"MesConMayorConsumo2022()"_ que calcula en que mes de 2022 ha habido un mayor consumo de energía 
#### 3.8.-Salir
Al elegir esta opción introduciendo un 8 por teclado, el programa vuelve al menú principal
 





