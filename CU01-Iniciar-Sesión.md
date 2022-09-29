# Iniciar Sesión
## Identificación
| Campo| Información|
|---|---|
| Autor| Sebastian Caicedo - 27/09/2022|
| Nombre| Iniciar_sesión|
| Descripción| Iniciar sesión con los datos de nombre de usuario y contraseña|
| Datos Entrada| Usuario, Contraseña|
| Datos Salida | N/A|
| Actor | Usuario|
| Requerimiento base| RQ01|
| Precondiciones | N/A|
| Postcondiciones| N/A|
| Mockup||

## Flujo

|Actor|Sistema|
|---|---|
| 1. Registrar los datos de acceso | |
| 2. Hacer click en el boton "Iniciar Sesion"| 3. Validar que los datos  no estén vacios |
| | 4. Validar que el usuario se encuentre registrado |
| | 5. Validar que la contraseña coincida con la almacenad |
| | 6. Generar mensaje de Inicio de Sesion | 

## Excepciones 

| ID | Solución |
|---|---|
| 3. Los datos son vacios | 3.1 No valida usuarios|
||3.2 Mensaje en pantalla "Ingrese los datos de usuario o contraseña |
||3.3 Volver a la ventana de Inicio de Sesion|
| 4. Usuario está registrado | 4.1 Valida Usuario |
||4.2 Mensaje en pantalla "El usuario no se encuentra registrado|
||4.3 Volver a la ventana de Inicio de Sesion|
| 5. Validar contraseña | 5.1 Valida Contraseña|
||5.2 Mensaje en pantalla "La contraseña es incorrecta"|
||5.3 Volver a la ventana de Inicio de Sesion|
