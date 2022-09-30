# Crear Categoria de libros
| Campo| Información|
|---|---|
| Autor| Sebastian Caicedo - 28/09/2022|
| Nombre| Crear Categoria|
| Descripción| Crear categorias en el sistema|
| Datos Entrada| Nombre Categoria|
| Datos Salida | N/A|
| Actor | Administrador |
| Requerimiento base| RQ03|
| Precondiciones | N/A|
| Postcondiciones| N/A|
| Mockup||

## Flujo

|Actor|Sistema|
|---|---|
| 1. Ingresar los datos de acceso | |
| 2. Hacer click en el boton "Crear"| 3. Validar que los datos ingresados no estén vacios |
| |4. Validar que el id de la categoria no se encuentre registrada en el sistema|
| |5. Generar mensaje de "Categoria Creada" |
| |6. Cargar listado de categorias en el sistema|

## Excepciones 

| ID | Solución |
|---|---|
| 3. Los campos están vacios | 3.1 Mensaje en pantalla "Ingrese todos los datos del usuario (Cedula, Usuario, Contraseña) |
||3.2 Volver a la ventana de Crear Usuarios|
| 4. El ID está registrado | 4.1 Mensaje en pantalla "La categoria ingresada ya se encuentra registrada" |
||4.2 Volver a la ventana de "Categorias"|