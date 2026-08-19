# SaaS de Facturación Electrónica para Perú

Proyecto pausado de una plataforma SaaS multiempresa para que pymes peruanas emitan comprobantes electrónicos desde un formulario web, sin gestionar directamente la complejidad técnica de SUNAT.

## Estado

**En pausa / pendiente de validación comercial.**

El siguiente paso no es programar: es confirmar con CALIZA ANDINA SAC qué problema concreto tiene con su sistema actual, MiFact, y si existe una oportunidad real para una solución nueva.

## Decisiones acordadas

- Producto: SaaS multi-tenant de facturación electrónica para empresas peruanas.
- Usuarios iniciales: 1 a 3 empresas piloto.
- Volumen estimado: 100 a 500 comprobantes mensuales por empresa.
- Alta de clientes: asistida y configurada inicialmente por el administrador de la plataforma.
- Emisión: manual desde un formulario web.
- Comprobantes iniciales: facturas y boletas electrónicas.
- Notas de crédito: incluidas en una versión básica antes del piloto real.
- Notas de débito: posteriores, fuera del primer alcance.
- Integración: conexión directa con SUNAT usando Greenter.
- Librería prevista: [thegreenter/greenter](https://github.com/thegreenter/greenter), versión estable fijada mediante Composer.
- Envío de documentos: Resend, con dominio verificado cuando se pase a producción.
- Cobro del SaaS: manual mediante Yape o transferencia durante el piloto.
- Aplicación móvil: fuera del MVP; el panel web será responsive.
- Sistema actual de un posible cliente piloto: [MiFact](https://mifact.net/).

## Problema que se debe validar

MiFact ya ofrece facturas, boletas, notas de crédito y débito, guías, catálogo, consulta RUC/DNI, reportes, envío por correo/WhatsApp y operación como PSE. Por lo tanto, la propuesta no debe limitarse a “emitir facturas”.

Hay que descubrir qué dificultad concreta tiene CALIZA ANDINA SAC con MiFact: proceso lento, falta de una función, problemas de integración, reportes, usuarios, soporte, costos, carga masiva u otra necesidad específica.

## Alcance MVP propuesto

### Incluido

1. Registro asistido de una empresa cliente.
2. Configuración de datos fiscales, series y correlativos.
3. Gestión segura del certificado digital y credenciales SOL de cada empresa.
4. Catálogo básico de productos y servicios.
5. Líneas libres para emitir sin catálogo.
6. Formulario manual para facturas y boletas.
7. Cálculo de impuestos y totales.
8. Generación de XML UBL mediante Greenter.
9. Firma del XML con el certificado de la empresa emisora.
10. Envío a SUNAT y procesamiento del CDR.
11. Estados de emisión: pendiente, enviando, aceptado, rechazado y error técnico.
12. Descarga de PDF, XML y CDR.
13. Envío por correo mediante Resend.
14. Historial filtrable de comprobantes.
15. Nota de crédito básica referenciando el comprobante original.
16. Aislamiento de información entre empresas mediante `tenant_id` y RLS.

### Fuera del MVP

- Notas de débito completas.
- Guías de remisión.
- App móvil nativa.
- Portal para el comprador final.
- Cobros recurrentes automáticos.
- Integración contable avanzada.
- Inventario y kardex.
- Consulta RUC mediante scraping.
- Self-service completo de onboarding.
- Multi-sucursal y roles avanzados, salvo que el cliente piloto lo exija.

## Qué significa emitir

El sistema no solo genera un PDF. El flujo esperado es:

```text
Usuario registra la venta
    -> se genera XML UBL
    -> se firma con el certificado de la empresa
    -> Greenter envía a SUNAT
    -> se procesa la respuesta/CDR
    -> se guardan XML, CDR y PDF
    -> se entrega el comprobante por panel y correo
```

Cada empresa cliente debe utilizar sus propios datos fiscales, usuario SOL, Clave SOL y certificado digital. La Clave SOL del administrador no sirve para emitir comprobantes de otras empresas.

## Roadmap

### Fase 0: Validación técnica y comercial

- Confirmar con SUNAT los requisitos actuales de emisión directa y ambiente beta.
- Probar Greenter con un certificado válido.
- Emitir una boleta y una factura de prueba.
- Procesar al menos un rechazo y documentar su solución.
- Confirmar reglas de series, correlativos, IGV, monedas y tipos de documento.
- Entrevistar a CALIZA ANDINA SAC sobre su experiencia con MiFact.
- Verificar qué funciones del piloto son realmente necesarias.

**Salida:** no construir el SaaS hasta comprobar que la emisión directa funciona y que existe un problema comercial concreto que resolver.

### Fase 1: Base segura del SaaS

- Next.js y Supabase Auth.
- Tenants y usuarios.
- Roles iniciales: administrador de plataforma y administrador de empresa.
- RLS para garantizar aislamiento entre tenants.
- Datos fiscales de la empresa.
- Almacenamiento privado de certificados.
- Gestión segura de secretos.

### Fase 2: Vertical slice de emisión

- Formulario manual.
- Factura y boleta.
- Catálogo y líneas libres.
- Numeración segura e idempotente.
- Generación, firma y envío con Greenter.
- CDR y estados SUNAT.
- Manejo de errores y reintentos controlados.
- PDF, XML y CDR.

### Fase 3: Operación diaria

- Listado y filtros.
- Envío por Resend.
- Reenvío de documentos.
- Registro de fallos de correo.
- Nota de crédito básica.
- Exportación CSV/Excel.
- Auditoría y alertas de vencimiento de certificado.

### Fase 4: Piloto controlado

- Configurar CALIZA u otra empresa piloto.
- Ejecutar pruebas beta y producción de forma asistida.
- Limitar el volumen inicial.
- Registrar rechazos, soporte e intervenciones manuales.
- Medir aceptación, tiempo de emisión y fallos.

### Fase 5: Administración comercial

- Conteo de comprobantes por tenant.
- Planes y límites.
- Registro manual de pagos.
- Panel global del administrador de la plataforma.
- Automatizar cobros solo cuando el seguimiento manual sea difícil de manejar, aproximadamente con 5 a 10 clientes activos.

### Fase 6: Expansión

- Notas de débito.
- Más roles y usuarios.
- Sucursales y puntos de venta.
- Guías de remisión.
- Resúmenes diarios y comunicaciones de baja.
- Integraciones contables.
- Importación desde Excel.
- Evaluación de OSE/PSE si reduce el costo operativo o el riesgo.

## Arquitectura prevista

```text
Next.js + Supabase Auth/Postgres/Storage
                    |
                    v
      API de facturación PHP + Greenter
                    |
                    v
                   SUNAT
```

### Responsabilidades de cada componente

**Next.js y Supabase**

- Autenticación.
- Tenants, usuarios y permisos.
- Datos de empresas, clientes, catálogo y comprobantes.
- RLS.
- Panel web.
- Metadatos y estados.

**Servicio PHP + Greenter**

- Construcción de documentos electrónicos.
- XML UBL.
- Firma digital.
- Comunicación con web services SUNAT.
- Procesamiento de CDR.

**Resend**

- Envío de PDF, XML y CDR.
- Registro de estados de envío.
- Reintentos o reenvíos controlados.

## Modelo de datos mínimo previsto

Además de las entidades iniciales, el diseño debe considerar:

- `tenants`: empresas emisoras.
- `usuarios` y, posteriormente, `usuario_tenants`: accesos y roles.
- `sucursales`: preparada para una fase posterior.
- `catalogo_items`.
- `clientes`.
- `comprobantes`.
- `comprobante_items`.
- `series_correlativos`.
- `envios_sunat`: intentos, tickets, códigos y respuestas.
- `archivos_comprobante`: XML, CDR y PDF en almacenamiento privado.
- `auditoria_eventos`.
- `suscripciones` y pagos manuales.

### Reglas importantes

- Restricción única por `(tenant_id, tipo_comprobante, serie, numero)` para impedir duplicados dentro de una empresa.
- Los ítems del comprobante deben guardar una copia de descripción, unidad, precio e impuestos; no depender de cambios futuros del catálogo.
- Separar estado tributario de estado técnico. Un error de red no es un rechazo SUNAT.
- Generar correlativos dentro de una transacción para evitar duplicados concurrentes.
- No guardar certificados ni credenciales en rutas públicas.
- No incluir secretos en logs, código o repositorio.

## Seguridad y cumplimiento

El sistema manejará certificados digitales, credenciales SOL, RUC, documentos tributarios y datos de clientes. Antes de producción se debe definir:

- Cifrado y acceso restringido a secretos.
- Buckets privados para archivos.
- Rotación o reemplazo de credenciales.
- Auditoría de accesos y descargas.
- Copias de seguridad y retención de XML, CDR y PDF.
- Procedimiento de revocación o eliminación de certificados.
- Revisión legal y tributaria con un contador o especialista.

No subir al repositorio certificados, archivos `.env`, claves SOL, contraseñas, tokens de Resend ni credenciales de Supabase.

## Preguntas pendientes

### Para CALIZA ANDINA SAC

- ¿Qué plan de MiFact utilizan?
- ¿Qué funciones usan más?
- ¿Qué proceso es lento o incómodo?
- ¿Qué función les falta?
- ¿Han tenido rechazos o problemas con notas de crédito?
- ¿Usan catálogo, kardex, guías o carga desde Excel?
- ¿Cuántos usuarios, locales y series manejan?
- ¿Qué reportes necesita su contador?
- ¿Envían por correo, WhatsApp o ambos?
- Si cambiaran de sistema, ¿cuál sería el motivo principal?

### Del negocio SaaS

- Precio y límites de cada plan.
- Modelo de soporte.
- Estructura legal para ofrecer el servicio.
- Si el certificado se cobra aparte o se incluye.
- Política de retención de archivos.
- Cliente piloto confirmado.

## Criterios de éxito del piloto

- Una empresa puede configurarse sin intervención técnica del desarrollador.
- Se emiten facturas y boletas aceptadas por SUNAT.
- Los rechazos muestran un motivo accionable.
- Un reintento no duplica un comprobante.
- XML, CDR y PDF quedan disponibles.
- Cada tenant solo accede a sus propios datos.
- Una nota de crédito básica puede referenciar un comprobante aceptado.
- El correo se registra como enviado o fallido.
- Dos empresas piloto pueden operar durante varias semanas con soporte manejable.

## Repositorios de referencia

- [Greenter](https://github.com/thegreenter/greenter): librería PHP para generar XML UBL, firmar, enviar a SUNAT y procesar CDR. Licencia MIT.
- [API de facturación electrónica SUNAT Perú](https://github.com/yorchavez9/Api-de-facturacion-electronica-sunat-Peru): referencia de arquitectura Laravel/Greenter, servicios, documentos y series. No copiar credenciales ni patrones inseguros sin auditoría.
- [ApiConsultaSunatRUC](https://github.com/JoseSpx/ApiConsultaSunatRUC): referencia histórica de scraping RUC con CAPTCHA. No usar como dependencia crítica de producción.
- [MiFact](https://mifact.net/): sistema usado actualmente por el posible cliente piloto y referencia competitiva.

## Cómo retomar

1. Leer este README y el documento original `kickoff-facturacion-electronica-saas.md`.
2. Confirmar el problema real de CALIZA ANDINA SAC.
3. Verificar documentación oficial y ambiente beta de SUNAT.
4. Probar Greenter fuera del SaaS con datos de prueba.
5. Crear el servicio PHP de facturación.
6. Implementar fases una por una, con validación antes de avanzar.

No implementar todo el sistema en una sola solicitud. Cada fase debe terminar con pruebas y un punto de control.
