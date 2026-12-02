# Impulso Financiero Android 1.2.1+2

## Corrección crítica del saldo después de los abonos

- El saldo pendiente y el total proyectado se recalculan desde las cuotas que quedan en el plan después de cada abono.
- Los intereses ya incluidos en las cuotas no se vuelven a sumar.
- El préstamo y el comprobante guardan el mismo saldo calculado.
- Los abonos personalizados deben cubrir al menos el restante de la cuota prevista y no pueden superar el saldo total pendiente.

## Mejoras de uso

- Se añadió el modo oscuro y se guarda la preferencia en el dispositivo.
- Se agregó el historial de cambios de las versiones.
- Se puede buscar actualizaciones manualmente.
- Si se pospone una actualización, el botón de descarga queda disponible para volver a abrir el aviso.
- Cuando la app detecta una nueva versión, muestra una notificación del sistema que abre la descarga al tocarla.
