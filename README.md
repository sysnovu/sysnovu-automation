# Sysnovu Automatizaciones - n8n

Colección de workflows de automatización para clientes Sysnovu.

## Workflows Disponibles

### 1. Telegram Sales → Google Sheets

**Archivo:** `telegram-sales-to-sheets.json`

**Descripción:** Recibe datos de ventas desde un bot de Telegram y los registra en Google Sheets con fecha y hora.

#### Configuración del Cliente

Para cada cliente, debes configurar las siguientes variables de entorno en n8n:

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `TELEGRAM_BOT_TOKEN` | Token del bot de Telegram | `123456789:ABCdefGHIjklMNOpqrsTUVwxyz` |
| `GOOGLE_SHEETS_FILE_ID` | ID del archivo de Google Sheets | `1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms` |
| `GOOGLE_SHEETS_SHEET_NAME` | Nombre de la hoja (opcional, default: 'Sales') | `Ventas` |

#### Formato del Mensaje en Telegram

El bot espera recibir mensajes en el siguiente formato:

```
/producto: Nombre del producto
/cantidad: 5
/precio: 10000
/comprador: Juan Pérez
```

#### Campos Registrados en Sheets

| Campo | Descripción |
|-------|-------------|
| Date | Fecha de la transacción (YYYY-MM-DD) |
| Time | Hora de la transacción (HH:mm:ss) |
| Product | Nombre del producto |
| Quantity | Cantidad vendida |
| Price | Precio unitario |
| Total | Precio total (calculado) |
| Buyer | Nombre del comprador |
| Chat ID | ID del chat de Telegram |

#### Instalación

1. Importar el archivo JSON en n8n: **Workflows** → **Import from File**
2. Configurar las credenciales de Telegram (Bot Token)
3. Configurar las credenciales de Google OAuth2
4. Configurar las variables de entorno del cliente
5. Activar el workflow

#### Estructura del Repositorio

```
sysnovu-automation/
├── workflows/
│   ├── telegram-sales-to-sheets.json
│   └── [otros-workflows].json
├── docs/
│   └── [documentación-ampliada].md
└── README.md
```

## Configuración de Desarrollo

### Variables de Entorno Requeridas

Copia el archivo `.env.example` a `.env` y configura:

```bash
# Telegram
TELEGRAM_BOT_TOKEN_DEV=your_dev_bot_token
TELEGRAM_BOT_TOKEN_PROD=your_prod_bot_token

# Google Sheets
GOOGLE_SHEETS_CLIENT_ID=your_client_id
GOOGLE_SHEETS_CLIENT_SECRET=your_client_secret
```

### Ambientes

- **dev**: Ambiente de desarrollo y pruebas
- **prod**: Ambiente productivo (después de visto bueno del cliente)

## Soporte

Para soporte o nuevas automatizaciones, contactar a:
- Email: contacto@sysnovu.com
- GitHub Issues: https://github.com/sysnovu/sysnovu-automation/issues

---
© 2026 Sysnovu - Automatización Inteligente
