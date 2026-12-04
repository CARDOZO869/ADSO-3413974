# B6 - Contrato, términos de referencia y ANS

## Lista de verificación contractual

1. Partes y roles.
2. Objeto.
3. Alcance y exclusiones.
4. Valor y moneda.
5. Forma e hitos de pago.
6. Plazo y entregables.
7. Criterios de aceptación.
8. Garantías y soporte.
9. Propiedad intelectual y titularidad.
10. Confidencialidad y protección de datos.
11. ANS y compensaciones.
12. Terminación, vigencia y solución de controversias.

## Matriz de términos de referencia

| Requisito | Cumplimiento | Evidencia |
|---|---|---|
| Registrar asistencia por sesión | Cumple | API y esquema SQL |
| Soportar 250 usuarios | Parcial | Debe ejecutarse carga |
| Soportar 60 concurrentes | Parcial | Debe ejecutarse carga |
| Disponibilidad 99,5 % | Parcial | Debe medirse en piloto |
| Auditoría de operaciones | Cumple en MVP | `audit_log` |
| Contingencia supervisada | Cumple en MVP | Endpoint manual y motivo |

## Acuerdo de nivel de servicio

| Métrica | Valor | Ventana/fuente | Compensación propuesta |
|---|---|---|---|
| Disponibilidad | 99,5 % mensual | Monitoreo API/DB | Plan de remediación |
| Tiempo de respuesta crítico | <= 1 hora | Mesa de soporte | Escalamiento |
| Restauración | RTO <= 4 h, RPO <= 24 h | Acta de respaldo | Simulacro y mejora |

