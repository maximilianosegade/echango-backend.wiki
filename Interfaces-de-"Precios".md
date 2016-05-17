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

Devuelve por cada precio reportado: "EAN del producto: ID del precio ingresado".

```json
{"4646565dfadsf":"573b749dd3551c14b8a59212","4646568":"573b749dd3551c14b8a59210","4646567":"573b749cd3551c14b8a5920e","4646566":"573b749cd3551c14b8a5920c","4646565":"573b74a1d3551c14b8a59222"}
```

## Ejemplo de ejecución

```
curl --header "Content-type: application/json" --request POST --data '[{"fecha": "2016-05-16T03:20:54.531Z", "producto": {"ean": "4646565", "descripcion": "Sopa"}, "importe": "20.15", "comercio": {"_id": "5735087857249804c5ad91fc", "geolocalizacion": {"longitud": "-58.4545464", "latitud": "-35.4545464"}}, "usuario": {"_id": "5735087857249804c5ad91fd"}}]' http://ec2-52-36-82-237.us-west-2.compute.amazonaws.com:9000/precios/alta
```

# Consultar precios mas bajos para un producto dado

##Response JSON

```json
[
   {
      "_id":"57395e207055e206960f49e8",
      "importe":10.15,
      "fecha":1463368854000,
      "producto":{
         "ean":"4646565",
         "descripcion":"Sopa",
         "categorias":[]
      },
      "comercio": {    
         "_id":"5735087857249804c5ad91fc",
         "geolocalizacion":{
            "longitud":-58.45454788208008,
            "latitud":-35.45454788208008 
         }
      },
      "usuario":{
         "_id":"5735087857249804c5ad91fd",
      }
   }
]
```

## Ejemplo de ejecucion
```
http://ec2-52-36-82-237.us-west-2.compute.amazonaws.com:9000/precios/precios_mas_bajos/573b57a7d3551c14b8a591f1
```