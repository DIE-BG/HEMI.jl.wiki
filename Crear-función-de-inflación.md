Para crear una nueva función de inflación en `InflationFunctions`: 

1. Crear un tipo concreto que sea subtipo de `InflationFunction`. 
2. Extender el método `measure_name`
3. Extender el método que opera sobre objetos `VarCPIBase`. 
    * Dependiendo de la medida de la cual se trate, podría ser necesario redefinir el comportamiento del método con argumentos `(::CountryStructure, ::CPIVarInterm)`
4. Se debe agregar la sentencia export en el archivo principal del módulo: `InflationFunctions.jl`

Para escribir las pruebas, el script principal se encuentra en `InflationFunctions/test/runtests.jl`. Ver el ejemplo con la función `InflationSimpleMean`
