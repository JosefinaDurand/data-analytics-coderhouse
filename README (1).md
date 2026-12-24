# RetailPro | Proyecto de Data Analytics

Proyecto integrador desarrollado por **Josefina Durand** para el curso **Data Analytics de Coderhouse (2026)**. El objetivo es preparar información comercial confiable de una distribuidora de tecnología y facilitar el análisis de ventas, productos y clientes.

## Qué se analiza
- Facturación y cantidad de pedidos por período.
- Productos que generan mayores ingresos y diferencias entre unidades vendidas y facturación.
- Clientes recurrentes y comportamiento comercial.
- Modelo de datos en Power BI con medidas DAX para comparaciones temporales.

## Herramientas utilizadas
- **SQL Server** y editor SQL (consultas T-SQL: `JOIN`, `GROUP BY`, `TOP`, agregaciones).
- **Power BI Desktop**, **Power Query (M)** y **DAX**.
- **GitHub** para versiones y documentación.
- **ChatGPT** como apoyo de documentación, con verificación manual de cifras y decisiones.

## Estructura de este repositorio
- `Modulo_4_SQL/`: consultas y archivos del bloque SQL (consultas de negocio y relaciones).
- `Modulo_6_ETL/`: trabajo de limpieza y transformación en Power BI.
- `Modulo_8_Modelo_DAX/`: modelo con cuatro relaciones activas, tabla de fechas y medidas DAX. Contiene `Durand_Josefina_Checkpoint2.pbix`.
- `RetailPro/`: materiales del proyecto RetailPro.

La estructura corresponde a las carpetas visibles en el repositorio en diciembre de 2026. Verificá el nombre exacto de cada archivo SQL dentro de la carpeta antes de ejecutarlo.

## Cómo ejecutar y revisar los scripts SQL
1. Descargá el repositorio desde **Code > Download ZIP** o usá `git clone https://github.com/JosefinaDurand/data-analytics-coderhouse.git`.
2. Abrí el archivo de creación y carga de la base **Ventas_Tech_DB** en un editor conectado a **SQL Server**. Revisá el nombre de la instancia y que tengas permiso para crear bases de datos.
3. Ejecutá primero el script de creación/carga y revisá los mensajes para confirmar que terminó sin errores.
4. Abrí las consultas de negocio del Módulo 4 (por ejemplo, `m4_consultas_negocio.sql` si ese es el nombre descargado) y ejecutá cada `SELECT` sobre `Ventas_Tech_DB`.
5. Para las consultas con `JOIN`, comprobá los campos de unión y compará la cantidad de filas con la consulta original antes de cambiar los tipos de unión.
6. Para abrir el modelo de Power BI, descargá el `.pbix` del Módulo 8 y abrilo con **Power BI Desktop en Windows**. Si alguna fuente conserva una ruta local, actualizala desde **Transformar datos > Configuración de origen de datos**.

## Un ejemplo de validación
En la ejecución conservada de la **Pre-entrega 4**, la consulta del mes 3 devolvió **6.444,00** de facturación en **10 pedidos**, con ticket promedio **644,40**. El cálculo comprobable es `6444 / 10 = 644,40`. Corresponde a esa consulta y a ese conjunto de datos, **no** al total del modelo posterior de Power BI.

## Criterio de calidad y uso de IA
La IA se empleó para proponer una redacción y revisar el SQL, no para crear resultados comerciales. Las conclusiones se contrastaron con las salidas capturadas de las consultas. No deben extrapolarse tendencias a partir de un solo mes ni tratar una sugerencia de optimización como mejora medida sin comparar planes de ejecución.

## Autora
**Josefina Durand** · Coderhouse · 2026
