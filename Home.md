# Comandos útiles Docker y Cassandra

Copiar archivo CSV

```
docker cp <dir_archivo> <nombre_nodo>:/<archivo>
```

Verificar el estado del nodo

```
docker exec -it <nombre_nodo> nodetool status
```

Acceder al bash del nodo

```
docker exec -it <nombre_nodo> bash
```

## Dentro del bash:

Ingresar a la consola de Cassandra
```
cqlsh
```

Crear el KeySpace

```
CREATE KEYSPACE <nombre> WITH replication={'class':'SimpleStrategy','replication_factor':3};
```

Para trabajar con el KeySpace
```
use <nombre>;
```

### Tablas

Tabla (pueden ser muchos atributos)
```
CREATE TABLE <nombre_tabla>(<atributo_1> <tipo>, <atributo_2> <tipo>,...
```
Llave
```
, PRIMARY KEY((Partition_Key),Clustering_Key);
```
Comando completo
```
CREATE TABLE <nombre_tabla>(<atributo_1> <tipo>, <atributo_2> <tipo>, <atributo_n> <tipo>, PRIMARY KEY((Partition_Key),Clustering_Key);
```

### Copiar los datos (poblar tablas)

Copiar los datos en la tabla

```
COPY <nombre_tabla>(dato_1,dato_2,...) FROM '<nombre_archivodentrodelnodo>' WITH DELIMITER=',' AND HEADER=true;
```

### Comandos Cassandra

```
SELECT <dato1,dato2,...,datoN> FROM <nombre_tabla> WHERE <consulta dato> 
```

