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
	fecha: 29/04/2016,
	supermercado: ObjectId(),
	producto: ObjectId(),
	geolocalizacion: {
		long: "",
		lat: ""
	}
}
```

Indice por **fecha**, **long**, **lat**, **producto**

# Compra de usuario

```mongodb
{
	precio: ObjectId(),
	timestamp: 45646123121322,
	usuario: ObjectId()
}
```