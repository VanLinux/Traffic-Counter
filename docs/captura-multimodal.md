# Traffic Counter 1.0 — Captura multimodal y modificadores temporales

Fecha: 2026-12-06. Estado: especificación funcional, pendiente de implementación y pruebas.

## Objetivo
Aforo manual direccional y clasificado con operación a dos manos, sin cambiar de pantalla ni interrumpir la observación. Los dos modificadores centrales son requisitos de la versión de presentación, no mejoras futuras.

## Interacción
- Toque corto en una flecha: registra exactamente un evento de la categoría predeterminada, salvo si hay un modificador activo.
- Pulsación larga en una flecha: presenta un menú contextual de categorías habilitadas y compatibles con ese movimiento. Elegir una registra exactamente un evento; cancelar no registra nada. La pulsación larga nunca registra también el toque corto.
- Dos botones centrales M1 y M2, asignables independientemente a cualquier categoría habilitada (p. ej. bicicleta, peatón, autobús, motocicleta, camión).
- Al mantener un modificador presionado, cambia inmediatamente la categoría efectiva y la representación de todos los controles de captura compatibles. El botón no suma por sí mismo. Con otro dedo se pueden registrar varios movimientos sin soltarlo.
- Al levantar el dedo, cancelar el gesto, perder el foco o suspender la pantalla, regresar a la categoría predeterminada (o al otro modificador que permanezca presionado).
- Si ambos están presionados, prevalece el último activado; al soltarlo se recupera el otro. No existe combinación implícita de categorías.
- Capturar categoría efectiva y tiempo al iniciar el toque del movimiento; confirmar el evento al completar un toque válido. Así, soltar el modificador antes que el movimiento no cambia la clasificación. Un menú contextual explícito sustituye esa categoría.
- Mostrar icono de categoría, flecha pequeña de sentido y contador de la categoría activa; no depender solamente del color. Vibración breve configurable por cada registro confirmado.
- Alternativa accesible opcional: modo fijado explícito para operación con una sola mano, claramente indicado y con cancelación visible. El comportamiento predeterminado sigue siendo momentáneo.

## Configuración por estudio
- Catálogo editable: identificador estable, nombre, icono, color, tipo (vehicular, bicicleta, peatón u otro), estado habilitado.
- Seleccionar categoría predeterminada y asignaciones M1/M2. Ninguna asignación apunta a una categoría deshabilitada; advertir y pedir reasignación.
- Perfiles reutilizables: tránsito mixto, transporte público, movilidad activa, carga; permitir perfiles propios. Ejemplos iniciales, no categorías obligatorias.
- Intersección de 3 o 4 ramales, nombres y orientación, carriles de entrada/salida ajustables, movimientos permitidos y asignación a carril si el estudio lo requiere. Mantener identificadores estables.
- Para peatones, los botones muestran cruces configurados y sus sentidos; no inferir que un cruce peatonal equivale a un giro vehicular. Bicicletas pueden emplear movimientos vehiculares o infraestructura ciclista configurada. Ocultar/deshabilitar controles incompatibles sin generar eventos ficticios.
- Conservar configuración del estudio y su historial; cambios estructurales durante captura requieren pausa y no deben reinterpretar registros existentes.

## Persistencia e intercambio
Cada evento conserva ID, ID de estudio, instante UTC con precisión de milisegundos, zona horaria del estudio, acceso y destino o cruce/sentido, carril opcional, ID de categoría, y revisión de geometría. Deshacer revierte el último evento registrado sin modificar otros.
Exportar CSV de eventos, CSV agregado por intervalo y archivo .tcount versionado con configuración y eventos. HCNet Transport necesita un importador validado; .tcount no es todavía un .hcnet compatible.

## Criterios de aceptación
- [ ] 10 toques normales = 10 eventos de categoría base.
- [ ] Mantener M1, tocar 3 movimientos, soltar y tocar otro = 3 de M1 y 1 base.
- [ ] Repetir con M2 asignado a una categoría distinta y verificar contadores separados.
- [ ] Presionar ambos, soltar el último y después el primero: prioridad y restauración correctas.
- [ ] Soltar M1 antes del dedo del movimiento: se conserva categoría capturada al inicio.
- [ ] Cancelación, rotación, interrupción y multitáctil no dejan modificadores atascados ni producen eventos dobles.
- [ ] Pulsación larga y selección explícita genera 1 evento; cancelar genera 0.
- [ ] Cambiar composición y asignaciones en un nuevo estudio sin alterar los datos anteriores.
- [ ] Cruces peatonales y movimientos ciclistas conservan dirección y geometría propias.
- [ ] Carriles, categorías y movimientos deshabilitados se respetan.
- [ ] Verificar teléfono pequeño, teléfono moderno y tableta en ambas orientaciones, con botones táctiles amplios y sin desplazamiento durante la captura normal.
- [ ] Verificar persistencia local, deshacer y exportación con totales idénticos.
- [ ] Probar operación simultánea de dos dedos en dispositivos físicos Android; no basta una simulación de clics.

## Diseño
Interfaz Android nativa, limpia, de alto contraste; dos modificadores centrales visibles sin obstruir el esquema. Mantener compatibilidad con Android 7 (API 24), sin conexión. Los detalles de implementación, compilación y APK se validarán por separado.
