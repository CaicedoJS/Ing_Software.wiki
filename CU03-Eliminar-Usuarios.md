# Eliminar Usuarios
| Campo| Información|
|---|---|
| Autor| Sebastian Caicedo - 27/09/2022|
| Nombre| Eliminar Usuarios|
| Descripción| Eliminar usuarios en el sistema|
| Datos Entrada| Cédula, Usuario, Contraseña|
| Datos Salida | N/A|
| Actor | Administrador |
| Requerimiento base| RQ02|
| Precondiciones | N/A|
| Postcondiciones| N/A|
| Mockup||

## Flujo

|Actor|Sistema|
|---|---|
| 1. Ingresar la cédula a eliminar| |
| 2. Hacer click en el boton "Eliminar"| 3. Validar que los datos ingresados no estén vacios |
| |4. Validar que la cedula del usuario se encuentre registrada en el sistema|
| |5. Generar mensaje de "Usuario Eliminado" |
| |6. Cargar listado de usuarios en el sistema|

## Excepciones 

| ID | Solución |
|---|---|
| 3. Los campos están vacios | 3.1 Mensaje en pantalla "Ingrese la cédula de los usuarios a eliminar"|
||3.2 Volver a la ventana de Eliminar Usuarios|
| 4. La cedula no está registrada | 4.1 Mensaje en pantalla "La cédula ingresada no se encuentra registrada" |
||4.2 Volver a la ventana de "Eliminar Usuario "|