Mini-Proyecto
Introducción:
Seguimos trabajando con lo que hemos estado viendo en clase, con lo de perros y gatos.
Realizaremos una veterinaria a través de un menú por consola que se le asignará una interfaz que tendrá las siguientes opciones:
1. Insertar mascota : (se debe ingresar el nombre de una mascota, con su edad, cantidad de patas, cantidad de vacunas, precio de la mascota, raza de la mascota, el país de origen, color del pelaje)
Claro que para esta opción es necesario crear una clase que le llamaremos Mascota.java 
![Insertar_mascota](https://user-images.githubusercontent.com/105499615/233212116-19574fd1-6990-462c-a3b1-a5e5b14875f7.png)

2. Actualizar mascota: Aquí se registrará si nuestro cliente desea cambiar información sobre su mascota ya sea el nombre, la edad, el total de vacunas y si desea agregar una nueva y cambiar el precio de la mascota.
![Actualizar](https://user-images.githubusercontent.com/105499615/232678006-68d3c0fc-04fe-46b8-9786-1973f60f4dc3.png)
3. Eliminar mascota : Esta opción es para eliminar toda la información sobre la mascota registrada en la base de datos de la  veterinaria y si la lista de mascotas se encuentra vacía, se le mostrará un mensaje por pantalla al usuario que le dirá "La lista está vacía. No puedes borrar más elementos."
![Delete mascota](https://user-images.githubusercontent.com/105499615/232677771-fe74c83b-18b0-4a02-8a8c-21ce726c1927.png)
4. Buscar Mascota: El usuario podrá buscar a su mascota en esta opción junto con los datos que nos ha proporcionado, y si no existe la mascota, saltará un mensaje diciendo "Al parecer esa mascota no esta aqui".
![Buscar](https://user-images.githubusercontent.com/105499615/232678615-43c65317-27cc-46a1-9410-25bcbe2504bf.png)
5. Listar todas las mascotas: Se mostrará en una lista todas las mascotas registradas en la veterinaria y si por alguna razón el usuario. Si por alguna razón el usuario en un inicio al abrir el programa le da click sobre la opción de "Lista de Mascotas" y no hay ninguna mascota en la base de datos, le saltará un mensaje diciendo "No hay mascotas en la veterinaria".
![Listar_Todas_Mascotas](https://user-images.githubusercontent.com/105499615/232668055-d9c593e1-e013-45fd-91fa-54315e31b78e.png)
6. Vacuna malota: lo que se hace aquí es crear una lista de vacunas en la cual recorrerá con el nombre de todas las mascotas hasta saber si la mascota posee la vacuna malota, si posee la "Vacuna Malota" saldrá un mensaje diciendo "La mascota (nombre mascota) tiene la vacuna malota" y si ninguna mascota tiene esta vacuna saldrá otro mensaje que dirá "Ninguna mascota tiene la vacuna malota".
![Vacuna Malota](https://user-images.githubusercontent.com/105499615/232674645-925923a2-9b72-4d21-9601-5c17561b90ac.png)
7. Mascotas más costosas: Aquí nos mostrará el top 5 de las mascotas más costosas. Suponga que n sea el numero de mascotas que hay en la veterinaria y si este es menor que 5 mostrará el top n de mascotas más costosas.
![Precio Mayor mascotas](https://user-images.githubusercontent.com/105499615/232675328-63285027-8c76-4fcd-b459-3f70a213ca1a.png)
8. Origen Mascotas: Es una lista la cual recorre la nacionalidad de las mascotas registradas, si la mascota nació en algún país de Latinoamérica saldrá por mensaje "Su mascota (Nombre mascota) esta dentro de latinoamerica" y si es el caso contrario sería "Su mascota (Nombre mascota) tiene origen fuera de latinoamerica"
![Origen Mascotas](https://user-images.githubusercontent.com/105499615/232676151-0507e8ed-c2cb-4921-81f5-0d29f45399ac.png)
9. Aplicar inyección: En esta opción el usuario podrá elegir que inyección ponerle a su mascota. Si la mascota ya tiene la vacuna mostrará un mensaje diciendo "Su mascota ya tiene esta inyeccion".
![Aplicarinyeccion](https://user-images.githubusercontent.com/105499615/232678977-c601226f-4ed2-4946-a564-cd9a98609914.png)


