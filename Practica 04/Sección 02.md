## 9 - Agregar la clave `package` con valor `"Bariloche 3 days"`
```js
SET package "Bariloche 3 days"
```
## 10 - Agregar la clave `user` con valor `"Turismo BD2"` y obtener su valor
```js
SET user "Turismo BD2"
GET user
```
Valor obtenido: "Turismo BD2"
## 11 - Obtener todas las claves almacenadas actualmente
```js
KEYS *
```
Resultado: ["package", "user"]
## 12 - Agregar la clave `user` con valor `"Cronos Turismo"` y preguntar su valor actual
```js
SET user "Cronos Turismo" // (sobrescribe)
GET user
```
Valor obtenido: "Cronos Turismo"
## 13 - Concatenar `" S.A."` a la clave user y preguntar su valor actual
```js
APPEND user " S.A."
GET user
```
Valor obtenido: `"Cronos Turismo S.A."`
## 14 - Eliminar la clave `user`. ¿Qué valor retorna si se intenta obtener luego?
```js
DEL user // retorna (integer) 1 (indica que se eliminó 1 clave)
GET user
```
Retorna: (nil) (en Redis) o null (según el cliente usado). Indica que la clave no existe.
## 15 - Verificar si existe la clave `visits`.
```js
EXISTS visits
```
Resultado: 0 (no existe inicialmente)
## 16 - Agregar una clave `visits` con el valor 0.
```js
SET visits 0
```
## 17 - Incrementar en 1 la clave `visits`. ¿Cuál es el valor actual?
```js
INCR visits
```
Valor actual: 1
## 18 - Incrementar en 5 la clave `visits`. ¿Cuál es el valor actual?
```js
INCRBY visits 5
```
Valor actual: 6
## 19 - Decrementar en 1 la clave `visits`. ¿Cuál es el valor actual?
```js
DECR visits
```
Valor actual: 5
## 20 - Incrementar en 2 la clave `visits`. ¿Cuál es el valor actual?
```js
INCRBY visits 2
```
Valor actual: 7
## 21 - Agregar una clave `"value package"` con el valor 539789.32.
```js
SET "value package" 539789.32
```
## 22 - Incrementar en 20000 la clave `"value package"`. ¿Cuál es el valor actual?
```js
INCRBYFLOAT "value package" 20000
```
Valor actual: "559789.32"
## 23 - ¿Cuál es el tipo de datos de `"value package"`, `visits` y `user`?
- `TYPE "value package"`: "string" (Redis almacena números como cadenas)
- `TYPE visits`: "string"
- `TYPE user`: "null" (la clave user no existe)

