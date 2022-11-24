Para leer y escribir datos en Firebase, se desarrollaron diversos códigos que implementan la interacción con la base de datos en distintas plataformas:
## Implementación de Python
[Este programa](https://github.com/andrerossellm/TC1004B.501_E8/blob/main/python/view_readings.py) puede acceder a la base de datos, imprimir en consola toda la información que contiene e indicar si detecta que el valor del campo _numero_ es inválido, es decir, si es mayor de nueve; si este es el caso, realiza una señalización en el campo de _usuario_, cuyo valor reemplaza por "elemento mayor a 9".  
El código desarrollado en Python hace uso de la librería [Pyrebase](https://github.com/thisbejim/Pyrebase), la cual provee una interfaz de integración simple para interactuar con las características de nuestro proyecto. Utilizamos el método de database() para obtener la base de datos en tiempo real y una vez que tenemos un objeto nativo de Python, podemos loopear a través de los elementos, aplicando los métodos key() y val() para obtener las etiquetas y los valores almacenados en la base de datos. Se incluyen una serie de validaciones para realizar impresiones con unidades y formato acorde al dato representado. El código fuente está disponible en los archivos de la repo.
El programa no recibe ninguna entrada del usuario, sus salidas son impresiones directamente en pantalla y se espera que imprima un total de 8 líneas de información, además de una opcional, la cual informa al usuario que se hizo una modificación a la base de datos cuando se detectó un _numero_ mayor a 9.


Las siguientes líneas acceden a la API de Firebase y generan una copia local de la información almacenada en la base de datos. Este detalle es importante porque cualquier cambio interno o externo a la información de la base no se ve inmediatamente reflejado en la copia local hasta que esta se actualiza respecto de la disponible en el servidor. 

```Python
import pyrebase 
config = {  
"apiKey" : "AIzaSyC6y5rPcMl6RU7kMSaSRhd4m6ccrF0siNs",
"authDomain" : "pipin-ca62a.firebaseapp.com",
"databaseURL": "https://pipin-ca62a-default-rtdb.firebaseio.com/",
"projectId" : "pipin-ca62a",
"storageBucket" : "pipin-ca62a.appspot.com",
"messagingSenderId" : "272936523214",
"appId" : "1:272936523214:web:87a26d7bdd965f2bd3479f",
"measurementId" : "G-9YW4HNKKNK"
}

firebase = pyrebase.initialize_app(config) 
db = firebase.database() 
info = db.child("readings").get()
```
Utilizando un estatuto de repetición podemos iterar a través de todos los elementos guardados en la base de datos:
```Python
for item in info.each():
``` 
donde item cambiará en cada iteración, representando cada uno de los elementos disponibles, de ahí el método `each()`, que los enlista todos. 


En el código se incluyen varios estatutos de decisión `if` para determinar qué variable física se está accesando e imprimir las unidades adecuadas para la misma; todas siguen el mismo algoritmo general:
1. Detectar magnitud física
2. Imprimir plantilla: "Elemento _nombre_ = _valor_ _unidad_

Para esto se utilizan los métodos `key()`, que devuelve el nombre de la etiqueta del elemento actual en la iteración, y `val()`, que da su valor.

Las únicas excepciones a este algoritmo suceden cuando:
* Se detecta un acceso al campo _usuario_, en cuyo caso la impresión varía ligeramente en el sentido de que no necesita unidades:
```Python
if(item.key()=="usuario"):
        print(f' Elemento {item.key()} = {item.val()}')
``` 
* El campo _numero_, que debe de validar que el campo no contenga un valor mayor a 9, si esto sucede, entonces reemplaza el valor del campo _usuario_ por la cadena "elemento mayor a 9". Esto se hace mediante el método `update()` como sigue:
```Python
    elif(item.key()=="numero"): #caso especifico para el dato _numero_
        if(int(item.val())>9):
            db.child("readings").update({"usuario":"elemento mayor a 9"}) #hace el cambio en campo usuario
            flag=True;
            print(" Numero mayor que 9... ")
        else:
            print(f' Numero = {item.val()}')   
```
* Los campos _isFlame_ y _movement_ que no tienen un valor análogo y cuyo estado booleano es interpretado por el programa para desplegar una impresión más amigable;
```Python
    elif("isFlame" == item.key()): #caso para el booleano que indica si hay flama
        if(item.val()==False):
            print(" No hay presencia de flama")
        else:
            print(" Hay presencia de flama")
    elif("movement"==item.key()): #caso para booleano de movimiento
        if(item.val()==False):
            print(" No hay presencia de movimiento")
        else:
            print(" Hay presencia de movimiento")
```

Dentro del programa se maneja una flag de valor binario que sólo se activa si se entra al `if` que monitorea el valor del campo _numero_, lo cual quiere decir que se actualizará el valor del campo _usuario_. El valor de la flag, si está se levantó, se revisa al final del programa para advertir que habrá un cambio sobre el valor del campo mencionado:
```Python
if(flag==True):
    print("Campo de usuario se actualizará a 'elemento mayor a 9'") #en proxima impresión el cambio se reflejará, en esta no porque toda la información se descargó antes de la modificación
```