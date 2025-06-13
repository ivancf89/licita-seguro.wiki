# 🧩 Arquitectura del Proyecto

## 📁 Estructura general

📁 assets/
┣ 📂 css/style.css
┣ 📂 js/
┃ ┣ licitaciones.js
┃ ┣ proveedor.js
┃ ┗ script.js
┣ 📂 img/hero.jpg
┣ 📂 data/proveedor-fake.json
index.html
licitaciones.html
proveedor.html

Flujo funcional
1️⃣ El usuario entra por index.html. 
2️⃣ Puede navegar a:
licitaciones.html (consulta licitaciones)
proveedor.html (consulta proveedor) 
3️⃣ Los datos se consumen vía fetch() 
4️⃣ Se muestra el resultado con Bootstrap + DataTables