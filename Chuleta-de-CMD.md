Contenido:

* [Obtener un timestamp](#obtener-un-timestamp)

***

# Obtener un timestamp
Si estamos fuera de un archivo bat la variable `a` va con un solo %.
```batch
FOR /f %%a IN ('WMIC OS GET LocalDateTime ^| FIND "."') DO SET DTS=%%a
SET TIMESTAMP=%DTS:~0,14%
```