
Crea un token de identificación de 2 pasos (2 factor auth) para
asegurar de mejor forma las transacciones.

## Keywords
El comando puede ser activado escribiendo las siguientes palabras claves

- /2fa

## Parámetros
El comando puede recibir los siguientes parámetros

|Nombre|Tipo|Comentario|
|---|---|---|
|(empty)|null|Invocación sin parámetros.
|revoke|string|Anula el token generado y crea uno nuevo.
|❌ :tache: (Unicode: U+274C) | emoji | invoca a revoke pero utilizando un emoji

## Contexto
Define si el comandos será activado en chat privados o públicos o ambos.

**Contexto** : Privado

## Bibliotecas
Para permitir esta funcionalidad se necesita utilizar las siguientes bibliotecas

- Pyotp (https://github.com/pyotp/pyotp)

## Base de Datos
El bot debe almacenar en la base de datos el código utilizado para generar el `OTP` 
asociado a la id del usuario.

**Tabla: 2fa_tokens**

|Nombre|Tipo|Comentario|
|---|---|---|
|id_user|string *(required)*|Id del usuario proporcionado por telegram
|token|string *(required)*|otp generado para obtener los códigos de autorización
|deleted|bool *(default=false)*|Permite la eliminación lógica. Valor predeterminado : `false`
|created_at|iso8601 timestamp| Generado automáticamente al crear el registro en la bd
|modified_at|iso8601 timestamp| Generado automáticamente al modificar el registro en la bd

## Utilización
Se detallarán los casos de uso posibles.

### CU 1: Invocación Sin Parámetros y Sin Registros en DB
- El usuario invoca al comando `/2fa` en un chat privado sin parámetros.
- Verificación de `token` en bd no entrega resultados para el `id_user` de telegram.

#### Parámetros
Ninguno. 

#### Resultado Esperado

- El bot genera un registro en la bd con un `token`asociado al id de usuario de telegram.
- Envía al usuario un código `Qr` para que pueda escanearlo en una aplicación 2FA compatible como [Google Authenticator](https://www.google.com/landing/2step/)  
- Envía un mensaje con un link compatible

Se utiliza la función `emojize` y el modo `ParseMode.MARKDOWN`

```
Tu código de 2FA se ha generado :thumbs_up:
Puedes escanear el código Qr con tu aplicación 2FA favorita
o hacer click en [este enlace](otpauth://totp/Secure%20App:alice%40google.com?secret=JBSWY3DPEHPK3PXP&issuer=Secure%20App)
```
