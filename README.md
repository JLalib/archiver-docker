# Archiver-Docker

Repositorio con `docker-compose.yml` y `README.md` para desplegar Mail-Archiver en Docker (en Español).

## ¿Qué es Mail-Archiver?

Mail-Archiver es una solución web profesional para archivar, buscar y exportar emails de múltiples cuentas sin depender de servicios cloud. Es ideal para liberar espacio en Gmail/Outlook, mantener backups organizados de emails antiguos, cumplir retención de emails y realizar migraciones de mailbox entre proveedores.

## Características principales

- Sincronización de múltiples cuentas (IMAP, Microsoft 365, import mbox/EML/ZIP)
- Búsqueda full-text avanzada en emails y attachments
- Migraciones de mailbox preservando estructura de carpetas
- Políticas de retención (auto-delete después de X días)
- Deduplicación de attachments
- Soporte múltiples formatos: mbox, EML, ZIP
- Restauración selectiva de emails a mailbox
- Modo oscuro y diseño responsive
- Multi-usuario con RBAC y OpenID Connect
- Registro de actividad (login, búsquedas, exportaciones, sincronizaciones)
- Código abierto bajo licencia MIT

## Requisitos del sistema

- Docker & Docker Compose
- 2-4 GB RAM (.NET + PostgreSQL)
- 20+ GB espacio en disco (depende del volumen de emails)
- Puerto 5000 (default, configurable)
- PostgreSQL (incluido en docker-compose)
- **REVERSE PROXY CON HTTPS REQUERIDO** (Mail-Archiver no proporciona HTTPS nativo)
- Credenciales IMAP/M365 para conectar cuentas
- Navegador moderno

## 🚀 Cómo poner en marcha Mail-Archiver

### 1. Clonar este repositorio

```bash
git clone https://github.com/JLalib/archiver-docker.git
cd archiver-docker
```

### 2. Revisar y ajustar el `docker-compose.yml` si es necesario

El archivo `docker-compose.yml` incluido está listo para usar. Asegúrate de cambiar las contraseñas por defecto (`change_me_securely_*`) por valores seguros antes de desplegar en producción.

### 3. Iniciar los contenedores

```bash
docker compose up -d
```

### 3. Verificar que los contenedores estén en ejecución

```bash
docker ps
# Deberías ver los contenedores mailarchiver y postgres
```

### 4. Acceder a la interfaz web

Abre tu navegador y visita:

```
http://localhost:5000
```

> **Nota importante:** Mail-Archiver no incluye HTTPS nativo. Para acceso seguro en producción, necesitas colocar un reverse proxy (como Caddy o Nginx) delante del contenedor y configurar un certificado SSL.

### 5. Primer inicio de sesión

- Usuario: `admin`
- Contraseña: `change_me_securely` (la que definiste en el docker-compose)
- **Cambiar inmediatamente** la contraseña por una segura tras el primer ingreso.

### 6. Configurar tu primera cuenta de email

1. Inicia sesión en la interfaz web.
2. Ve a *Mail Accounts* → *Add Account*.
3. Selecciona tipo: IMAP.
4. Completa los campos: email, host IMAP (ej. imap.gmail.com), puerto 993, usuario (tu email), contraseña (o app password si usas Gmail), zona horaria (Europe/Madrid), intervalo de sincronización (por defecto 1 hora).
5. Guarda y espera a que se complete la primera sincronización.

## 📦 docker-compose.yml

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:16-alpine
    container_name: mailarchiver-db
    restart: unless-stopped
    environment:
      - POSTGRES_DB=MailArchiver
      - POSTGRES_USER=mailuser
      - POSTGRES_PASSWORD=change_me_securely_32chars_min
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U mailuser"]
      interval: 10s
      timeout: 5s
      retries: 5

  mailarchiver:
    image: s1t5/mailarchiver:latest
    container_name: mailarchiver
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
    ports:
      - "5000:5000"
    volumes:
      - data-protection-keys:/app/data-protection-keys
    environment:
      - ConnectionStrings__DefaultConnection=Host=postgres;Database=MailArchiver;Username=mailuser;Password=change_me_securely_32chars_min
      - Authentication__Username=admin
      - Authentication__Password=change_me_securely
      - TimeZone__DisplayTimeZoneId=Europe/Madrid
      - Logging__LogLevel__Default=Information

volumes:
  postgres-data:
  data-protection-keys:
```

## 📚 Más información

Consulta el artículo original para una explicación detallada de las características de Mail-Archiver, comparativas con otras soluciones (Google Takeout, Outlook Export, Archivematica, MailStore) y ejemplos de uso.

---

⚠️ **Importante:** Mail-Archiver NO incluye HTTPS nativo. Siempre usa un reverse proxy (Caddy, Nginx) como frontal en producción. Nunca expongas el puerto 5000 directamente a internet.