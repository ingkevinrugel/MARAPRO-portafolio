<div align="center">

# MARAPRO

### Sistema de gestión para plantas procesadoras de camarón

**Sigue cada lote desde que se programa su llegada hasta que queda congelado y empacado.**

[El problema](#el-problema) · [Mi rol](#mi-rol) · [Retos y soluciones](#retos-y-soluciones) · [Módulos](#módulos) · [Arquitectura](#arquitectura) · [Tecnologías](#tecnologías)

[English](README.md) · **Español**

</div>

> [!IMPORTANT]
> **Página de presentación.** MARAPRO pertenece a **Maramar S.A.** Es un proyecto de mi trabajo y tengo permiso para mencionarlo. El código es privado: aquí no hay código, capturas ni datos del sistema.

## El problema

En una planta procesadora de camarón, cada lote pasa por muchas manos: quien programa la materia prima, quien la recibe, quien revisa la calidad, quien la pesa y la clasifica, y quien la congela y la empaca. Si cada área lleva su registro por separado, cuesta saber en qué etapa está un lote, qué pasó antes y si los pesos cuadran.

MARAPRO reúne esos registros en un solo sistema. Cada etapa parte de lo que registró la anterior, así que la historia de un lote se puede seguir de principio a fin.

## Mi rol

Fui el **desarrollador principal**: hice casi todo el desarrollo, junto con mi líder de proyecto, y participé en todo el ciclo del sistema, desde los requisitos hasta el soporte.

- **Hice de principio a fin:** pesajes, descabezado, clasificación, congelación y empaque; órdenes de compra, de venta y de producción; pedidos de material, aprobaciones, reportes y la conexión con las balanzas digitales.
- **Amplié desde la base inicial:** programación, transporte, recepción y control de calidad.
- **Más allá del código:** definición de requisitos, puesta en producción y soporte del sistema en uso.

Mi líder de proyecto aportó la base inicial y el módulo de inventario de bodega.

## Retos y soluciones

| Reto | Cómo se resolvió |
|---|---|
| **Pesos confiables** | Las aplicaciones leen el peso en vivo de las balanzas digitales y calculan el peso por clase y los rendimientos. |
| **Etapas en orden** | Un lote solo avanza cuando la etapa anterior cumple sus condiciones, como un control de calidad aceptado. |
| **Aprobaciones con historial** | Un registro rechazado se puede volver a enviar a aprobación, y el motivo del rechazo queda guardado. |
| **Sin registros a medias** | Las operaciones que tocan varios registros a la vez, como recibir un lote, se guardan completas o no se guardan. |
| **Sin doble digitación en el ERP** | Las órdenes de compra, de venta y de producción se crean en el ERP desde MARAPRO, sin volver a escribirlas. |
| **Ventas en dos idiomas** | Las órdenes de venta se pueden revisar y exportar a PDF en español o en inglés. |

## Módulos

| Área | Qué cubre |
|---|---|
| **Abastecimiento** | Programación de la materia prima, transporte y órdenes de compra |
| **Recepción y calidad** | Entrada de los lotes a la planta y control de calidad |
| **Proceso** | Pesajes, descabezado y clasificación del producto |
| **Congelación y empaque** | Congelación con registro de temperaturas, empaque con escaneo de códigos, y etiquetas |
| **Valor agregado** | Solicitudes de producto para las líneas de valor agregado |
| **Bodega** | Inventario de insumos y producto terminado con códigos QR, y pedidos de material |
| **Ventas y exportación** | Órdenes de venta y órdenes de producción |
| **Gestión** | Panel general, aprobaciones, reportes y notificaciones |

## Arquitectura

![Diagrama: administración y jefes de planta usan la aplicación web, y el personal de planta usa la aplicación móvil Android. Ambas se conectan a la API, que se conecta con la base de datos, el ERP de la empresa y las balanzas digitales.](docs/img/arquitectura.png)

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
| **Documentos y reportes** | Excel · PDF · gráficos hechos a medida |
