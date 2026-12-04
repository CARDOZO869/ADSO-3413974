# B3 - Propuesta técnica v1.0

## 1. Identificación y propósito

SAB propone centralizar el control de asistencia de 250 usuarios en tres sedes, soportando 60 usuarios concurrentes en los picos de inicio de clase.

## 2. Necesidad del cliente

El llamado manual genera errores, demora y registros dispersos. SAB ofrece trazabilidad y consulta centralizada.

## 3. Alcance

Incluye autenticación, roles, sesiones, código temporal, verificación de identidad simulada, asistencia única, contingencia y auditoría. Las funciones biométricas reales y módulos académicos ampliados requieren fases posteriores.

## 4. Beneficios

Reduce digitación manual, evita duplicados, conserva auditoría y permite consolidar información por ficha y sede.

## 5. Arquitectura y protocolos

```mermaid
flowchart LR
 U[Usuarios] --> FE[Frontend HTTPS]
 FE --> API[API REST JSON]
 API --> AUTH[JWT + RBAC]
 API --> DB[(MySQL TLS)]
 API --> AUD[Auditoría]
```

## 6. Especificaciones técnicas

Se remite a G3-P1: 250 usuarios, 60 concurrentes, p95 <= 3 s, disponibilidad 99,5 %, RPO 24 h y RTO 4 h.

## 7. Metodología y EDT

| ID | Tarea | Duración | Predecesora |
|---|---|---:|---|
| T1 | Levantamiento | 3 días | - |
| T2 | Diseño de datos | 3 días | T1 |
| T3 | Diseño de API | 3 días | T1 |
| T4 | Diseño frontend | 3 días | T1 |
| T5 | Implementación API | 8 días | T2,T3 |
| T6 | Implementación frontend | 7 días | T4 |
| T7 | Integración | 3 días | T5,T6 |
| T8 | Pruebas funcionales | 4 días | T7 |
| T9 | Pruebas de carga y seguridad | 4 días | T8 |
| T10 | Correcciones | 3 días | T9 |
| T11 | Documentación | 3 días | T7 |
| T12 | Despliegue piloto | 2 días | T10,T11 |

Ruta crítica inicial: T1 -> T2/T3 -> T5 -> T7 -> T8 -> T9 -> T10 -> T12. La holgura debe recalcularse en la hoja de cronograma cuando se asignen fechas reales.

## 8. Equipo y roles

Análisis, desarrollo backend, desarrollo frontend, datos/infraestructura y validación. En la entrega individual cada rol y aporte debe declararse con el usuario de GitHub correspondiente.

## 9. Costos

Se remite al presupuesto de G3-P2. Los valores son supuestos académicos y deben contrastarse con cotizaciones antes de contratar.

## 10. Riesgos

| Riesgo | Prob. | Impacto COP | VE COP | Respuesta |
|---|---:|---:|---:|---|
| Sobrecarga en hora pico | 30 % | 8.000.000 | 2.400.000 | Mitigar con carga y escalamiento |
| Caída de base de datos | 15 % | 12.000.000 | 1.800.000 | Transferir/respaldar |
| Fallo de cámara | 35 % | 4.000.000 | 1.400.000 | Mitigar con contingencia |
| Cambio de normativa | 15 % | 8.000.000 | 1.200.000 | Mitigar con revisión legal |
| Retraso de integración | 25 % | 6.000.000 | 1.500.000 | Mitigar con prototipos |
| Filtración de credenciales | 10 % | 20.000.000 | 2.000.000 | Evitar con secretos y auditoría |

## 11. Garantía y soporte

Soporte 8x5, respuesta de incidente crítico en 1 hora, corrección o plan de mitigación en 4 horas y reporte mensual.

## 12. Condiciones comerciales, propiedad intelectual y vigencia

El presupuesto se presenta en COP, sin datos reales de terceros. El contrato debe definir alcance, pagos, garantías, propiedad del código, confidencialidad, tratamiento de datos, ANS, terminación y vigencia de 30 días.

