# Supermercados

```mongodb
{
	sucursal: "",
	tipo: "Hipermercado",
	empresa: "Carrefour",
	cuit: "",
	direccion:{
		calle: "Hipolito Irigoyen 4533",
	},
	geolocalizacion: {
		long: "",
		lat: ""
	}
}
```

# Productos

```mongodb
{
	ean: "",
	descripcion: "",	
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
	producto: ObjectId(),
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