# Eliminar Categoria
| Campo| Información|
|---|---|
| Autor| Sebastian Caicedo - 27/09/2022|
| Nombre| Eliminar Categoría|
| Descripción| Eliminar categorias en el sistema|
| Datos Entrada| ID |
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
| 3. Los campos están vacios | 3.1 Mensaje en pantalla "Ingrese el ID de las categorias a eliminar"|
||3.2 Volver a la ventana de Eliminar Categorias|
| 4. El ID no está registrada | 4.1 Mensaje en pantalla "El ID ingresada no se encuentra registrado" |
||4.2 Volver a la ventana de "Eliminar Categoria "|