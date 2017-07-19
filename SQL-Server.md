### Ejecucion de SQL Dinamico

Para ejecutar SQLDinamico se detallara los siguientes pasos.

1. Declaracion de la variable contenedora del script como **nvarchar**

`Declare @Query nvarchar(MAX)= ''`

1. El variable que contenga el query tiene que tener todos los parametros como strings, no soporta los valores numericos.
`set @Query +=' select * from person where age = '+convert(varchar(10),@IdPrecioVariable)+' and `
`documentr='''+@document+''''`