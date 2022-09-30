# Eliminar Categorias 
| Campo| Información|
|---|---|
| Autor| Sebastian Caicedo - 27/09/2022|
| Nombre| Eliminar Categorias |
| Descripción| Eliminar categorias en el sistema|
| Datos Entrada| ID, Nombre |
| Datos Salida | N/A|
| Actor | Administrador |
| Requerimiento base| RQ03|
| Precondiciones | N/A|
| Postcondiciones| N/A|
| Mockup||

## Flujo

|Actor|Sistema|
|---|---|
| 1. Ingresar los datos de la categoria a Eliminar| |
| 2. Hacer click en el boton "Eliminar"| 3. Validar que los datos ingresados no estén vacios |
| |4. Validar que el ID de la categoria se encuentre registrada en el sistema |
| |5. Generar mensaje de "Categoria Modificada" |
| |6. Cargar listado de categorias en el sistema|

## Excepciones 

| ID | Solución |
|---|---|
| 3. Los campos están vacios | 3.1 Mensaje en pantalla "Ingrese todos los datos del usuario (Usuario, Contraseña)" |
||3.2 Volver a la ventana de Modificar Usuarios|
| 4. La cedula no está registrada | 4.1 Mensaje en pantalla "La cédula ingresada no se encuentra registrada" |
||4.2 Volver a la ventana de "Modificar Usuarios"|