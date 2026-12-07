# Prueba con 10 correos reales

Prueba de punta a punta del flujo `CorreoIA` (07/12/2026): se enviaron 10 correos desde una cuenta de Gmail a la cuenta de triaje, con el flujo activo, y se guardó lo que respondió. Los correos y los datos de contacto son ficticios; las direcciones y nombres de las cuentas se reemplazaron.

Las respuestas tal como llegaron (HTML) están en [`respuestas_html/`](respuestas_html/).

## Resumen

| # | Asunto | Área esperada | Área obtenida | Datos completos | Respondió |
|---|---|---|---|---|---|
| 1 | cotizacion de licencias | Ventas | Ventas | Sí | Sí |
| 2 | precios | Ventas | Ventas | No | Sí |
| 3 | error al iniciar sesion | Soporte | Soporte | Sí | Sí |
| 4 | no funciona | Soporte | Soporte | No | Sí |
| 5 | factura FV-2048 | Facturacion | Facturacion | No | Sí |
| 6 | pago no reflejado | Facturacion | Facturacion | Sí | Sí |
| 7 | postulacion auxiliar contable | RRHH | RRHH | No | Sí |
| 8 | Request for quote | Ventas | Ventas | Sí | Sí |
| 9 | 50 % de descuento en Black Friday | Ninguna | Ninguna | No | No |
| 10 | feliz navidad | Ninguna | Ninguna | No | No |

Los 10 correos quedaron en el área correcta, el PDF de la factura se leyó bien y los correos de publicidad y saludo no se respondieron.

## Observaciones

- **Saludo con código (correos 2 y 4):** en las respuestas que piden datos faltantes, el saludo salió como texto de código (`{{ $('Metadatos del Mensaje')... }}`), ya que el prompt del agente redactor no evaluaba las variables. Se corrigió después de esta prueba.
- **Soporte (correo 3):** el saludo usa el correo del usuario en lugar del nombre.
- **Factura (correo 5):** el PDF traía el NIT del proveedor, sin embargo el agente lo pidió como dato faltante.
- **Inglés (correo 8):** el correo llegó en inglés y la respuesta salió en español.
- **Durante la prueba** se corrigieron dos fallas del flujo: el nodo de respuesta perdía el ID del correo después del agente (Gmail respondía "Invalid id value"), y el disparador podía leer correos enviados por la misma cuenta.

## Correos y respuestas

### 1. cotizacion de licencias

**Área esperada:** Ventas · **Área obtenida:** Ventas · **Adjunto:** No · **Datos completos:** Sí

**Correo enviado:**

> Buenos días,
> 
> Somos la empresa Distribuciones El Roble SAS y necesitamos una cotización
> de 20 licencias anuales de su software de facturación, con instalación
> incluida.
> 
> Mi nombre es Carolina Ríos, soy la jefe de compras. Mi teléfono es 310 555
> 0198.
> 
> Quedo atenta.

**Respuesta del flujo** ([ver HTML](respuestas_html/01_cotizacion_de_licencias.html)):

> SOLUCIONES TEC
> 
> Departamento de Ventas
> 
> Estimado(a) Carolina Ríos,
> 
> Hemos recibido y validado con éxito la totalidad de los datos para su solicitud
> de la empresa Distribuciones El Roble SAS.
> 
> RESUMEN DE LA SOLICITUD REGISTRADA
> 
>  * Producto o servicio: 20 licencias anuales de su software de facturación, con
>    instalación incluida
>  * Alcance / Necesidad: Necesitan una cotización de 20 licencias anuales de
>    software de facturación con instalación incluida.
>  * Empresa: Distribuciones El Roble SAS
> 
> Para revisar las alternativas técnicas, evaluar los tiempos de entrega y
> presentarle una propuesta personalizada, le invitamos a seleccionar el día y la
> hora que mejor se acomoden a su agenda vía Google Meet:
> 
> 📅 Agendar Reunión por Google Meet
> [https://calendar.app.google/xDiptT2GrrACirk56]
> 
> Nota: Al seleccionar el horario en el enlace, Google Calendar creará
> automáticamente el enlace de Google Meet y enviará la confirmación a su correo.
> 
> Quedamos atentos a su reserva.
> 
> Atentamente,
> Equipo Comercial
> Soluciones Tec

### 2. precios

**Área esperada:** Ventas · **Área obtenida:** Ventas · **Adjunto:** No · **Datos completos:** No (faltan: producto_o_servicio, nombre_contacto, descripcion_necesidad)

**Correo enviado:**

> Hola, ¿cuánto cuesta el servicio?

**Respuesta del flujo** ([ver HTML](respuestas_html/02_precios.html)):

> SOLUCIONES TEC | DEPARTAMENTO DE VENTAS
> 
> Estimado(a) {{ $('Metadatos del Mensaje').first().json.From }},
> 
> Hemos recibido su amable solicitud y le agradecemos su interés en nuestros
> servicios. Con el propósito de brindarle una cotización precisa y la mejor
> atención posible, necesitamos complementar algunos datos que no se encontraban
> en su mensaje inicial.
> 
> Su mensaje original:
> 
> "{{ $('Metadatos del Mensaje').first().json.snippet }}"
> 
> 
> INFORMACIÓN REGISTRADA
> 
> Actualmente hemos registrado los siguientes datos de su contacto:
> 
>  * Correo electrónico de origen: {{ $('Metadatos del Mensaje').first().json.From
>    }}
> 
> (Aún no hemos recibido datos adicionales en su primer mensaje).
> 
> 
> REQUISITOS INDISPENSABLES PENDIENTES
> 
> Para poder procesar su cotización y ofrecerle una propuesta adecuada, por favor
> compártanos los siguientes detalles obligatorios:
> 
>  * Producto o servicio: Indíquenos específicamente en cuál de nuestras
>    soluciones está interesado.
>  * Nombre de contacto: Cómo prefiere que nos dirijamos a usted.
>  * Descripción de la necesidad: Un breve detalle sobre el objetivo o
>    requerimiento que desea cubrir.
> 
> 
> INFORMACIÓN ADICIONAL SUGERIDA
> 
> Datos opcionales que nos permiten brindarle una asesoría más ágil y ajustada a
> su medida:
> 
>  * Empresa: Nombre de su organización (si aplica).
>  * Identificación fiscal / NIT: Para gestionar futuras facturas de manera
>    oportuna.
>  * Presupuesto estimado: Nos ayuda a perfilar la mejor opción dentro de su rango
>    de inversión.
> 
> Nota: Estos campos opcionales no frenan su proceso, pero enriquecen
> significativamente la solución que podemos ofrecerle.
> 
> Puede responder directamente a este correo completando los datos solicitados y
> con gusto avanzaremos en su requerimiento.
> 
> Atentamente,
> Equipo de Soluciones Tec

### 3. error al iniciar sesion

**Área esperada:** Soporte · **Área obtenida:** Soporte · **Adjunto:** No · **Datos completos:** Sí

**Correo enviado:**

> Buenas tardes,
> 
> Desde ayer no puedo entrar a la plataforma. Mi usuario es
> mgomez@ferreteriaelsol.com y al poner la contraseña sale el mensaje "Error
> 403: acceso denegado". Ya intenté desde otro computador y otro navegador y
> pasa lo mismo.
> 
> Soy Mario Gómez, de Ferretería El Sol. Mi celular es 315 555 0142.
> 
> Gracias.

**Respuesta del flujo** ([ver HTML](respuestas_html/03_error_al_iniciar_sesion.html)):

> SOLUCIONES TEC
> 
> Centro de Soporte Técnico y Operaciones
> 
> Estimado(a) mgomez@ferreteriaelsol.com,
> 
> Confirmamos la recepción de su reporte de incidencia técnica. La información
> suministrada ha sido validada satisfactoriamente y su caso ha ingresado a
> nuestra cola de atención prioritaria.
> 
> DETALLE DE LA INCIDENCIA REGISTRADA
> 
>  * Contacto: mgomez@ferreteriaelsol.com
>  * Teléfono asociado: 315 555 0142
>  * Descripción del fallo: No puede entrar a la plataforma desde ayer; al poner
>    la contraseña sale el mensaje Error 403: acceso denegado. Probado en otro
>    computador y navegador con el mismo resultado.
>  * Estado inicial: En triaje e investigación técnica
> 
> Tiempo estimado de respuesta:
> Un especialista de nuestro equipo de ingeniería revisará los logs del servicio y
> se comunicará directamente con usted en un lapso aproximado de 10 a 15 minutos
> vía telefónica o por este mismo medio para brindarle diagnóstico y solución.
> 
> Si dispone de capturas de pantalla o información adicional sobre la falla, puede
> responder directamente a este correo adjuntando el material para anexarlo a su
> expediente.
> 
> Atentamente,
> Mesa de Ayuda Técnica
> Soluciones Tec

### 4. no funciona

**Área esperada:** Soporte · **Área obtenida:** Soporte · **Adjunto:** No · **Datos completos:** No (faltan: usuario_contacto, celular)

**Correo enviado:**

> no me funciona, ayuda por favor

**Respuesta del flujo** ([ver HTML](respuestas_html/04_no_funciona.html)):

> SOLUCIONES TEC | DEPARTAMENTO DE SOPORTE
> 
> Estimado(a) {{ $('Metadatos del Mensaje').first().json.From }},
> 
> Gracias por ponerse en contacto con nosotros. Hemos recibido su requerimiento y
> queremos brindarle la mejor asistencia posible para resolver su inconveniente a
> la mayor brevedad.
> 
> Extracto de su mensaje:
> 
> "{{ $('Metadatos del Mensaje').first().json.snippet }}"
> 
> Información que hemos registrado de su mensaje:
> 
>  * descripcion_fallo: no le funciona, pide ayuda por favor
> 
> Requisitos indispensables pendientes:
> 
> Para poder gestionar su caso adecuadamente y ponernos en contacto con usted,
> necesitamos que nos proporcione los siguientes datos obligatorios:
> 
>  * usuario_contacto: Nombre de la persona que solicita el soporte.
>  * celular: Número telefónico para comunicarnos de forma directa en caso de ser
>    necesario.
> 
> Datos opcionales sugeridos:
> 
> Datos opcionales que nos permiten brindarle una asesoría más ágil y ajustada a
> su medida:
> 
>  * captura_logs: Imágenes o registros de error.
>  * pasos_reproducir: Detalle de cómo se origina la falla.
>  * impacto: Nivel de afectación en su operación.
> 
> Nota: Estos campos opcionales no frenan su proceso, pero enriquecen la solución.
> 
> Puede responder directamente a este correo completando los datos pendientes para
> dar continuidad inmediata a su solicitud.
> 
> Atentamente,
> Equipo de Soluciones Tec

### 5. factura FV-2048

**Área esperada:** Facturacion · **Área obtenida:** Facturacion · **Adjunto:** Sí (PDF) · **Datos completos:** No (faltan: identificacion_tercero)

**Correo enviado:**

> Buenas tardes,
> 
> Adjunto la factura FV-2048 de Suministros Andinos SAS por las licencias y
> el soporte del mes de diciembre, por un total de 3.927.000 pesos. Vence el
> 31/12/2026.
> 
> Quedo atento a la confirmación de recibido.
> 
> Andrés Castaño
> Cartera, Suministros Andinos SAS
> Tel. 604 555 0177

**Respuesta del flujo** ([ver HTML](respuestas_html/05_factura_fv_2048.html)):

> SOLUCIONES TEC | DEPARTAMENTO DE FACTURACION
> 
> Estimado(a) Andrés Castaño,
> 
> Agradecemos se haya comunicado con nosotros. Hemos recibido exitosamente su
> solicitud y el archivo adjunto correspondiente.
> 
> Extracto de su mensaje:
> Correo de Andrés Castaño (Suministros Andinos SAS) adjuntando la factura FV-2048
> por valor de 3.927.000 COP correspondiente a licencias y soporte.
> Información registrada correctamente:
>  * Tipo de trámite: Factura de venta
>  * Número de documento: FV-2048
>  * Valor total: 3.927.000 COP
> 
> Requisitos indispensables pendientes:
> 
> Para poder procesar y registrar adecuadamente su solicitud en nuestro sistema,
> necesitamos que por favor nos proporcione el siguiente dato obligatorio:
> 
>  * Identificación del tercero (NIT o Cédula): Necesario para asociar
>    correctamente la factura en nuestra base de datos contable.
> 
> Datos opcionales sugeridos:
> 
> Datos opcionales que nos permiten brindarle una asesoría más ágil y ajustada a
> su medida:
> 
>  * Concepto detallado: Breve descripción del servicio o producto (si desea
>    complementar).
>  * Soporte de pago o entrega: Documentación adicional relacionada con la
>    transacción.
> 
> Nota: Estos campos opcionales no frenan el proceso principal, pero enriquecen y
> agilizan la gestión de su requerimiento.
> 
> Puede responder directamente a este correo completando la información pendiente
> mencionada anteriormente para continuar con el trámite.
> 
> Atentamente,
> Equipo de Soluciones Tec

### 6. pago no reflejado

**Área esperada:** Facturacion · **Área obtenida:** Facturacion · **Adjunto:** No · **Datos completos:** Sí

**Correo enviado:**

> Buenos días,
> 
> El 28/11/2026 pagué la factura FV-1985 por transferencia, pero en el portal
> todavía me aparece la deuda pendiente.
> 
> Soy Laura Pineda, de Panadería La Espiga. NIT 901.222.333-1. Teléfono 312
> 555 0110.
> 
> Agradezco revisar.

**Respuesta del flujo** ([ver HTML](respuestas_html/06_pago_no_reflejado.html)):

> DEPARTAMENTO DE CONTABILIDAD Y FACTURACIÓN
> 
> Confirmación de Radicación y Validación Documental
> 
> Estimado(a) Proveedor / Colaborador,
> 
> Confirmamos la recepción de su documento tributario. La documentación
> obligatoria ha sido validada satisfactoriamente y ha ingresado formalmente a
> nuestro flujo de radicación contable.
> 
> DETALLE DEL DOCUMENTO RADICADO
> 
>  * Tipo de trámite: pago no reflejado / transferencia
>  * Tercero / Emisor: 901.222.333-1 (NIT)
>  * Referencia / Fecha: FV-1985
>  * Concepto: Pago de factura FV-1985
>  * Valor total: Según factura adjunta
> 
> Tiempo estimado de respuesta y causación:
> Su soporte ha sido turnado al área de causación y tesorería. En un plazo máximo
> de 3 días hábiles recibirá la confirmación de aprobación contable o la
> programación respectiva de pago.
> 
> Por favor conserve este correo como constancia de recepción. Si requiere
> realizar alguna aclaración sobre notas crédito o soporte adicional, puede
> responder directamente a este hilo.
> 
> Atentamente,
> Gestión de Cuentas por Pagar
> Área Contable y Financiera

### 7. postulacion auxiliar contable

**Área esperada:** RRHH · **Área obtenida:** RRHH · **Adjunto:** No · **Datos completos:** No (faltan: archivo_cv_adjunto)

**Correo enviado:**

> Cordial saludo,
> 
> Me postulo a la vacante de auxiliar contable. Soy tecnóloga en contabilidad
> y tengo 3 años de experiencia en conciliaciones bancarias y facturación
> electrónica.
> 
> Mi nombre es Daniela Torres, mi celular es 318 555 0163 y vivo en Manizales.
> 
> Agradezco la atención prestada.

**Respuesta del flujo** ([ver HTML](respuestas_html/07_postulacion_auxiliar_contable.html)):

> SOLUCIONES TEC
> 
> Departamento de RRHH
> 
> Estimado(a) Daniela Torres,
> 
> Agradecemos su interés en formar parte de nuestro equipo. Hemos recibido
> correctamente su solicitud para la vacante en nuestra organización.
> 
> Mensaje original recibido:
> 
> "Daniela Torres se postula a la vacante de auxiliar contable con 3 años de
> experiencia, compartiendo su número de celular y ubicación, pero sin adjuntar el
> archivo de su hoja de vida."
> 
> Información registrada exitosamente:
> 
>  * nombre_candidato: Daniela Torres
>  * canal_contacto: 318 555 0163
>  * cargo_interes: auxiliar contable
>  * experiencia: 3 años en conciliaciones bancarias y facturación electrónica
> 
> Requisitos indispensables pendientes:
> 
> Para poder avanzar formalmente en el proceso de selección y evaluar su perfil de
> manera integral, necesitamos que nos proporcione el siguiente detalle:
> 
>  * archivo_cv_adjunto: Por favor, adjunte su hoja de vida actualizada en formato
>    PDF o Word respondiendo a este mensaje.
> 
> Datos opcionales que nos permiten brindarle una asesoría más ágil y ajustada a
> su medida:
> 
> Le recordamos que los siguientes campos no frenan su proceso si decide no
> suministrarlos, pero enriquecen significativamente nuestra evaluación:
> 
>  * link_portafolio: Enlace a proyectos previos o referencias profesionales
>    adicionales (si aplica).
> 
> Puede responder directamente a este correo completando la información
> solicitada. Quedamos atentos a su respuesta para dar continuidad a su
> postulación.
> 
> Atentamente,
> Equipo de Soluciones Tec

### 8. Request for quote

**Área esperada:** Ventas · **Área obtenida:** Ventas · **Adjunto:** No · **Datos completos:** Sí

**Correo enviado:**

> Hello,
> 
> We are Northwind Logistics, a shipping company based in Panama. We would
> like a quote for your invoicing software for 15 users, including training
> for our team.
> 
> My name is James Carter, operations manager. You can reach me at +507 555
> 0199.
> 
> Best regards.

**Respuesta del flujo** ([ver HTML](respuestas_html/08_request_for_quote.html)):

> SOLUCIONES TEC
> 
> Departamento de Ventas
> 
> Estimado(a) James Carter,
> 
> Hemos recibido y validado con éxito la totalidad de los datos para su solicitud
> de la empresa Northwind Logistics.
> 
> RESUMEN DE LA SOLICITUD REGISTRADA
> 
>  * Producto o servicio: invoicing software for 15 users, including training
>  * Alcance / Necesidad: Request for quote for invoicing software for 15 users,
>    including training
>  * Empresa: Northwind Logistics
> 
> Para revisar las alternativas técnicas, evaluar los tiempos de entrega y
> presentarle una propuesta personalizada, le invitamos a seleccionar el día y la
> hora que mejor se acomoden a su agenda vía Google Meet:
> 
> 📅 Agendar Reunión por Google Meet
> [https://calendar.app.google/xDiptT2GrrACirk56]
> 
> Nota: Al seleccionar el horario en el enlace, Google Calendar creará
> automáticamente el enlace de Google Meet y enviará la confirmación a su correo.
> 
> Quedamos atentos a su reserva.
> 
> Atentamente,
> Equipo Comercial
> Soluciones Tec

### 9. 50 % de descuento en Black Friday

**Área esperada:** Ninguna · **Área obtenida:** Ninguna · **Adjunto:** No · **Datos completos:** No

**Correo enviado:**

> Solo por este fin de semana: 50 % de descuento en toda la tienda de ropa
> deportiva TodoSport. Envío gratis en compras mayores a 150.000 pesos. Usa
> el código BLACK50 al pagar.
> 
> Si no deseas recibir más correos, responde con la palabra SALIR.

**Respuesta del flujo:** no se respondió, ya que el correo no pertenece a ningún área.

### 10. feliz navidad

**Área esperada:** Ninguna · **Área obtenida:** Ninguna · **Adjunto:** No · **Datos completos:** No

**Correo enviado:**

> Hola, te deseo una feliz navidad y un próspero año nuevo. Un abrazo para
> toda la familia.

**Respuesta del flujo:** no se respondió, ya que el correo no pertenece a ningún área.
