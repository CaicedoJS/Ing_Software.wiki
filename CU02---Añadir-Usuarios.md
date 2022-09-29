# Crear Usuarios
| Campo| Información|
|---|---|
| Autor| Sebastian Caicedo - 27/09/2022|
| Nombre| Crear Usuarios|
| Descripción| Crear usuarios en el sistema|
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
| 1. Ingresar los datos de acceso | |
| 2. Hacer click en el boton "Crear"| 3. Validar que los datos ingresados no estén vacios |
| |4. Validar que la cedula del usuario no se encuentre registrada en el sistema|
| |5. Generar mensaje de Inicio de Sesion |

## Excepciones 

| ID | Solución |
|---|---|
| 3. Los campos están vacios | 3.1 Mensaje en pantalla "Ingrese todos los datos del usuario (Cedula, Usuario, Contraseña)|
||3.2 Volver a la ventana de Crear Usuarios|
| 4. La cedula está registrado | 4.1 Mensaje en pantalla "La cédula ingresada ya se encuentra registrada" |
||4.2 Volver a la ventana de "Inicio de Sesion"|
||5. La contraseña no es valida | 5.1 Valida Contraseña|
||5.2 Mensaje en pantalla "La contraseña es incorrecta|
||5.3 Volver a la ventana de Inicio de Sesion|

