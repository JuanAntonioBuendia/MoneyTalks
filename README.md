# MoneyTalks

**MoneyTalks, Para llegar a final de mes!**

[Read in English](README.en.md)

MoneyTalks es una aplicación ligera para Android, 100% offline y construida con Kotlin y Jetpack Compose, pensada para registrar gastos diarios en segundos y controlar el presupuesto por ciclos.

## Descarga

Descarga el APK más reciente desde la sección de [Releases](../../releases) de este repositorio.

El código fuente no se publica en este repositorio; este espacio se usa exclusivamente para distribuir las compilaciones instalables y el registro de versiones.

## Funciones

### Registro rápido de gastos
- Al abrirse, enfoca automáticamente el campo numérico y despliega el teclado estrictamente numérico.
- Diseño pensado para usar con una sola mano: campo numérico, botones altos acumulativos (`+200`, `+500`, `+1.000`, `+2.000`, `+2.500`, `+5.000`, `+10.000`, `+20.000`) y botón de guardado en la zona inferior.
- Categoría predeterminada preseleccionada para registrar en un toque y campo de nota corta opcional.

### Presupuesto por ciclos y bóveda de espera
- Ciclos manuales adaptados a ingresos que llegan en fechas variables o en varios pagos, sin depender rígidamente del calendario.
- Barra horizontal segmentada interactiva que muestra en tiempo real la porción asignada a cada categoría.
- Sliders con precisión del 1% y tope automático en el 100%, mostrando el porcentaje y su equivalente en dinero.
- Bóveda de espera para guardar pagos adelantados destinados al próximo ciclo sin afectar el presupuesto actual.
- Arrastre automático del sobrante positivo más el dinero en bóveda al cerrar el ciclo actual e iniciar uno nuevo.

### Historial de compras y compactación a 90 días
- Tarjeta superior con el avance del ciclo actual por categoría (gastado frente a presupuestado y porcentaje consumido) con alertas visuales de color (verde menos de 75%, naranja entre 75% y 99%, rojo 100% o más; las categorías de ahorro no marcan alerta roja).
- Filtros rápidos (`Ciclo`, `Hoy`, `7 días`) y selector visual nativo de rango de fechas.
- Edición de monto, categoría o nota, y eliminación tocando cualquier compra reciente.
- Compactación automática de gastos mayores a 90 días en resúmenes mensuales ligeros dentro de la pestaña `Archivo (+90d)`, reduciendo el espacio ocupado sin perder el desglose por categorías ni la cantidad de compras.

### Administrador de categorías
- Crear, editar y eliminar categorías de forma segura desde Configuración.
- Nombres personalizados de hasta 50 caracteres con contador en vivo.
- 18 variantes de color entre familias roja, azul, verde, naranja, morada y neutra.
- Opción para marcar una categoría como ahorro o inversión.
- Eliminación lógica que conserva los registros históricos y libera el porcentaje que ocupaba en el presupuesto.

### Apariencia, idioma y respaldos
- Switch de Modo oscuro instantáneo guardado localmente.
- Interfaz bilingüe dinámica (Español e English) sin reiniciar la Activity; tocar el idioma ya activo ejecuta una animación sutil de sacudida.
- Almacenamiento local offline con SQLite de Android (sin internet, sin cuentas y sin anuncios).
- Exportación e importación completa en JSON que restaura la app de forma idéntica (ajustes, tema, idioma, categorías activas y eliminadas, ciclos, porcentajes, bóveda, gastos y archivos compactados).

## Capturas de pantalla

![Registro rápido](docs/screenshots/quick-add.png)
![Registro rápido](docs/screenshots/quick-add0.png)
![Historial](docs/screenshots/history.png)
![Presupuesto](docs/screenshots/budget.png)
![Configuración](docs/screenshots/settings.png)


## Apoyo

Si te gusta MoneyTalks y quieres apoyar el proyecto, puedes invitarme a un café en Ko-fi:

[https://ko-fi.com/deluxoss](https://ko-fi.com/deluxoss)
