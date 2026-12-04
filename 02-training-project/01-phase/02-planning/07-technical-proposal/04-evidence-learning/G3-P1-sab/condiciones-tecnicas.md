# Estimación de condiciones técnicas

| Parámetro | Valor variante C | Supuesto o fórmula | Verificación |
|---|---:|---|---|
| Usuarios totales | 250 | Valor de variante C | Revisión del escenario |
| Concurrentes pico | 60 | 24 % de usuarios; redondeado según picos de inicio de clase | Prueba de carga |
| Disponibilidad | 99,5 % mensual | Máximo 0,5 % de indisponibilidad mensual | Monitoreo |
| Tiempo de respuesta | p95 <= 3 s | Requisito RNF del SRS | Prueba de carga |
| RPO | 24 h | Copia diaria | Restauración |
| RTO | 4 h | Procedimiento de recuperación | Simulacro |
| Capacidad de almacenamiento | 80 GB | Registros, logs y respaldos iniciales | Inventario |
| Soporte | 8x5 | Horario operativo institucional | ANS |

