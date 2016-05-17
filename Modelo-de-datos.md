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
        "_id" : ObjectId("57350dbba7a4844543fe44be"),
        "fecha" : ISODate("2016-05-12T23:11:52.936Z"),
        "ean" : "573401b762c3640afc481829",
        "descripcion" : "Sopa Knorr Quick",
        "importe" : "16.85",
        "comercios" : ObjectId("5735087857249804c5ad91fc"),
        "usuario" : ObjectId("5735087857249804c5ad91fe"),
        "ubicacion" : {
                "type" : "Point",
                "coordinates" : [
                        "-58.395639",
                        "-34.726888"
                ]
        }
}
```

Indice por **fecha**, **ean**, **ubicacion**:
```
db.precios.createIndex( { fecha: -1, ean: 1, ubicacion:"2dsphere"  } )
```