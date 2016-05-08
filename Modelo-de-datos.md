# Supermercados

```mongodb
{
	tipo: "Hipermercado",
	empresa: "COTO",
        telefono: "4248-3271",
	direccion:{
		calle: "Av. Hipólito Yrigoyen 6174", 
                localidad: "Remedios de Escalada",
                provincia: "Buenos Aires"
	},
	ubicacion: {
                "type": "Point",
                "coordinates": [
                         -2.5469,  
                         48.5917 
                ]
        }
}
```

# Productos

```mongodb
{
	ean: "",
	descripcion: "",
	categorias: []
}
```

# Precio

```mongodb
{
	importe: 15.45,
	ean: 7794000598522,
	descripcion: Sopa Knorr Quick
	fecha: 29/04/2016,
	supermercado: ObjectId(),
	registros: [ {
		timestamp: 24564564654,  
		usuario: ObjectId()  
        } ],
	geolocalizacion: {
		long: "",
		lat: ""
	}
}
```

Indice por **fecha**, **long**, **lat**, **ean**