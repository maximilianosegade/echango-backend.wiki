# Supermercados

```mongodb
{
	empresa: "COTO",
	cuit: "",
	direccion:{
		calle: "Hipolito Irigoyen 4533",
	},
	geolocalizacion: {
		long: "",
		lat: ""
	}
}
```mongodb

# Productos

<code>
{
	ean: "",
	descripcion: "",	
}
</code>

# Precio

<code>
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
</code>

# Compra de usuario

<code>
{
	precio: ObjectId(),
	timestamp: 45646123121322,
	usuario: ObjectId()
}
</code>