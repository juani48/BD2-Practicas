## 53 - Agregar un conjunto llamado `airports` con los valores listados
```js
SADD airports eze eqs aep nqn mdz mdq ush fte sla aep nqn brc cpc juj aep tuc
```
Los valores duplicados (`aep`, `nqn`, `aep` nuevamente) son ignorados automáticamente por el conjunto.
## 54 - ¿Cuántos valores tiene el conjunto? ¿Por qué puede diferir de la cantidad de valores ingresados?
```js
SCARD airports
```
El comando devolverá la cantidad real de elementos únicos en el conjunto. Puede diferir de la cantidad de valores ingresados (16 en la lista) porque un conjunto en Redis no permite elementos duplicados. Los valores repetidos (`aep`, `nqn`) se almacenan una sola vez.
## 55 - Listar los valores del conjunto `airports`
```js
SMEMBERS airports
```
Devuelve todos los miembros (sin orden específico).
## 56 - Quitar el valor `"cpc"` del conjunto `airports`
```js
SREM airports cpc
```
Retorna `1` si fue eliminado, `0` si no existía.
## 57 - Quitar un valor aleatorio del conjunto `airports`
```js
SPOP airports
```
Elimina y devuelve un elemento aleatorio del conjunto.
## 58 - ¿Qué cantidad de valores tiene `airports` ahora?
```js
SCARD airports
```
Cantidad después de los pasos 56 y 57 (11).
## 59 - Comprobar si `"cpc"` es miembro del conjunto `airports`
```js
SISMEMBER airports cpc
```
Devuelve `1` si es miembro, `0` en caso contrario (luego del paso 56 ya no debería estar).
## 60 - Mover los valores `"sla"` y `"juj"` a un nuevo conjunto denominado `noa_airports`
```js
SMOVE airports noa_airports sla
SMOVE airports noa_airports juj
```
`SMOVE` mueve el elemento de un conjunto a otro (lo elimina del origen y lo agrega al destino). Si el destino no existe, se crea automáticamente.
## 61 - Obtener la unión de los conjuntos `airports` y `noa_airports`. ¿Modifica los conjuntos originales?
```js
SUNION airports noa_airports
```
La unión se calcula y se muestra, pero no modifica ninguno de los conjuntos originales. Para modificarlos habría que usar `SUNIONSTORE`.
## 62 - Realizar la unión de `airports` y `noa_airports` y almacenar el resultado en un nuevo conjunto llamado `total_airports`
```js
SUNIONSTORE total_airports airports noa_airports
```
Crea o reemplaza el conjunto `total_airports` con la unión de ambos.
## 63 - Realizar la intersección entre `total_airports` y `noa_airports`
```js
SINTER total_airports noa_airports
```
Devuelve los elementos que están en ambos conjuntos (`sla` y `juj`, más cualquier otro que se haya movido previamente).
## 64 - Realizar la diferencia entre `total_airports` y `noa_airports`
```js
SDIFF total_airports noa_airports
```
Devuelve los elementos que están en `total_airports` pero no en `noa_airports` (es decir, los aeropuertos que no pertenecen al NOA).
