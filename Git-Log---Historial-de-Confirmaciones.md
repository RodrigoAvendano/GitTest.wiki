## Git Log

Git Log es utilizado para ver e historial de confirmaciones de un proyecto. Su sintaxis básica es: 

> *git log*

Este comando mostrará un resultado como el siguiente:  

![image](https://user-images.githubusercontent.com/99101837/169911064-5c2fd0e3-0a4d-458d-9e35-41295630597b.png)

Estas confirmaciones se muestran en orden cronólogico inverso.

**Opciones:**
> -p : Muestra las diferencias introducidas en cada confirmación
>
> -*n* : Muestra un número "n" de entradas del historial  

***Ejemplo*** :
> git log -p -2

![image](https://user-images.githubusercontent.com/99101837/169911821-82c531f8-27c2-4b07-bc21-066b3ca60c21.png)

Se muestra la misma información, pero se añade tras cada entrada la diferencia que corresponde.

***

>git log --stat

Se utiliza para ver alguna estadística de cada confirmación

***Ejemplo*** :

![image](https://user-images.githubusercontent.com/99101837/169912977-2cf10fcb-e651-4c84-9185-a6cdd0b84b23.png)

***--stat*** imprime tras cada confirmación una lista de archivos modificados, indicando cuántos han sido modificados y cuántas líneas han sido añadidas y eliminadas para cada uno de ellos.

***

>--pretty

Modifica el formato de salida, cuenta con varios estilos disponibles.

- >oneline : Imprime cada confirmación en una única línea

![image](https://user-images.githubusercontent.com/99101837/169914756-b479d3af-2459-40cb-9342-b762bd9d20e9.png)

- >short : Imprime cada confirmación acompañada de su autor

![image](https://user-images.githubusercontent.com/99101837/169915165-057f4f1d-a589-4b5c-8892-53e39d391eb0.png)

- >full : Imprime cada confirmación acompañada de su autor y persona que realizo la confirmación

![image](https://user-images.githubusercontent.com/99101837/169915268-3ad065ac-6842-48ba-ad71-85ab41b531a4.png)

- >fuller: Agrega fechas

![image](https://user-images.githubusercontent.com/99101837/169915470-7a09ffd9-823b-410f-9f3f-f53a7873d088.png)

- >format: Permite especificar tu propio formato

| **Opción** | **Descripción de la salida** |
|:---:|:---:|
| **%H** | Hash de la confirmación |
| **%h** | Hash de la confirmación abreviada |
| **%T** | Hash del árbol |
| **%t** | Hash del árbol abreviado |
| **%P** | Hashes de las confirmaciones padre |
| **%p** | Hashes de las confirmaciones padre abreviadas |
| **%an** | Nombre del autor |
| **%ae** | E-mail del autor |
| **%ad** | Fecha de autoría (el formato respeta la opción --date) |
| **%ar** | Fecha de autoría, relativa |
| **%cn** | Nombre del confirmador |
| **%ce** | E-mail del confirmador |
| **%cd** | Fecha de confirmación |
| **%cd** | Fecha de confirmación, realtiva |
| **%s** | Asunto |

**Ejemplo**

![image](https://user-images.githubusercontent.com/99101837/169920128-91346be3-26d4-42b4-80a5-d5a9ea2c0bfe.png)

>--graph: Muestra un pequeño gráfico ASCII mostrando tu historial de ramificaciones y uniones

![image](https://user-images.githubusercontent.com/99101837/169920563-25f080e4-36da-4f11-8b21-03c8b3390efa.png)

>--name-only:Muestra la lista de archivos afectados

![image](https://user-images.githubusercontent.com/99101837/169921327-29998277-4e0a-4c74-aa5f-689ec77e075a.png)

>--name-status: Lista de archvios afectados, indicando además si fueron añadidos, modificados o eliminados

![image](https://user-images.githubusercontent.com/99101837/169921482-daf4b05f-ecbb-434c-aad8-490ec14a956f.png)

>--abbrev-commit: Muestra los primeros caracteres de la suma SHA-1, en vez de sus 40 caracteres que la compone

![image](https://user-images.githubusercontent.com/99101837/169921699-b940213a-a216-444a-93b7-f7e4e8ac2c8c.png)

>--relative-date: Muestra la fecha en formato relativo

![image](https://user-images.githubusercontent.com/99101837/169921820-df106e8b-bdcd-4fce-a514-a9cc7073833c.png)

## Limitar Salida del Historial - Filtrar Commits

Estas opciones pueden ayudarte a filtrar commits de acuerdo a las siguientes especificaciones:

| **Opción** | **Descripción** |
|:---:|:---:|
| **--since, --after** | Muestra aquellas confirmaciones hechas después de las fechas especificadas |
| **--until, --before** | Muestra aquellas confirmaciones hechas antes de las fechas especificadas |
| **--author** | Muestra aquellas confirmaciones hechas por el autor especificado |
| **--commiter** | Muestra aquellas confirmaciones hechas por el confirmador especificado |
| **-S** | Muestra aquellas confirmaciones que añaden o eliminen código que corresponda con la cadena especificada |

**Ejemplos**

>git log --since=6.days

![image](https://user-images.githubusercontent.com/99101837/170145893-9c1f871d-1f1d-4d53-ad51-07276d042cea.png)

>git log -S19th : Esto coincide con el contendio del archivo myname.txt

![image](https://user-images.githubusercontent.com/99101837/170146134-4b263e55-fc93-407c-893e-0098228d87c2.png)

>git log --pretty="%h - %s" --author=Rodrigo --since="2022-05-18" --before="2022-05-22"

![image](https://user-images.githubusercontent.com/99101837/170148584-30a891ec-b47e-4de3-aa89-82c13a7d3bd1.png)


Added commit's filterss





