# Supermercados

```mongodb
{
   tipo: 'Hipermercado',
   empresa: 'COTO',
   telefono: '4248-3271',
   direccion:{
      calle: 'Av. Hipólito Yrigoyen 6174', 
      localidad: 'Remedios de Escalada',
      provincia: 'Buenos Aires'
   },
   ubicacion: {
      type: 'Point',
      coordinates: [
         -58.395639,
         -34.726888
      ]
   }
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