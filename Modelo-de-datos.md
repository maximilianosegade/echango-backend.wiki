Supermercados:
--------------
<code>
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
</code>
Productos:
----------
{
	ean: "",
	descripcion: "",	
}

Precio:
-------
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

Compra de usuario:
--------------------
{
	precio: ObjectId(),
	timestamp: 45646123121322,
	usuario: ObjectId()
}