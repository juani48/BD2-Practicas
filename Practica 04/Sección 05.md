## 36 - Insertar una lista llamada `pets` con el valor `"dog"`.
```js
RPUSH pets "dog"
```
o también `LPUSH pets "dog"`. Se crea una lista con un elemento.
## 37 - ¿Qué sucede si se ejecuta el comando `GET` sobre `pets`? ¿Cómo se obtienen los valores de una lista?
`GET` solo funciona para claves de tipo string. Si se ejecuta `GET pets`, Redis devuelve un error como: `(error) WRONGTYPE Operation against a key holding the wrong kind of value`.  

Para obtener los valores de una lista se usa:
- `LRANGE pets 0 -1` → todos los elementos.
- `LPOP` / `RPOP` → sacar por izquierda/derecha.
- `LINDEX pets indice` → un elemento específico.
## 38 - Agregar a la lista `pets` el valor `"cat"` por la izquierda.
```js
LPUSH pets "cat"
```
## 39 - Agregar a la lista `pets` el valor `"fish"` por la derecha.
```js
RPUSH pets "fish"
```
## 40 - ¿Qué tipo de dato es el valor de `pets`?
Es una lista (tipo `list` en Redis). Se puede comprobar con `TYPE pets`.
## 41 - Eliminar el valor del extremo izquierdo de la lista.
```js
LPOP pets
```
Devuelve el elemento eliminado.
## 42 - Eliminar el valor del extremo derecho de la lista.
```js
RPOP pets
```
Devuelve el elemento eliminado.
## 43 - Agregar a una clave `"vuelo:ar389"` los valores: `aep`, `mdz`, `brc`, `nqn` y `mdq`.
```js
RPUSH "vuelo:ar389" aep mdz brc nqn mdq
```
(Se crea la lista si no existe.)
## 44 - Ordenar los valores de la lista `"vuelo:ar389"`. ¿Qué sucede si se solicitan todos los valores de la lista luego de ordenarla?
```js
SORT "vuelo:ar389" ALPHA STORE "vuelo:ar389"
```
Si luego se piden todos los valores con `LRANGE vuelo:ar389 0 -1`, se obtiene `["aep","brc","mdq","mdz","nqn"]`
## 45 - Insertar el valor `"fte"` inmediatamente después de `"brc"`.
```js
LINSERT "vuelo:ar389" AFTER "brc" "fte"
```
## 46 - Insertar el valor `"ush"` inmediatamente antes de `"fte"`.
```js
LINSERT "vuelo:ar389" BEFORE "fte" "ush"
```
## 47 - Modificar el último elemento de la lista por `"sla"`.
```js
LSET "vuelo:ar389" -1 "sla"
```
## 48 - Obtener la cantidad de elementos de `"vuelo:ar389"`.
```js
LLEN "vuelo:ar389"
```
## 49 - Obtener el tercer valor de `"vuelo:ar389"`.
```js
LINDEX "vuelo:ar389" 2
```
## 50 - Eliminar el valor `"aep"` de `"vuelo:ar389"`.
Elimina una ocurrencia desde la izquierda:  
```js
LREM "vuelo:ar389" 1 "aep"
```
## 51 - Quedarse únicamente con los valores de las posiciones 3 a 5 de `"vuelo:ar389"`.
```js
LTRIM "vuelo:ar389" 2 4
```
## 52 - Agregar en `"vuelo:ar389"` el valor `"fte"`. ¿Cuántas veces aparece ahora en la lista?
```js
RPUSH "vuelo:ar389" fte
```  
Para contar cuántas veces aparece `"fte"` sin eliminar elementos, no hay un comando directo no destructivo. Una opción segura es usar un script Lua:  
```lua
eval "local count=0; for _,v in ipairs(redis.call('lrange',KEYS[1],0,-1)) do if v==ARGV[1] then count=count+1 end end return count" 1 "vuelo:ar389" "fte"
```
O bien (destructivo) `LREM vuelo:ar389 0 "fte"` devuelve el número pero borra todas las ocurrencias.  
