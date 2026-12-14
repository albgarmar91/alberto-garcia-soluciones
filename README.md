# Alberto García · Soluciones digitales

Página comercial de una sola página para negocios locales que no quieren perder clientes, publicada en https://alberto-garcia-soluciones.pages.dev. Presenta dos servicios:

1. **Clínicas veterinarias independientes**: seguimiento de vacunas, desparasitaciones y revisiones vencidas; avisos aprobados por la clínica, un recordatorio a quien no responde y registro de las citas confirmadas tras el aviso. Pack de 90 días: 300 € en dos pagos de 150 €, sin suscripción inicial ni renovación automática, impuestos no incluidos. Continuidad opcional posterior: 40 €/mes.
2. **Reformas y oficios del hogar**: sistema de solicitudes de presupuesto por WhatsApp, página orientada a pedir presupuesto, registro y seguimiento de solicitudes y presupuestos pendientes, y petición de reseñas. Pack de 90 días: 400 € en dos pagos de 200 €, sin suscripción inicial ni renovación automática, impuestos no incluidos. Continuidad opcional posterior: 40 €/mes. Cuesta algo más porque incluye construir la página de solicitudes.

> Estado: página comercial y portfolio público. No se muestran clientes ni resultados que no existan.

## Problema común

Negocios locales pierden clientes por seguimiento débil: vencimientos que no se avisan, solicitudes que llegan desordenadas por WhatsApp, presupuestos que nadie persigue y reseñas que no se piden. La propuesta es un servicio hecho por una persona, con proceso claro y sin obligar al negocio a cambiar sus herramientas principales.

## Qué muestra esta página

- Propuesta de valor genérica con dos caminos por sector.
- Tarjeta de ejemplo de seguimiento con casos de ambos sectores.
- Dos tarjetas de servicio con problema, incluidos, pack de 90 días y botón de WhatsApp con mensaje prellenado.
- La imagen de la tarjeta veterinaria enlaza a la [demo interactiva](demo/recall-veterinario.html), que se servirá en `https://alberto-garcia-soluciones.pages.dev/demo/recall-veterinario.html` al publicarse en `main`.
- Proceso común en 4 pasos.
- Preguntas frecuentes, aviso legal y privacidad/cookies.
- Contacto directo por WhatsApp y correo, además de LinkedIn y GitHub.

## Decisiones de diseño

- **Paleta empresarial sobria**: blanco cálido, azul marino y azul de confianza, con verde azulado solo en botones de WhatsApp.
- **Un solo canal protagonista**: WhatsApp como acción principal y correo como secundario.
- **Móvil primero**: cabecera compacta para que titular y llamada a la acción entren en la primera pantalla.
- **Sin prueba social inventada**: no hay testimonios, logos ni cifras de resultados porque aún no existen.

## Tecnología

- HTML, CSS y JavaScript en un único `index.html`, sin dependencias de servidor.
- Diseño responsive y modo oscuro.
- Alojada como sitio estático gratuito en Cloudflare Pages, conectado a este repositorio: cada cambio en `main` se publica solo.
- Tarjeta de vista previa al compartir (`compartir.jpg`, 1200×630) enlazada con etiquetas Open Graph, para que el enlace se vea con imagen en WhatsApp y LinkedIn.

## Contacto

- WhatsApp: 618 042 975
- Correo: albertogarciasoluciones@gmail.com
- LinkedIn: https://www.linkedin.com/in/alberto-garc%C3%ADa-mart%C3%ADnez-5305b7113/
- GitHub: https://github.com/albgarmar91

## Condiciones del pack de 90 días mostradas en la web

- Pack inicial de 90 días, sin suscripción inicial ni renovación automática.
- Veterinarias: 300 € en dos pagos de 150 €; reformas: 400 € en dos pagos de 200 €. Impuestos no incluidos.
- En veterinarias, incluye tres revisiones mensuales y un recordatorio a quien no responda a cada aviso; se registran las respuestas y las citas confirmadas tras el aviso.
- Segundo pago ligado a hito: primer informe entregado en veterinarias; página publicada y seguimiento activo en reformas.
- Al día 90, con informe final, el cliente decide si continúa mes a mes: 40 €/mes en veterinarias y 40 €/mes en reformas, sin permanencia y con cancelación de 15 días.
- Garantía de proceso, no de resultados: devolución de la parte no ejecutada si no se entrega lo prometido en el plazo acordado; sin prometer clientes, citas ni ingresos.
- Si continúa los 9 meses restantes del primer año: 660 € en veterinarias y 760 € en reformas, impuestos no incluidos.
- Volumen incluido y costes de terceros definidos en la página para acotar el servicio manual.

## Pendiente

- Completar datos fiscales del aviso legal cuando se formalice el alta de actividad, antes de difusión comercial amplia.
- Actualizar este README con resultados anonimizados cuando existan clientes reales y permiso para contarlos.
