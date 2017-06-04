# Wiki de l'API individual.

API per tornar dades sobre naixements per any i gènere al poble de Dos Rius

Actualment en producció a:

### http://api.msv-22.com/api/{paràmetre}/{valor}


## Funcionament:

|Paràmetre|Valor|Descripció|Exemple|
|-|-|-|-|
|naixements/{any}|Integer|Torna els naixements de l'any escollit al poble de Dos Rius|http://api.msv-22.com/api/naixements/1989|
|naixements/{any}/homes|Integer|Torna els naixements d'homes de l'any escollit al poble de Dos Rius|http://api.msv-22.com/api/naixements/1989/homes|
|naixements/{any}/dones|Integer|Torna els naixements de dones de l'any escollit al poble de Dos Rius|http://api.msv-22.com/api/naixements/1989/dones|
|anys||Torna tots els anys dels que es tenen dades|http://api.msv-22.com/api/anys|
