# Fichas técnicas diligenciadas

## Ficha 1 - API REST del SAB (software propio)

| Característica | Valor | Unidad | Verificación |
|---|---:|---|---|
| Usuarios totales | 250 | usuarios | Revisión de variante C |
| Concurrencia pico | 60 | solicitudes/usuarios | Prueba de carga |
| Tiempo de respuesta objetivo | 3 | segundos p95 | Prueba de carga |
| Disponibilidad objetivo | 99,5 | % mensual | Monitoreo |
| Expiración de código | 60 | segundos | Prueba funcional |
| Asistencia duplicada | 0 | duplicados | Restricción SQL y prueba concurrente |
| Protocolo | HTTPS/REST/JSON | protocolo | Inspección de endpoints |
| Auditoría | 100 | % operaciones sensibles | Consulta de `audit_log` |

## Ficha 2 - Base de datos MySQL (servicio)

| Característica | Valor | Unidad | Verificación |
|---|---:|---|---|
| Usuarios almacenados | 250 | registros mínimos | Conteo SQL |
| Concurrencia soportada | 60 | conexiones objetivo | Prueba de carga |
| Motor | MySQL 8.4 | versión | `docker compose` |
| Almacenamiento inicial | 80 | GB | Revisión de infraestructura |
| Copia de seguridad | 1 | diaria | Calendario operativo |
| RPO | 24 | horas | Prueba de restauración |
| RTO | 4 | horas | Acta de recuperación |
| Cifrado en tránsito | TLS | configuración | Inspección de despliegue |

## Ficha 3 - Servidor de aplicación

| Característica | Valor | Unidad | Verificación |
|---|---:|---|---|
| CPU | 4 | vCPU | Inventario de infraestructura |
| Memoria | 8 | GB RAM | Inventario de infraestructura |
| Almacenamiento | 80 | GB SSD | Inventario de infraestructura |
| Sistema | Linux LTS | versión | Inspección del host |
| Red | 1 | Gbps | Prueba de red |
| Disponibilidad | 99,5 | % mensual | Monitoreo |
| Puertos públicos | 443 | puerto principal | Escaneo controlado |
| Contenedores | 3 | servicios | `docker compose ps` |

## Ficha 4 - Puesto de registro y autenticación

| Característica | Valor | Unidad | Verificación |
|---|---:|---|---|
| Pantalla mínima | 320 | px CSS de ancho | Prueba responsive |
| Cámara candidata | 640x480 | píxeles | Inspección del dispositivo |
| Navegadores | 4 | Chrome, Edge, Firefox, Safari | Matriz de compatibilidad |
| Conectividad mínima | 10 | Mbps | Prueba de red |
| Tiempo de registro objetivo | 30 | segundos | Prueba supervisada |
| Accesibilidad | WCAG 2.1 AA | nivel | Auditoría manual y automática |
| Sesión de usuario | 2 | horas | Inspección JWT |
| Datos biométricos locales | 0 | imágenes almacenadas | Revisión de almacenamiento |

