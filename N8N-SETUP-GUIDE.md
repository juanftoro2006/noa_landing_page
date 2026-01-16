# Configuración del Workflow NoA Blueprint en n8n

## Flujo del Workflow

```
Formulario Web → Webhook n8n → Extrae Datos → GPT-4 genera Blueprint → Email → Slack
```

## Pasos de Configuración

### 1. Importar el Workflow

1. Abre tu instancia de n8n
2. Ve a **Workflows** → **Import from File**
3. Selecciona el archivo `n8n-workflow-blueprint.json`
4. Click **Import**

### 2. Configurar Credenciales

#### OpenAI API
1. En n8n: **Credentials** → **Add Credential** → **OpenAI API**
2. Ingresa tu API Key de OpenAI
3. Guarda y asigna al nodo "Generate Blueprint with AI"

#### Gmail OAuth2 (Recomendado - Más Fácil)
1. En n8n: **Credentials** → **Add Credential** → **Gmail OAuth2**
2. Click **Sign in with Google**
3. Autoriza el acceso a tu cuenta de Gmail
4. ¡Listo! La credencial se asigna automáticamente

> **Nota**: Usa una cuenta de Gmail dedicada para NoA (ej: `noa.operations@gmail.com`)

#### SMTP (Alternativa - Para Dominio Propio)
Si prefieres enviar desde tu dominio (ej: `noa@tuempresa.com`):

1. En n8n: **Credentials** → **Add Credential** → **SMTP**
2. Configura tu proveedor:

| Proveedor | Host | Puerto |
|-----------|------|--------|
| SendGrid | smtp.sendgrid.net | 587 |
| Mailgun | smtp.mailgun.org | 587 |
| Resend | smtp.resend.com | 465 |

#### Slack (Opcional)
1. En n8n: **Credentials** → **Add Credential** → **Slack API**
2. Conecta tu workspace de Slack
3. Cambia `#leads` al canal donde quieras notificaciones

### 3. Activar el Webhook

1. Abre el nodo "Webhook - Diagnostic Form"
2. Copia la **Production URL** (se ve así):
   ```
   https://tu-n8n.com/webhook/noa-diagnostic
   ```
3. Activa el workflow (toggle en la esquina superior derecha)

### 4. Configurar el Landing Page

Crea un archivo `.env.local` en la carpeta del proyecto:

```bash
cd "C:\Users\JUAN TORO\.gemini\antigravity\scratch\noa-landing"
```

Crea el archivo con:
```env
N8N_WEBHOOK_URL=https://tu-n8n.com/webhook/noa-diagnostic
```

Reinicia el servidor:
```bash
# Detén el servidor actual (Ctrl+C)
npm run dev
```

### 5. Probar el Flujo Completo

1. Abre http://localhost:3000
2. Completa el formulario diagnóstico
3. Verifica en n8n que se ejecutó el workflow
4. Revisa tu email - debería llegar el Blueprint

## Estructura del Blueprint Generado

El Blueprint incluye:

1. **Executive Summary** - Resumen ejecutivo
2. **Digital Maturity Assessment** - Evaluación de madurez
3. **Automation Opportunities** - Oportunidades identificadas
4. **Recommended Solutions** - AI Agents y herramientas
5. **System Architecture** - Arquitectura propuesta
6. **Implementation Roadmap** - Fases de implementación
7. **Timeline** - Estimación de tiempos
8. **Investment** - Rango de inversión recomendado
9. **Engagement Model** - Modelo de trabajo sugerido
10. **Next Steps** - Siguientes pasos claros

## Personalización Adicional

### Cambiar el Modelo de IA

En el nodo "Generate Blueprint with AI":
- `gpt-4o` → Más inteligente, más caro
- `gpt-4o-mini` → Más rápido, más económico
- `gpt-4-turbo` → Balance entre ambos

### Agregar Delay (Opcional)

Si quieres que parezca que "está analizando", agrega un nodo **Wait** entre "Extract Form Data" y "Generate Blueprint" con 30-60 segundos.

### Template de Email Personalizado

El prompt de GPT-4 genera HTML con estilos inline. Puedes modificar el system prompt para cambiar:
- Colores (actualmente usa la paleta NoA)
- Secciones del Blueprint
- Tono y estilo de escritura

## Troubleshooting

| Problema | Solución |
|----------|----------|
| Webhook no responde | Verifica que el workflow esté activo |
| Email no llega | Revisa credenciales SMTP y carpeta spam |
| Error de OpenAI | Verifica API key y créditos disponibles |
| Datos vacíos | Revisa que el formulario envíe `body.contact` y `body.diagnostic` |
