## 30 - Agregar una clave `agency` con el valor `"Cronos Tours"`
```js
SET agency "Cronos Tours"
```
## 31 - ¿Cuál es el tiempo de vida (TTL) de la clave `agency`?
```js
TTL agency
```
Respuesta: `-1` (significa que la clave no tiene expiración, es permanente)
## 32 - Agregar una expiración de 30 segundos a la clave `agency`
```js
EXPIRE agency 30
```
Respuesta: `1` (indica que la expiración se estableció correctamente)
## 33 - ¿Cuál es el tiempo de vida de la clave `agency` luego de agregar la expiración?
```js
TTL agency
```
Respuesta: Redis devuelve los segundos restantes.
## 34 - Pasados los 30 segundos: ¿cuál es el TTL de `agency`? ¿Qué retorna si se solicita el valor de `agency`?
Después de 30 segundos, la clave se elimina automáticamente.
```js
TTL agency
```
Respuesta: `-2` (la clave no existe)
```js
GET agency
```
Respuesta: `(nil)`
## 35 - Agregar una clave `agency` con el valor `"Cronos Tours"` que expire en 20 segundos desde su creación
Puede hacerse de dos formas equivalentes:
```js
SET agency "Cronos Tours" EX 20
```
o
```js
SETEX agency 20 "Cronos Tours"
```
