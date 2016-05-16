# Agregar precios

## Request JSON

```json
[
   {
      "fecha":"2016-05-16T03:20:54.531Z",
      "producto": {
         "ean":"4646565",
         "descripcion":"Sopa"
      },
      "importe":"20.15",
      "comercio": {
         "_id":"5735087857249804c5ad91fc",
         "geolocalizacion": {
             "longitud":"-58.4545464",
             "latitud":"-35.4545464"
          }
      },
      "usuario": {
         "_id":"5735087857249804c5ad91fd"
      }
   }
]
```

## Response JSON

Devuelve la lista de los ID de precio agregados.

```json
["5735087857249804c5ad91fc","5735087857249804c5ad91fd"]
```

## Ejemplo de ejecución

    curl --header "Content-type: application" --request POST --data '[{"fecha": "2016-05-16T03:20:54.531Z", "producto": {"ean": "4646565", "descripcion": "Sopa"}, "importe": "20.15", "comercio": {"_id": "5735087857249804c5ad91fc", "geolocalizacion": {"longitud": "-58.4545464", "latitud": "-35.4545464"}}, "usuario": {"_id": "5735087857249804c5ad91fd"}}]' http://ec2-52-39-199-128.us-west-2.compute.amazonaws.com:9000/precios/alta

# Consultar precios mas bajos para un producto dado

Response JSON

```json
[
   {
      "_id":"57395e207055e206960f49e8",
      "importe":10.15,
      "fecha":1463368854000,
      "producto":{
         "_id":null,
         "ean":"4646565",
         "descripcion":"Sopa",
         "categorias":[]
      },
      "comercio": {    
         "_id":"5735087857249804c5ad91fc",
         "nombreEmpresa":null,
         "tipo":null,
         "telefono":null,
         "direccion":null,
         "geolocalizacion":{
            "longitud":-58.45454788208008,
            "latitud":-35.45454788208008 
         }
      },
      "usuario":{
         "_id":"5735087857249804c5ad91fd",
         "username":null,
         "password":null
      }
   }
]
```

## Ejemplo de ejecucion

    http://ec2-52-39-199-128.us-west-2.compute.amazonaws.com:9000/precios/precios_mas_bajos/57395f477055e206960f49ed