Markdown
# RetailPro - Proyecto de Análisis de Datos en SQL Server

## Descripción del Proyecto
RetailPro es una solución de analítica de datos enfocada en el procesamiento, integración y análisis de ventas omnicanal (Presencial y Online). El proyecto consolida datos transaccionales para evaluar el rendimiento comercial, analizar la recurrencia de clientes, detectar estacionalidad y optimizar consultas mediante SQL Server.

## Estructura del Repositorio
RetailPro/
├── sql/
│   ├── M4_consultas_comerciales/
│   └── M5_optimizacion_vistas/
└── README.md

## Herramientas Utilizadas
- **Gestor de BD:** Microsoft SQL Server
- **IDE:** SQL Server Management Studio (SSMS) / Azure Data Studio
- **Lenguaje:** T-SQL (Transact-SQL)
- **Control de Versiones:** Git & GitHub

## Prerrequisitos y Ejecución

### Prerrequisitos
- Microsoft SQL Server 2016 o superior.
- Base de datos `RetailProDB` creada con las tablas: `ventas_presencial`, `ventas_online`, `clientes`, `productos` y `territorios`.

### Pasos de Ejecución
1. Clonar el repositorio.
2. Abrir SSMS y conectarse a la instancia de SQL Server.
3. **Optimización previa (Recomendado):** Crear los índices sugeridos en las claves foráneas para mejorar el rendimiento de los JOINs:
   ```sql
   CREATE NONCLUSTERED INDEX IX_ventas_presencial_FKs 
   ON dbo.ventas_presencial (cliente_id, producto_id, territorio_id)
   INCLUDE (fecha, cantidad, precio_unitario, monto_total)
