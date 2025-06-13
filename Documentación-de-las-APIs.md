# 🔌 APIs Usadas

## 📘 API oficial: Mercado Público

**Licitaciones:**  
https://api.mercadopublico.cl/servicios/v1/publico/licitaciones.json?fecha=DDMMAAAA&estado=ESTADO&ticket=API_KEY


**Buscar Proveedor por RUT:**  
https://api.mercadopublico.cl/servicios/v1/Publico/Empresas/BuscarProveedor?rutempresaproveedor=RUT&ticket=API_KEY


## 🔁 API de respaldo

Usada cuando la oficial no responde:

https://clinicatecnologica.cl/ipss/api/mercadoPublico/resultado.json


## 🧠 ¿Cómo funciona?

1️⃣ Se intenta llamar a la API oficial.  
2️⃣ Si falla → Se usa el JSON de respaldo.  
3️⃣ La respuesta se muestra con **DataTables**.  