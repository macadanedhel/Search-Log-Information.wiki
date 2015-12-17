# Vamos a crear un grafo

## Parseo del fichero

Suponiendo que existe la base de datos. Que el modo de ejecución es igual si existe o no : 

***
```
./search.logs.v.1.0.py -c -g -f log3.txt -l



('Managed error :[1.1]:', OperationalError('table c_NODE already exists',))
('Managed error :[2.1]:', OperationalError('table t_GRAPH already exists',))
('Managed error :[3.1]:', OperationalError('table t_CHANGES already exists',))

[0] 
[1] + * + * + * + * + * + * + * j + * + * j j + * + * + * j + * + * j j + * + * 
[2] - - + * + * + * j + * X + * + * j + * j j + * + * + * + * + * + * + * 
[3] - - - - - - - - - - - - + * j - * - - j j - - - - - - j - - - - j j - - - - 
[4] - - - - - - - - - - + * - * j - - - - j j - - + * - * j - - + * j j - * - - 
[5] - - - - - - - - - - - - - * j - - - - j j - - - - - - j - - - - j j - - - - 
[6] - - - - - - - - - - + * - * j - - + * j j + * + * 
[7] 
[8] - - + * + * + * + * + * + * + * + * + * + * + * + * 
[9] 
[10] - - + * - * - * - - - - + * + * + * + * j + * - * + * 
[11] 
[12] - - + * - * - - - - - - - - - - - - - - - - - - - - 
[13] 
[14] - - - - - * - - - - - - - - - - - - - - j - - - - - - 
[15] 
[16] - - + * + * - * - - - - + * - * + * + * + * + * + * + * + * 
[17] 
[18] - - - - - - - - - - - - - - - - - - - - j + * - * + * 
[19] - - - - - - + * j + * j + * + * j + * + * 
[20] - - - - - - - - j - - j - - + * j - * - - 
[21] - - - - - - - - j - - j - - + * j - * - - 

	15 Lines with paths
	21 Lines read



   eof
```
***
Vemos cómo actualiza la base de datos, da de alta los nuevos valores, actualiza la información de los nodos.
Ha leído 21 líneas y ha cargado 15, eso supone que existe multilínea.
