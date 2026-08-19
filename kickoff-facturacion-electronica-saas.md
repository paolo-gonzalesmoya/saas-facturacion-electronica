# Plataforma SaaS de Facturación Electrónica (Perú) — Paquete de Arranque

## 1. Resumen del proyecto

Plataforma web multi-tenant que permite a pequeñas y medianas empresas peruanas emitir comprobantes de pago electrónicos (boletas, facturas, notas de crédito/débito) sin lidiar con la complejidad técnica de SUNAT. Cada empresa cliente se registra, configura su RUC y certificado digital, y desde un panel simple ingresa los datos de venta; la plataforma genera el XML UBL, lo firma, lo envía a SUNAT, obtiene el CDR y devuelve el PDF/XML listos. Modelo de negocio: suscripción mensual por volumen de comprobantes. Diferenciador: panel de uso simple (apoyado en la experiencia de Paolo con AppSheet) frente a competidores más técnicos.

**Toca dinero y datos regulados:** sí (comprobantes tributarios ante SUNAT, certificados digitales, datos fiscales de empresas). Esto implica favorecer pasos revisables/manuales antes de automatizar todo, y no construir de más para un volumen de piloto.

## 2. Roadmap por fases

| Fase | Responsable real | Qué pasa en la vida real | Qué debe hacer el software |
|---|---|---|---|
| 1. Alta de empresa cliente | Dueño/admin del negocio cliente | Se registra, sube ficha RUC, sube certificado digital y credenciales SOL | Registro de tenant, almacenamiento seguro del certificado (encriptado), formulario de datos fiscales |
| 2. Configuración de catálogo | Admin del negocio cliente | Define sus productos/servicios y precios | CRUD de catálogo de ítems por tenant |
| 3. Emisión de comprobante | Vendedor/cajero del negocio cliente | Registra una venta (boleta o factura) | Formulario de venta → genera XML UBL → firma → envía a SUNAT → guarda CDR |
| 4. Consulta y descarga | Admin/contador del negocio cliente | Revisa comprobantes emitidos, descarga PDF/XML para su contabilidad | Listado filtrable, descarga de PDF y XML, estado de envío a SUNAT |
| 5. Facturación del servicio (a tus clientes) | Paolo (dueño de la plataforma) | Cobra la suscripción mensual según plan/volumen | Conteo de comprobantes por tenant, panel de administración global, integración de cobro (Stripe u otro) |
| 6. Anulaciones y notas | Admin del negocio cliente | Emite notas de crédito/débito cuando corresponde | Flujo de notas referenciando el comprobante original |

### Construir ahora (MVP para pilotos)
- Alta manual/asistida de tenant (Fase 1) — no necesita ser 100% self-service al inicio.
- Configuración de catálogo simple (Fase 2).
- Emisión de boleta/factura con generación de XML UBL, firma y envío a SUNAT (Fase 3) — el corazón del producto.
- Listado y descarga de comprobantes (Fase 4).
- Cobro manual o semi-manual de la suscripción (transferencia/Yape) — no automatizar cobros todavía.

### No construir todavía
- **Cobro automático recurrente (Stripe suscripciones):** cobrar manualmente hasta tener 5-10 clientes activos; automatizar cuando el volumen haga inmanejable el seguimiento manual.
- **Self-service completo de alta de tenant (onboarding sin intervención tuya):** mientras el certificado digital y las credenciales SOL requieren manejo delicado, conviene que tú acompañes el alta de cada cliente nuevo hasta tener un proceso probado.
- **Notas de crédito/débito automatizadas (Fase 6):** empieza solo con boletas/facturas; agrega notas cuando el primer cliente lo pida en la práctica.
- **App móvil:** un panel web responsive es suficiente para el volumen de un piloto.
- **Multi-sucursal / roles avanzados (varios usuarios por tenant con permisos distintos):** empieza con un usuario admin por tenant; agrega roles cuando un cliente con varias sucursales lo requiera.
- **Reportería avanzada / integración contable automática:** ofrece exportar CSV/Excel al inicio en vez de construir integraciones con software contable.

## 3. Diagrama ER (sintaxis dbdiagram.io)

```
Table tenants {
  id integer [primary key]
  razon_social varchar
  ruc varchar [unique]
  plan varchar [default: 'basico']
  certificado_digital_path varchar
  credenciales_sol_encriptadas text
  estado varchar [default: 'activo']
  created_at timestamp
}

Table usuarios {
  id integer [primary key]
  id_tenant integer [ref: > tenants.id]
  nombre varchar
  email varchar [unique]
  rol varchar [default: 'admin']
  created_at timestamp
}

Table catalogo_items {
  id integer [primary key]
  id_tenant integer [ref: > tenants.id]
  descripcion varchar
  precio_unitario decimal
  unidad_medida varchar
  afecto_igv boolean [default: true]
}

Table comprobantes {
  id integer [primary key]
  id_tenant integer [ref: > tenants.id]
  tipo_comprobante varchar [note: 'boleta, factura, nota_credito, nota_debito']
  serie varchar
  numero integer
  cliente_ruc_dni varchar
  cliente_razon_social varchar
  moneda varchar [default: 'PEN']
  monto_total decimal
  estado_sunat varchar [default: 'pendiente']
  xml_path varchar
  cdr_path varchar
  pdf_path varchar
  comprobante_referencia_id integer [ref: > comprobantes.id, note: 'para notas de crédito/débito']
  created_at timestamp
}

Table comprobante_items {
  id integer [primary key]
  id_comprobante integer [ref: > comprobantes.id]
  id_catalogo_item integer [ref: > catalogo_items.id]
  cantidad decimal
  precio_unitario decimal
  subtotal decimal
}

Table suscripciones {
  id integer [primary key]
  id_tenant integer [ref: > tenants.id]
  plan varchar
  comprobantes_incluidos integer
  precio_mensual decimal
  estado_pago varchar [default: 'al_dia']
  periodo_actual varchar
}
```

## 4. Diagrama de flujo (Mermaid)

```mermaid
flowchart TD
    A[Admin negocio: alta de tenant] --> B[Sube certificado digital + credenciales SOL]
    B --> C[Configura catálogo de productos/servicios]
    C --> D[Vendedor registra una venta]
    D --> E[Backend genera XML UBL con datos del tenant]
    E --> F[Firma XML con certificado digital del tenant]
    F --> G[Envía a SUNAT vía API/Web Service]
    G -->|Aceptado| H[Recibe CDR, guarda PDF+XML+CDR]
    G -->|Rechazado| I[Muestra error al vendedor para corregir]
    H --> J[Comprobante disponible en listado del tenant]
    J --> K[Admin/contador descarga PDF/XML]
```

## 5. Descripción de pantallas clave

1. **Login / Selección de tenant** — email, contraseña, (si un usuario tuviera acceso a más de un tenant, selector de empresa). Acción principal: Ingresar.
2. **Dashboard del tenant** — resumen de comprobantes emitidos en el mes, alertas de vencimiento de certificado digital, atajo a "Nuevo comprobante". Acción principal: Nuevo comprobante.
3. **Nuevo comprobante** — selector tipo (boleta/factura), datos del cliente (RUC/DNI con autocompletado si se integra una API de consulta), ítems desde catálogo con cantidad/precio, cálculo automático de IGV y total. Acción principal: Emitir.
4. **Listado de comprobantes** — tabla filtrable por fecha/tipo/estado, columnas: serie-número, cliente, monto, estado SUNAT, acciones (ver PDF, descargar XML). Acción principal: Descargar.
5. **Configuración de catálogo** — tabla editable de ítems (descripción, precio, unidad, afecto a IGV). Acción principal: Agregar ítem.
6. **Configuración de empresa (certificado y credenciales)** — subida de certificado digital, campos de usuario/clave SOL, datos fiscales. Acción principal: Guardar y validar contra SUNAT (ambiente beta).

Si quieres bocetar esto visualmente antes de codear, Excalidraw es suficiente para este nivel de detalle.

## 6. Arquitectura recomendada

- **Base de datos:** Supabase (Postgres) — ya lo usas en Loyola Capital, mantiene consistencia entre proyectos y da encriptación/RLS nativos, importante porque aquí también guardas datos sensibles (certificados, credenciales SOL).
- **Hosting:** Vercel para el frontend (Next.js) + backend como funciones serverless o un servicio Node.js separado en Render/Railway si el procesamiento de firma XML necesita más tiempo de ejecución del que permite una función serverless.
- **Motor de facturación electrónica:** evaluar entre (a) adaptar una librería como Greenter (PHP) corriendo como microservicio aparte al que tu backend Node.js llama vía API interna, o (b) usar directamente el estándar UBL con una librería de firma XML en Node.js si prefieres mantener todo en un solo lenguaje. Recomendación inicial: microservicio PHP con Greenter, porque es la librería más madura y probada en producción en Perú — no reinventar la firma XML desde cero para un MVP.
- **Certificado digital:** verificar directamente con SUNAT si tus clientes piloto califican para el Certificado Digital Tributario gratuito (vigente hasta el 31 de diciembre de 2027) antes de asumir que deben comprar uno — esto no es un hecho garantizado para todos los contribuyentes, confírmalo caso por caso.
- **Cobro a tus clientes:** manual al inicio (Yape/transferencia + registro en la tabla `suscripciones`); Stripe solo cuando el volumen lo justifique.

**Punto de riesgo a verificar antes de construir alrededor de él:** las condiciones exactas del Certificado Digital Tributario gratuito de SUNAT (quiénes califican, límites) — confirmar en la fuente oficial de SUNAT antes de prometerlo a un cliente piloto.

## 7. Prompt listo para pegar en Claude Code (Fase 1)

```
Estoy construyendo una plataforma SaaS multi-tenant de facturación electrónica 
para pymes en Perú. Cada empresa cliente (tenant) sube su certificado digital 
y credenciales SOL, configura su catálogo, y emite boletas/facturas que se 
envían a SUNAT en formato XML UBL firmado.

Vamos a construirlo por fases. NO implementes fases futuras hasta que yo 
confirme que la fase actual funciona.

Stack: Next.js (frontend) + Supabase (Postgres + auth) + Vercel (hosting frontend)
Esquema de base de datos (dbdiagram.io / SQL equivalente):
[pegar aquí el diagrama ER de la sección 3]

Fase 1: Alta de tenant y autenticación — construye SOLO esta fase.
- Registro/login de usuarios con Supabase Auth
- Formulario de alta de empresa (tenant): razón social, RUC, plan
- Subida de certificado digital (archivo) con almacenamiento encriptado
- Campos de credenciales SOL (usuario y clave) encriptados en la base de datos
- Panel básico que muestre los datos del tenant ya guardados

Muéstrame qué archivos vas a crear/modificar antes de aplicar los cambios.
```

Recomendación: inicializa Git antes de empezar (`git init`), así puedes revertir cualquier cambio de la IA que rompa algo. Ejecuta este prompt fase por fase — pega el bloque "Fase 1" primero, confirma que funciona, y recién entonces pide la Fase 2 en un mensaje nuevo.

## 8. Decisiones de negocio pendientes (no resueltas aquí)

- Precio final de cada plan (básico/intermedio/grande) — los rangos mencionados en la conversación (S/30-50, S/80-120, S/200+) son punto de partida, no definitivos.
- Estructura legal para facturar el servicio SaaS (bajo VUCA, EXOP, u otra razón social).
- Si se cobra el certificado digital al cliente aparte o se incluye en el plan.

Estas quedan para que Paolo las defina, idealmente validando la parte fiscal/legal con un contador.
