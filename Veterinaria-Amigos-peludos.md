Mini-Proyecto
Introducción:
Seguimos trabajando con lo que hemos estado viendo en clase, con lo de perros y gatos.
Realizaremos una veterinaria a través de un menú por consola que se le asignará una interfaz que tendrá las siguientes opciones:
1. Insertar mascota : el usuario deberá ingresar por consola el nombre de la mascota, con su edad, cantidad de patas, el color de su pelaje, precio de la mascota, su raza y el país de origen y por último elegir si es un perro o gato y si elige "perro" le saldrá un mensaje que le dirá "Usted eligió perro" en caso de elegir al gato pues seria "Usted eligió gato". Claro que para esta opción es necesario crear una clase que le llamaremos Mascota.java. 

![Mascotain](https://user-images.githubusercontent.com/105499615/233219711-9c0de8da-3b30-4ec9-944b-e29dab3cbc03.png)
![Insertar](https://user-images.githubusercontent.com/105499615/233219721-8c46f03a-e8ef-4031-9fee-ed51ebb6817a.png)

2. Actualizar mascota: De primeras, aqui se verá si en la veterinaria hay mascotas registradas, si no hay mascotas registradas, saldrá por mensaje "No hay Mascotas en la Veterinaria" y como no hay mascotas para actualizar saldrá otro mensaje diciendo "No es posible Actualizar Mascota".
El usuario podrá elegir entre las siguientes opciones: 

a. Cambia el nombre de la mascota.

b. Cambiar la edad de la mascota.

c. Cambiar el total de vacunas y agregar una nueva.

d. Cambiar el precio de la mascota.

Dependiendo de que elija el usuario saldrán los siguientes mensajes:
 ----------------------------------------------------------------------------
e. "Nombre actual (nombre de la mascota) " --> "Ingrese el nuevo nombre de la mascota" --> "Nombre nuevo (el nombre elegido)".

f. "Cambiar edad" ---> "edad actual" --> "Ingrese la edad nueva de la mascota" --> "Edad nueva (edad nueva)".

g. "Ingrese el nombre de la vacuna" (a colocar) --> "Cantidad de vacunas actuales (muestra la cantidad que tiene la mascota)".

e. "Cambiar precio" --> "Precio anterior" --> "Ingrese el precio nuevo de su mascota" --> "Precio nuevo (precio elegido)".

Y si se intenta colocar el nombre de una mascota no registrada se mostrará el siguiente mensaje "Al parecer esa mascota no esta aqui".

![Actualizar](https://user-images.githubusercontent.com/105499615/233219600-e87173f1-6306-4ee3-86bd-76a1ef03f986.png)
![Mascotaliza](https://user-images.githubusercontent.com/105499615/233219610-7d43b1f3-cb6f-4579-833e-9ef233576b80.png)

3. Eliminar mascota : Esta opción es para eliminar toda la información sobre la mascota registrada en la base de datos de la  veterinaria y si la lista de mascotas se encuentra vacía, se le mostrará un mensaje por consola al usuario que le dirá "No hay Mascotas en la Veterinaria" y como no hay mascotas, saldrá otro mensaje diciendo "No es posible Eliminar Mascota".
En caso de que si existan mascotas en la veterinaria y el usuario desee borrar a una mascota se mostrará un mensaje diciendo "Mascota Eliminada" y "Se elimino mascota".

![Eliminar](https://user-images.githubusercontent.com/105499615/233228501-29639592-c7d3-46c5-94f4-471a817ce178.png)

4. Buscar Mascota: El usuario podrá buscar a su mascota en esta opción junto con los datos que nos ha proporcionado, y si no existe la mascota o no hay mascotas en la veterinaria , saltarán dos mensajes diciendo "No hay Mascotas en la Veterinaria" --- "No es posible Buscar Mascota".

En caso de que si se encuentren mascotas en la veterinaria le aparecerá la siguiente opción: "Ingrese el nombre de su mascota", una vez ingresado, se le mostrará al usuario los datos de la mascota con el nombre que escribió, y si el usuario digita el nombre de una mascota que no se encuentra en la veterinaria le aparecerá el siguiente mensaje:
"La mascota no existe en la veterinaria, ingresala."

![Actualizar](https://user-images.githubusercontent.com/105499615/233228338-109a2bd3-976a-4a96-9ab4-6ade7eb1e5fc.png)

5. Listar todas las mascotas: Se mostrará en una lista todas las mascotas registradas en la veterinaria y si por alguna razón el usuario elige la opción de "Listar todas las mascotas" y no hay ninguna mascota en la veterinaria , le saltarán dos mensajes diciendo "No hay mascotas en la veterinaria" -- "No es posible Alistar las Mascotas".

Pero si en la veterinaria hay mascotas, se abrirá una lista con los datos de cada una de las mascotas.

![Mascotas](https://user-images.githubusercontent.com/105499615/233229850-dece6946-8be5-49b3-a517-1152cfe86b1a.png)

6. Vacuna malota: lo que se hace aquí es crear una lista de vacunas en la cual recorrerá con el nombre de todas las mascotas hasta saber si la mascota posee la vacuna malota, si posee la "Vacuna Malota" saldrá un mensaje diciendo "La mascota (nombre mascota) tiene la vacuna malota" y si no hay mascotas con la vacuna o no hay mascotas registradas en la veterinaria pueden salir dos mensajes. 

"No hay Mascotas con Vacunas en la Veterinaria"

"No es posible Conocer que Mascota tiene la vacuna MALOTA"

![Vacuna](https://user-images.githubusercontent.com/105499615/233503130-16ecf1ca-ea96-4d98-b317-937dec1fde78.png)

7. Mascotas más costosas: Aquí nos mostrará el top 5 de las mascotas más costosas. Si no hay ninguna mascota registrada en la veterinaria, aparecerá un mensaje que dice "No hay Mascotas en la veterinaria".
Después de que los usuarios empiecen a registrar datos de sus mascotas, dependiendo del precio de la mascota, este se ira guardando hasta llegar a la cantidad de 5 mascotas con precio, una vez llegado a esta cifra, se evaluará cada una de las mascotas, y dependiendo de que precio sea el mayor pues ocupará el primer puesto.

"Mascota (puesto)"

"nombre mascota"

"precio mascota"

![Precio Mayor](https://user-images.githubusercontent.com/105499615/233503690-6454e742-66f7-40f5-886b-1f85aca90d18.png)

8. Origen Mascotas: Es una lista la cual recorre la nacionalidad de las mascotas registradas, si la mascota nació en algún país de Latinoamérica saldrá por mensaje "Su mascota (Nombre mascota) esta dentro de latinoamerica" y si es el caso contrario sería "Su mascota (Nombre mascota) tiene origen fuera de latinoamerica" y si el usuario digita el nombre de una mascota que no se encuentra registrada le saldrá lo siguiente:

"No es posible Conocer el origen de la Mascota".

Y si en un inicio el usuario selecciona esta opción y no hay ninguna mascota registrada en la veterinaria le mostrará este mensaje "No hay mascotas en la veterinaria".

![Pais](https://user-images.githubusercontent.com/105499615/233507323-3d5402d2-36cc-440b-8716-9051b90b6c77.png)

9. Aplicar inyección: Si en un inicio el usuario elige esta opción y no hay mascotas en la veterinaria le dirá "No hay mascotas en la veterinaria" y suponiendo que el usuario desea ponerle una vacuna a su mascota pero esta ya la tiene le mostrará "No es posible aplicar Vacuna mascota".

Se tienen 4 opciones para vacuna.
Se le mostrará al usuario por consola "Ingrese que vacuna desea inyectar:

-Malota

-Rabia

-Mejorcito

-Alivio2000

![Inyenccion](https://user-images.githubusercontent.com/105499615/233507918-84d0b350-57b1-4e3e-aa75-0cd29df4af61.png)

