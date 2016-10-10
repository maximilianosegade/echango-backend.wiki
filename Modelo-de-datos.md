# Supermercados

```mongodb
{
	"_id" : ObjectId("57ba3478fa36d300c07f7387"),
	"zona" : "CAPITAL FEDERAL",
	"provincia" : "BUENOS AIRES",
	"id_interno" : "91",
	"nombre" : "ABASTO",
	"direccion" : "Agüero 616",
	"tipo" : "HIPER",
	"horario" : [
		"8:30 a 21:30",
		"8:30 a 21:30",
		"8:30 a 21:30",
		"8:30 a 21:30",
		"8:30 a 22:00",
		"8:30 a 22:00",
		"9:00 a 21:30"
	],
	"telefonos" : "4865-7515",
	"ubicacion" : {
		"type" : "Point",
		"coordinates" : [
			-34.602232,
			-58.411533
		]
	},
        "cadena" : "COTO" 
}
```

# Productos

```mongodb
{
	ean: '',
	descripcion: '',
	categorias: []
}
```

# Precio

```mongodb
{
        "_id" : ObjectId("573b4c52d3551c14b8a59191"),
        "fecha" : ISODate("2016-05-16T03:20:54.531Z"),
        "ean" : "4646565",
        "descripcion" : "Sopa",
        "importe" : 2015,
        "comercio" : ObjectId("5735087857249804c5ad91fc"),
        "usuario" : ObjectId("5735087857249804c5ad91fd"),
        "ubicacion" : {
                "type" : "Point",
                "coordinates" : [
                        -58.45454788208008,
                        -35.45454788208008
                ]
        }
}
```

Indice por **fecha**, **ean**, **ubicacion**:
```
db.precios.createIndex( { fecha: -1, ean: 1, ubicacion:"2dsphere"  } )
```
Referencia de Indices Geoespaciales: https://docs.mongodb.com/manual/core/2dsphere/