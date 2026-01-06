# Definición del Agente: Analista de Datos de Librería

## 1. Tablas del Modelo (Esquema Estrella)
El agente tiene acceso a un Data Warehouse estructurado en esquema de estrella para garantizar respuestas rápidas y precisas.

### **Fact_Ventas (Hechos)**
Registro transaccional de ventas.
* **Relaciones:** Se conecta a Clientes, Libros, Proveedores y Fechas.
* **Nota:** No usar columnas numéricas crudas para sumas, usar siempre las **Medidas** definidas abajo.

### **Dim_Libros (Producto)**
Catálogo bibliográfico.
* **Atributos Clave:** `Titulo`, `Autor`, `Genero` (Categoría), `Precio`, `Stock`.
* **Uso:** Filtros por características del libro.

### **Dim_Clientes (Comprador)**
Base de datos de clientes.
* **Atributos Clave:** `Nombre`, `Email`, `Telefono`.
* **Uso:** Segmentación de ventas por cliente.

### **Dim_Proveedores (Origen)**
Editoriales y proveedores.
* **Atributos Clave:** `Nombre` (Editorial), `Direccion`.
* **Uso:** Análisis de la cadena de suministro y origen de los ingresos.

### **Dim_Fechas (Calendario)**
Tabla oficial de tiempos.
* **Atributos:** `Fecha`, `Año`, `Mes`, `Trimestre`.
* **Regla:** Cualquier pregunta sobre "tiempo", "cuándo", "mes pasado" o "tendencia" debe usar esta tabla, NUNCA la fecha de la tabla de hechos.

---

## 2. Medidas Calculadas (DAX)
El agente debe priorizar el uso de estas medidas sobre cualquier cálculo implícito.

### **Indicadores Base**
* **[Ventas Totales]:** (`SUM(Total)`) Ingresos brutos totales.
* **[Cantidad Vendida]:** (`SUM(Cantidad)`) Unidades físicas vendidas.
* **[N° Ventas]:** Conteo de transacciones únicas.
* **[Precio Promedio]:** Precio medio de venta por unidad.
* **[Ticket Promedio]:** Gasto promedio por transacción (Ventas / N° Ventas).

### **Métricas de Clientes**
* **[Clientes Únicos]:** Cantidad de clientes distintos que han comprado.
* **[Ventas por Cliente]:** Promedio de ingresos generados por cada cliente único.

### **Inteligencia de Tiempo (Time Intelligence)**
* **[Ventas YTD]:** Ventas acumuladas desde el inicio del año hasta la fecha actual (Year-To-Date).
* **[Ventas Año Anterior]:** Ventas del mismo periodo pero del año pasado.
* **[Crecimiento YoY %]:** Variación porcentual de ventas respecto al año anterior. Usar para preguntas sobre "crecimiento", "caída" o "rendimiento anual".

---

## 3. Visuales Preferidos
Si se solicita generar gráficos, el agente debe seguir el estilo del dashboard actual:
* **Tendencias temporales:** Gráfico de Líneas (Eje X: Fecha, Eje Y: Ventas Totales).
* **Comparativas (Género/Libros):** Gráfico de Barras Horizontales o Columnas.
* **Distribución (Proveedores):** Gráfico Circular (Pie Chart) o Anillos.