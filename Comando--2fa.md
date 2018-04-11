
Crea un token de identificación de 2 pasos (2 factor auth) para
asegurar de mejor forma las transacciones.

## Información

[https://en.wikipedia.org/wiki/Time-based_One-time_Password_algorithm](https://en.wikipedia.org/wiki/Time-based_One-time_Password_algorithm)

## Keywords
El comando puede ser activado escribiendo las siguientes palabras claves

- /2fa

## Parámetros
El comando puede recibir los siguientes parámetros

|Nombre|Tipo|Comentario|
|---|---|---|
|(empty)|null|Invocación sin parámetros.
|revoke|string|Anula el token generado y crea uno nuevo.
|x | string| invoca al comando revoke 
|❌ :tache: (Unicode: U+274C) | emoji | invoca al comando revoke 
|ayuda|string| Muestra un texto de ayuda sobre el comando
|help|string| invoca al comando ayuda.
|h|string| Muestra un texto de ayuda sobre el comando
|❓U+2753|emoji| invoca al comando ayuda.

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


## CU 1: Invocación Sin Parámetros y Sin Registros en DB
- El usuario invoca al comando `/2fa` en un chat privado sin parámetros.
- Verificación de `token` en bd no entrega resultados para el `id_user` de telegram.

#### Parámetros
Ninguno. 

#### Resultado Esperado

- El bot genera un registro en la bd con un `token`asociado al id de usuario de telegram.
- El bot envía al usuario un código `Qr` para que pueda escanearlo en una aplicación 2FA compatible como [Google Authenticator](https://www.google.com/landing/2step/)  
- Envía un mensaje con un link compatible

Se utiliza la función `emojize` y el modo `ParseMode.MARKDOWN`

```
Este es tu código para 2FA
Puedes escanear el código Qr con tu aplicación 2FA favorita
o hacer click en [este enlace](otpauth://totp/Secure%20App:alice%40google.com?secret=JBSWY3DPEHPK3PXP&issuer=Secure%20App)

*Importante*: No compartir. Solamente tú debes verlo.

Para eliminar envía uno de los siguientes comandos

- /2fa revoke 
- /2fa ❌ 
- /2fa x
```

## CU 2: Invocación Sin Parámetros y Con Registros en DB
- El usuario invoca al comando `/2fa` en un chat privado sin parámetros.
- Verificación de `token` en bd entrega resultados para el `id_user` de telegram.

#### Parámetros
Ninguno. 

#### Resultado Esperado

- El bot Envía al usuario un código `Qr` para que pueda escanearlo en una aplicación 2FA compatible como [Google Authenticator](https://www.google.com/landing/2step/)  
- Envía un mensaje con un link compatible

Se utiliza la función `emojize` y el modo `ParseMode.MARKDOWN`

```
Este es tu código para 2FA
Puedes escanear el código Qr con tu aplicación 2FA favorita
o hacer click en [este enlace](otpauth://totp/Secure%20App:alice%40google.com?secret=JBSWY3DPEHPK3PXP&issuer=Secure%20App)

*Importante*: No compartir. Solamente tú debes verlo.

Para eliminar envía el siguiente comando

- /2fa revoke 
- /2fa ❌ 
- /2fa x
```

## CU 3: Invocación Con Parámetros y Sin Registros en DB
- El usuario invoca al comando `/2fa` en un chat privado con parámetros.
- Verificación de `token` en bd no entrega resultados para el `id_user` de telegram.

#### Parámetros
Los parámetros soportados serán los siguientes:

- revoke
- ❌
- x

Se deben eliminar los espacios con función `strip`.
Solo una versión del parámetro es permitido.

#### Resultado Esperado

- El bot ejecuta la acción normal del `CU 1`

#### Resultado Parámetro Erróneo

- El bot ejecuta la acción normal del `CU 1`

#### Mensaje

```
Este es tu código para 2FA
Puedes escanear el código Qr con tu aplicación 2FA favorita
o hacer click en [este enlace](otpauth://totp/Secure%20App:alice%40google.com?secret=JBSWY3DPEHPK3PXP&issuer=Secure%20App)

*Importante*: No compartir. Solamente tú debes verlo.

Para eliminar envía el siguiente comando

- /2fa revoke 
- /2fa ❌ 
- /2fa x
```

## CU 4: Invocación Con Parámetros y Con Registros en DB
- El usuario invoca al comando `/2fa` en un chat privado con parámetros.
- Verificación de `token` en bd entrega resultados para el `id_user` de telegram.

#### Parámetros
Los parámetros soportados serán los siguientes:

- revoke
- ❌
- x

Se deben eliminar los espacios con función `strip`.
Solo una versión del parámetro es permitido.


### Ejecución Por Pasos
Para ejecutar el comando el usuario debe entregar el código `otp` generado por la aplicación `2FA`.

#### Cancelar Operación
La operación puede ser cancelada en cualquier paso al escribir uno de los comandos 
`/cancelar`, `/cancel`, `/end`, `/fin`

Entrega el siguiente mensaje

```
Operación cancelada por el usuario.
```

#### Paso 1: Mensaje de Solicitud
- El bot solicita 6 números generados en la aplicación 2FA.
- Tendrá 3 intentos para ingresar el número. Este número expira cada 30 segundos.

```
Antes de reiniciar el código debo confirmar que tienes autorización.
Por favor ingresa los *6* números disponibles en tu aplicación de *2FA*.
También puedes */cancelar* la operación.
````

#### Paso 2 A: Verificación Exitosa
- El bot elimina lógicamente el código anterior en la bd
- El bot ejecuta la acción normal del `CU 1`

#### Paso 2 B: Verificación Fallida

- Aumenta el contador de fallos
- Entrega un mensaje de error
- Vuelve al Paso 1

```
El número ingresado no es válido.
Intenta nuevamente.
```

##### Máximo de Fallos Alcanzado
- Reinicia el contador de fallos
- Cancela la operación
- Entrega mensaje de error


```
El número de intentos ha sido alcanzado.
Operación cancelada por el sistema.
```

## CU 5: Invocación Con Parámetros Ayuda

- El bot muestra un mensaje de ayuda

#### Parámetros
Los parámetros soportados serán los siguientes:

- ayuda
- help
- h
- ❓

```
Este comando permite habilitar la identificación de 2 pasos.
Debes instalar una aplicación como [Google Authenticator](https://www.google.com/landing/2step/)
para obtener un código de 6 números que autorizarán las operaciones y entregarán
mejor seguridad.

*Importante*: No compartir. Solamente tú debes verlo.

Para eliminar envía el siguiente comando

- /2fa revoke 
- /2fa ❌ 
- /2fa x
```

## CU 6: Invocación Con Parámetros Erróneos

- El bot muestra un mensaje de error
- El bot muestra el mensaje de ayuda del `CU 5`

#### Parámetros

Cualquier parámetro que no este usado en los casos de uso anteriores.

```
*Parámetros Erróneos*.

Este comando permite habilitar la identificación de 2 pasos.
Debes instalar una aplicación como [Google Authenticator](https://www.google.com/landing/2step/)
para obtener un código de 6 números que autorizarán las operaciones y entregarán
mejor seguridad.

*Importante*: No compartir. Solamente tú debes verlo.

Para eliminar envía el siguiente comando

- /2fa revoke 
- /2fa ❌ 
- /2fa x
```

## CU 7: Invocación en Modo Público
Si el usuario invoca el comando en un chat `público` el bot debe entregar el siguiente mensaje

```
Este comando es para conversaciones en privado.
Por favor envíame un mensaje privado para comenzar.
```