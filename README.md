# Atlas

**Repositorio oficial de distribución de APKs de Android**

Este espacio centraliza las versiones publicadas de la aplicación Atlas para Android, de forma que cada release quede versionado, trazable y fácil de descargar.

---

## Propósito

Atlas se distribuye fuera de las tiendas tradicionales. Este repositorio actúa como canal de entrega para:

- Publicar builds firmados de producción
- Conservar el historial de versiones
- Facilitar la instalación directa en dispositivos Android

---

## Releases

Las APKs se publican como [**GitHub Releases**](../../releases).

| Acción | Cómo |
| --- | --- |
| Ver la última versión | Abre la release marcada como *Latest* |
| Descargar la APK | Usa el asset `.apk` adjunto a la release |
| Revisar cambios | Consulta las notas de la release correspondiente |

> **Recomendación:** descarga siempre desde la release oficial más reciente.

---

## Versiones

<!-- releases:start -->
## Versiones

### v1.0.17 · 2026-12-20
- Notificaciones en cada etapa de la remesa: asignada, aceptada, en progreso, entregada, aprobada, rechazada, en disputa, cancelada y pago final.
- Las notificaciones de las etapas llegan tanto con la app en segundo plano como en primer plano, con aviso del sistema y sonido.
- Al confirmarse el pago final, el chat de la remesa muestra el enlace de la transacción en BscScan para abrirlo en el navegador.
- Toca una notificación de la remesa para abrir directamente su chat y ver el estado actualizado.

[Descargar APK](https://github.com/chrisstudio97/atlas-releases/releases/tag/v1.0.17)

### v1.0.16 · 2026-12-15
- Calculadora de precio actualizada: ahora muestra cuánto recibe en efectivo el beneficiario y cuánto USDT ganas como agente.
- Tu ganancia en USDT es privada: solo se muestra en la calculadora y no se incluye en el mensaje de WhatsApp que compartes con el beneficiario.
- Textos de la calculadora mejorados para mostrar claramente la entrega en efectivo al beneficiario.

[Descargar APK](https://github.com/chrisstudio97/atlas-releases/releases/tag/v1.0.16)

### v1.0.15 · 2026-12-09
- Nueva calculadora de precio en Ajustes → Herramientas, igual que la página /precio: elige GYD o CUP, consulta el precio del día y calcula el cambio inverso.
- Desde la calculadora puedes copiar el precio, compartirlo o enviarlo por WhatsApp con un mensaje listo para tu cliente.
- Prueba de trabajo: ahora puedes seleccionar varias fotos de la galería de una sola vez, con un máximo de 5. Cada foto se puede ajustar antes de enviarla.
- El negocio puede revisar todas las fotos de la prueba en una galería con contador y navegación entre imágenes.
- Incluye mejoras internas de estabilidad y rendimiento.

[Descargar APK](https://github.com/chrisstudio97/atlas-releases/releases/tag/v1.0.15)

### v1.0.14 · 2026-12-08
- Recogida en oficina: cuando el negocio la activa, la orden indica que el beneficiario recoge en tu agencia, con la dirección registrada en tu perfil.
- Ya puedes guardar la dirección de tu agencia desde Mi información → Agencia.
- Las fotos de la prueba de trabajo y los documentos KYC se pueden ajustar en horizontal o vertical. Las imágenes horizontales ya no se recortan y se ven completas.
- Corregido el contraste de las etiquetas seleccionadas en el tema oscuro.
- Incluye mejoras internas de estabilidad y rendimiento.

[Descargar APK](https://github.com/chrisstudio97/atlas-releases/releases/tag/v1.0.14)

### v1.0.13 · 2026-12-02
- Nuevo tema oscuro de la app con la paleta Tinta medianoche: fondos azul marino profundo, superficies elevadas y texto azul claro para una lectura más nítida.
- Se mantienen los colores semánticos de éxito y error, y el tema claro no cambia.
- Incluye mejoras internas de estabilidad y compatibilidad con el backend de producción.

[Descargar APK](https://github.com/chrisstudio97/atlas-releases/releases/tag/v1.0.13)

### v1.0.12 · 2026-12-01
- Nuevo switch 'Recibí cambio' en la contabilidad del proof of work: si el beneficiario te devolvió cambio, actívalo y podrás contar el efectivo completo aunque supere el monto a entregar.
- Al activarlo aparece el campo 'Cambio recibido (CUP)' y la fila 'Neto entregado'. La contabilidad cuadra en verde cuando el neto coincide con el monto a entregar.
- El recibo y las notas de la entrega guardan el total contado junto con una línea de cambio recibido. Sin cambio, todo funciona igual que antes.

[Descargar APK](https://github.com/chrisstudio97/atlas-releases/releases/tag/v1.0.12)

### v1.0.11 · 2026-11-30
- Actualización de mantenimiento: mejoras internas de estabilidad y rendimiento, sin cambios en el flujo de trabajo del agente.
- Se mantiene la etiqueta compacta con la tasa del día y su flecha de subida o bajada junto a USDT/CUP.
- Correcciones internas de compatibilidad con el backend de producción.

[Descargar APK](https://github.com/chrisstudio97/atlas-releases/releases/tag/v1.0.11)

### v1.0.10 · 2026-11-30
- La tasa del día ahora aparece como una etiqueta compacta junto a USDT/CUP, solo con el valor (por ejemplo 950), sin repetir la moneda.
- La etiqueta muestra una flecha verde hacia arriba o roja hacia abajo cuando la tasa subió o bajó respecto a la publicación anterior.
- Si todavía no hay una tasa anterior, se muestra solo el valor; si no hay tasa publicada hoy, la etiqueta se oculta.

[Descargar APK](https://github.com/chrisstudio97/atlas-releases/releases/tag/v1.0.10)

### v1.0.9 · 2026-11-29
- Tu inicio ahora muestra la tasa del día de tu mercado: 1 USDT ≈ X GYD. Si aún no hay tasa publicada, verás 'Tasa no publicada'.
- Mayor seguridad en envíos: antes de firmar, la app comprueba que tu wallet tenga BNB suficiente para la comisión y el monto que envías. Si falta saldo o no se puede leer, el envío se bloquea con un mensaje claro.
- Si el negocio cancela una orden, recibirás una notificación de la cancelación.

[Descargar APK](https://github.com/chrisstudio97/atlas-releases/releases/tag/v1.0.9)

### v1.0.8 · 2026-11-23
- Corregido un error crítico de importes: al usar MAX o enviar más de 9.22 USDT/BNB, la app podía firmar 9.223372036854775807 en vez del monto real. Ahora la conversión es exacta.
- El envío muestra la dirección completa y bloquea direcciones parecidas a contactos, a tu wallet o a la wallet de Atlas (address poisoning).
- Los destinatarios nuevos requieren confirmar los últimos 6 caracteres; los contactos se guardan por usuario y rechazan duplicados o direcciones parecidas.
- El historial marca transferencias externas no verificadas y posible dust, y ya no permite copiar direcciones externas.
- El cambio de wallet muestra la dirección anterior y la nueva completas y bloquea cambios a direcciones parecidas.
- Producción valida el contrato USDT-BEP20 canónico y un RPC HTTPS.

[Descargar APK](https://github.com/chrisstudio97/atlas-releases/releases/tag/v1.0.8)

### v1.0.7 · 2026-11-21
- El Historial ahora muestra las transferencias USDT on-chain de tu wallet, cargadas por páginas para que la app siga rápida.
- Cada transferencia está etiquetada: pagos de órdenes, recibidos de wallets externas y envíos.
- Toca una transferencia para ver el detalle: monto, estado, fecha, bloque, hash, contraparte y enlace al explorer. En los pagos de órdenes también puedes abrir el detalle del pago.
- Se corrigió el loading infinito del Historial y se mantienen los filtros Todas, Recibidas y Enviadas, con estado vacío cuando no hay resultados.

[Descargar APK](https://github.com/chrisstudio97/atlas-releases/releases/tag/v1.0.7)

### v1.0.6 · 2026-11-20
- Corregida la subida de documentos KYC en conexiones lentas: el tiempo máximo de subida ya no corta el archivo a los 12 segundos.
- Las fotos de identidad y selfie se optimizan más (máximo 1600 px y ~1.5 MB) para que suban más rápido.
- Si una subida se interrumpe, la app muestra un mensaje claro y puedes reintentar sin volver a subir los documentos que ya se enviaron.

[Descargar APK](https://github.com/chrisstudio97/atlas-releases/releases/tag/v1.0.6)

### v1.0.5 · 2026-11-20
- Nuevo control de acceso por país: después del PIN, la app comprueba que el país de tu conexión coincida con el país de tu teléfono registrado.
- Si no coincide, verás el mensaje 'Estás intentando acceder desde un país restringido' y no podrás entrar hasta usar la conexión del país correcto.
- La sesión ya no se borra por un error temporal de autorización; no volverás al registro de teléfono si ya tienes cuenta.
- La sesión se refresca al volver a la app para evitar cierres inesperados.
- Si usas una VPN, desactívala para acceder desde tu país registrado.

[Descargar APK](https://github.com/chrisstudio97/atlas-releases/releases/tag/v1.0.5)

### v1.0.4 · 2026-11-20
- En el detalle de la orden ya puedes ver los documentos de identidad del beneficiario con vista previa.
- La dirección del beneficiario aparece en el detalle y en la tarjeta del chat.
- Nuevo botón de WhatsApp junto al teléfono del beneficiario para contactarlo directamente.
- El teléfono del cliente ya no se muestra en la sección Clientes.
- Si el negocio cambia el beneficiario de una orden, recibirás un aviso en el chat.

[Descargar APK](https://github.com/chrisstudio97/atlas-releases/releases/tag/v1.0.4)

### v1.0.3 · 2026-11-19
- Corregida la vinculación de wallet cuando el reloj del teléfono no coincide con el del servidor.
- La app sincroniza la hora con el backend antes de firmar, evitando el error 'Stale signature'.
- Si la vinculación falla, puedes reintentarla desde Ajustes → Vincular wallet.

[Descargar APK](https://github.com/chrisstudio97/atlas-releases/releases/tag/v1.0.3)

### v1.0.2 · 2026-11-19
- Vinculación de wallet más fiable: la app ahora confirma con el servidor que tu wallet quedó ligada a tu cuenta.
- Si la vinculación falla, tu wallet queda guardada en el dispositivo y puedes vincularla más tarde desde Ajustes → Vincular wallet.
- Puedes vincular una wallet que ya tenías creada sin volver a importar la frase semilla.

[Descargar APK](https://github.com/chrisstudio97/atlas-releases/releases/tag/v1.0.2)

### v1.0.1 · 2026-11-18
- Nuevo ajuste de bloqueo automático en Seguridad.
- El bloqueo está apagado por defecto y puedes elegir entre 1, 5, 15, 30 o 60 minutos.
- Tu PIN sigue siendo necesario al abrir la app desde cero y en las acciones sensibles.

[Descargar APK](https://github.com/chrisstudio97/atlas-releases/releases/tag/v1.0.1)
<!-- releases:end -->

---

## Instalación

1. Descarga el archivo `.apk` desde [Releases](../../releases).
2. En el dispositivo Android, permite la instalación desde fuentes desconocidas (si el sistema lo solicita).
3. Abre el archivo descargado e instala la aplicación.
4. Si ya tienes Atlas instalada, la nueva versión normalmente reemplazará la anterior.

---

## Versionado

Las releases siguen un esquema semántico:

```
vMAJOR.MINOR.PATCH
```

Ejemplo: `v1.2.0`

---

## Notas

- Las APKs publicadas aquí corresponden a builds de distribución de Atlas.
- Conserva únicamente builds firmados y listos para instalación.
- Ante dudas sobre autenticidad, verifica siempre la fuente de descarga (este repositorio / sus releases oficiales).

---

<p align="center">
  <sub>Atlas · Distribución Android</sub>
</p>
