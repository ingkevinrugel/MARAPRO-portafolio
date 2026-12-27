<div align="center">

# MARAPRO

### Sistema de gestión para plantas procesadoras de camarón

**Sigue cada lote desde que se programa su llegada hasta que queda congelado y empacado.**

[El problema](#el-problema) · [Módulos](#módulos) · [Arquitectura](#arquitectura) · [Tecnologías](#tecnologías) · [Mi rol](#mi-rol)

</div>

> [!IMPORTANT]
> **Página de presentación.** MARAPRO pertenece a **Maramar S.A.** Es un proyecto de mi trabajo y tengo permiso para mencionarlo. El código es privado: aquí no hay código, capturas ni datos del sistema.

## El problema

En una planta procesadora de camarón, cada lote pasa por muchas manos: quien programa la materia prima, quien la recibe, quien revisa la calidad, quien la pesa y la clasifica, y quien la congela y la empaca. Si cada área lleva su registro por separado, cuesta saber en qué etapa está un lote, qué pasó antes y si los pesos cuadran.

MARAPRO reúne esos registros en un solo sistema. Cada etapa parte de lo que registró la anterior, así que la historia de un lote se puede seguir de principio a fin.

## Módulos

| Área | Qué cubre |
|---|---|
| **Abastecimiento** | Programación de la materia prima, transporte y órdenes de compra |
| **Recepción y calidad** | Entrada de los lotes a la planta y control de calidad |
| **Proceso** | Pesajes, descabezado y clasificación del producto |
| **Congelación y empaque** | Congelación, empaque y etiquetas |
| **Valor agregado** | Solicitudes de producto para las líneas de valor agregado |
| **Bodega** | Inventario de insumos y producto terminado con códigos QR, y pedidos de material |
| **Ventas y exportación** | Órdenes de venta y órdenes de producción |
| **Gestión** | Panel general, aprobaciones, reportes y notificaciones |

## Arquitectura

```mermaid
flowchart LR
    A["Administración<br/>y jefes de planta"] --> W["Aplicación web"]
    P["Personal de planta"] --> M["Aplicación móvil<br/>Android"]
    W --> API["API<br/>reglas de negocio"]
    M --> API
    API --> DB[("Base de datos")]
    API --> ERP["ERP de la empresa"]
    API --> B["Balanzas digitales"]
```

- **La aplicación web** sirve para gestionar, aprobar y consultar reportes.
- **La aplicación móvil** registra el trabajo en el lugar de la planta donde ocurre.
- **La API** atiende a las dos, concentra las reglas de negocio y se comunica con el ERP y las balanzas. Está organizada por capas, según Clean Architecture.

## Tecnologías

| Parte | Tecnologías |
|---|---|
| **Aplicación web** | React · Vite · Tailwind CSS |
| **Aplicación móvil** | React · Capacitor · Android |
| **API** | C# · ASP.NET Core |
| **Datos** | SQL Server · Entity Framework Core |
| **Integraciones** | SAP Business One · balanzas digitales |
| **Documentos y reportes** | Excel · PDF |

## Mi rol

Trabajé como **desarrollador principal**, junto con mi líder de proyecto, y participé en todo el ciclo del sistema:

- **Requisitos:** definición de lo que debía hacer el sistema.
- **Desarrollo:** aplicación web, aplicación móvil, API, base de datos e integración con el ERP y las balanzas.
- **Despliegue:** puesta en producción.
- **Soporte:** atención del sistema ya en uso.
