## 24 - Obtener todas las claves que empiecen con `"v"`  
```js
KEYS v*
```  
## 25 - Obtener todas las claves que contengan la letra `"t"`
```js
KEYS *t*
```
## 26 - Obtener todas las claves que terminen con `"age"`
```js
KEYS *age
```
## 27 - Renombrar la clave `"package"` por `"bariloche package"`
```js
RENAME package "bariloche package"
```
## 28 - ¿Qué comando se utiliza para renombrar una clave solo si el nombre destino no existe aún?
```js
RENAMENX clave_actual clave_nueva
```  
Retorna `1` si se renombró (destino no existía), `0` en caso contrario.
## 29 - Eliminar todas las claves
```js
FLUSHDB
```  
Elimina todas las claves de la base de datos actual. Para eliminar todas las claves de todas las bases de datos: `FLUSHALL`.