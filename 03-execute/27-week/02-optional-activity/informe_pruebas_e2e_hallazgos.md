# Informe de pruebas End-to-End (E2E)

**Proyecto:** Asistencia SENA MVP  
**Ficha:** 3413974 - Análisis y Desarrollo de Software  
**Autores:** Juan Sebastian Medina Cardozo, Jhon Stiven Alba Quiroga y Jhorman Pascuas  
**Entorno:** Local, con HTTPS y certificado autofirmado  
**Tecnologías:** React, Vite, Node.js, Express y SQLite  

## 1. Objetivo

Comprobar que el sistema funciona como lo usarían un instructor y un aprendiz: iniciar sesión, abrir una formación, registrar asistencia, enviar excusas y consultar reportes.

## 2. ¿Qué significa E2E?

Una prueba E2E revisa el recorrido completo, desde la pantalla hasta el servidor y la base de datos. No se prueba solo un botón. Se comprueba que la acción termine correctamente y que la información quede guardada.

## 3. Preparación de la prueba

1. Se inició el proyecto desde la carpeta `MVP-`.
2. Se generaron los certificados locales para usar HTTPS.
3. Se abrió el sistema desde el computador y desde un celular conectado a la misma red.
4. Se usó la ficha 3413974.
5. Se probaron los dos roles: instructor y aprendiz.

## 4. Casos E2E realizados

| Caso | Acción | Resultado esperado | Resultado |
|---|---|---|---|
| E2E-01 | Abrir la página principal | Aparece la pantalla de Asistencia SENA | PASS |
| E2E-02 | Entrar como instructor con datos válidos | Se abre el panel del instructor | PASS |
| E2E-03 | Entrar con datos incorrectos | El sistema muestra un mensaje de error | PASS |
| E2E-04 | Iniciar una formación | Se crea una sesión activa | PASS |
| E2E-05 | Mostrar el QR | El instructor puede mostrar el código QR | PASS |
| E2E-06 | Verificar el cambio del QR | El código se actualiza después de un tiempo | PASS |
| E2E-07 | Cerrar la formación | La sesión queda finalizada | PASS |
| E2E-08 | Registrar un aprendiz | Se crea la cuenta del aprendiz | PASS |
| E2E-09 | Rechazar ficha incorrecta | No permite registrarse con una ficha diferente | PASS |
| E2E-10 | Entrar como aprendiz | Se abre el panel del aprendiz | PASS |
| E2E-11 | Registrar asistencia con QR | La asistencia queda guardada | PASS en celular |
| E2E-12 | Intentar una asistencia repetida | El sistema evita duplicar el registro | PASS |
| E2E-13 | Crear una excusa sin información | Solicita completar los campos obligatorios | PASS |
| E2E-14 | Enviar una excusa con archivo | La excusa aparece para revisión | PASS |
| E2E-15 | Aprobar una excusa | Cambia su estado y queda registrada | PASS |
| E2E-16 | Descargar reporte Excel | Se descarga el archivo de asistencia | PASS |

## 5. Evidencia observada

- La página se abrió por HTTPS en `https://localhost`.
- El instructor pudo iniciar y finalizar una sesión.
- El aprendiz pudo registrarse e iniciar sesión.
- El flujo de QR funcionó en el celular.
- Se descargó el archivo de asistencia en formato Excel.
- Los datos permanecieron guardados al cambiar de pantalla.

## 6. Hallazgos y soluciones

### Hallazgo 1: el navegador muestra “No seguro”

El certificado es autofirmado y solo sirve para pruebas locales. Por eso el navegador muestra una advertencia. Se debe seleccionar **Avanzado** y luego **Continuar**. En un servidor público se debe usar un certificado emitido por una entidad reconocida.

### Hallazgo 2: el puerto 4002 estaba ocupado

El mensaje `EADDRINUSE` indica que otro proceso ya estaba usando ese puerto. Se solucionó usando otro puerto disponible, como el 4010, o cerrando el proceso anterior.

### Hallazgo 3: el flujo de cámara depende del dispositivo

En el computador la cámara puede estar bloqueada por permisos o por el certificado local. En el celular, al aceptar el permiso de cámara y abrir la dirección de red correcta, el registro funcionó.

### Hallazgo 4: el frontend y el backend deben usar el mismo puerto configurado

Se ajustó el proxy del frontend para dirigir las peticiones al puerto del backend. Esto evita que la pantalla cargue, pero las acciones muestren “Ocurrió un error”.

## 7. Recomendaciones

- Ejecutar una sola instancia del backend por puerto.
- Aceptar el certificado local en cada dispositivo de prueba.
- Dar permiso de cámara al navegador del celular.
- Usar la dirección IP del computador, no `localhost`, desde el celular.
- Para publicar el sistema, cambiar el certificado autofirmado por uno válido y proteger el acceso con un dominio.

## 8. Conclusión

El MVP cumple el recorrido principal de asistencia: acceso, sesión del instructor, QR, registro del aprendiz, excusas y reporte. Las pruebas E2E confirmaron que el sistema funciona en computador y celular dentro de la red local. El certificado autofirmado es adecuado para la demostración, pero debe cambiarse antes de usar el sistema en Internet.
