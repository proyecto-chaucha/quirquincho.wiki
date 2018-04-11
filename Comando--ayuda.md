
Entrega información sobre *Quirquincho* y ayuda general.

## Keywords
El comando puede ser activado escribiendo las siguientes palabras claves

- `/ayuda`
- `/start`
- `/help`
- `/h`
- `/?`

## Parámetros
El comando no recibe parámetros

## Contexto
Define si el comandos será activado en chat privados o públicos o ambos.

**Contexto** : Público, Privado

## Utilización
Se detallarán los casos de uso posibles.

### CU 1: Invocación Normal
El usuario invoca al comando `/ayuda` en un chat privado o público.

#### Parámetros
Ninguno. 
Cualquier parámetro entregado debe omitirse.

#### Resultado Esperado

Debe mostrar un mensaje de bienvenida y la lista de comandos habilitados.

Se utiliza la función `emojize` y el modo `ParseMode.MARKDOWN`

```
Hola soy *Quirquincho* <')))~ :thumbs_up:
Estoy encargado de administrar tus direcciones de Chaucha.
Ésta es mi lista de comandos:
- /balance : Entrega el balance para tu chauchera
- /ayuda : Muestra *este* texto
```
