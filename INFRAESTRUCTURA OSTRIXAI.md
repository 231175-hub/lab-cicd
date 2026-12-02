# Infraestructura y despliegue — OstrixAI

**Versión documental:** 1.0 · **Fecha:** 2026-12-02  
**Estado:** topología documentada en el repositorio; operación en producción no verificada en tiempo real.

## 1. Alcance

Describe el entorno local, la distribución de la PWA, los servicios de IA e identidad, el backend y la persistencia. La aplicación pública está documentada en https://ostrixai.web.app/.

## 2. Topología de producción

```mermaid
flowchart LR
    subgraph Cliente[Dispositivo del estudiante]
        B[Chrome / Angular PWA]
        SW[Service Worker]
        IDB[(IndexedDB cifrado)]
        N[Chrome Built-in AI]
        B --> SW
        B --> IDB
        B --> N
    end
    subgraph Firebase[Servicios Firebase]
        H[Firebase Hosting]
        A[Authentication]
        AC[App Check]
        AI[Firebase AI Logic / Gemini Cloud]
    end
    subgraph Backend[Infraestructura backend]
        P[Flask API / Railway]
        M[(MySQL)]
        P --> M
    end
    B -->|HTTPS: carga PWA y API mismo origen| H
    B -->|Identidad| A
    B -->|Atestación| AC
    B -->|Inferencia remota autorizada| AI
    H -->|Ruta lógica /api/v1 mediante proxy| P
    P -.->|Verificación de identidad| A
    P -.->|Verificación de atestación| AC
```

La ruta del proxy representa el requisito lógico de mismo origen documentado; no se ha inspeccionado su implementación exacta en producción. La ubicación, región y modalidad de alojamiento de MySQL deben confirmarse con el propietario.

## 3. Inventario de servicios

| Servicio | Tecnología / proveedor | Función |
|---|---|---|
| Cliente | Chrome, Angular 20, PrimeNG | Ejecución PWA |
| Hosting | Firebase Hosting | Distribución HTTPS |
| IA local | Chrome Built-in AI / Gemini Nano | Inferencia compatible en dispositivo |
| IA remota | Firebase AI Logic / Gemini Cloud | Generación autorizada |
| Identidad | Firebase Authentication | Cuenta individual vinculada |
| Atestación | Firebase App Check / reCAPTCHA Enterprise | Protección de solicitudes |
| Backend | Flask / Railway | API REST |
| Persistencia | MySQL | Datos académicos sincronizados |
| Desarrollo | Docker Compose | API y base local |
| Código | GitHub | Control de versiones |

## 4. Infraestructura local

```mermaid
flowchart TD
    C[Chrome: localhost:4200] -->|Proxy de desarrollo| A[Flask: 127.0.0.1:5000]
    subgraph Docker[Docker Compose]
        A -->|db:3306| D[MySQL 8.4]
        D --> V[(Volumen mysql_data)]
    end
    T[Cliente SQL local] -->|127.0.0.1:3307| D
```

| Servicio | Puerto host | Puerto interno |
|---|---|---|
| Angular | 4200 | No aplica |
| Flask | 127.0.0.1:5000 | 5000 |
| MySQL | 127.0.0.1:3307 | 3306 |

Compose utiliza `mysql:8.4`, un volumen persistente `mysql_data`, un healthcheck de MySQL y dependencia de API respecto de la base saludable. Las credenciales Firebase Admin se montan en modo de solo lectura. El esquema inicial se monta desde `backend/database/schema.sql`.

## 5. Preparación y ejecución local

Requisitos: Node.js 24 (entorno documentado), Python compatible con las dependencias del backend, Docker con Compose y Chrome compatible para IA local.

Desde la raíz del repositorio, preparar `backend/.env` a partir de `backend/.env.example`, con contraseñas propias y credenciales autorizadas fuera de Git. Ejecutar:

```powershell
docker compose --env-file backend/.env -f compose.local.yaml up -d
docker compose --env-file backend/.env -f compose.local.yaml ps
```

Frontend de desarrollo:

```powershell
cd frontend/ostrixai-web
npm ci
npm start
```

Compilación pública y prueba local de la PWA:

```powershell
npm run build
python -m http.server 4200 --bind 127.0.0.1 --directory dist/ostrixai-web/browser
```

Abrir la aplicación en línea al menos una vez antes de probar el modo offline. La compilación pública por defecto permite el diario offline sin configuración Firebase real. Para evaluar IA generativa, configurar un proyecto Firebase dedicado según `docs/CONFIGURATION.md` y ejecutar `npm run build -- --configuration production,demo`.

## 6. Despliegue de producción

1. Compilar el frontend con la configuración autorizada para el entorno objetivo.
2. Publicar el artefacto estático en Firebase Hosting mediante la configuración del proyecto.
3. Configurar Flask en Railway con su punto de entrada `backend/wsgi.py` y las dependencias del backend.
4. Configurar MySQL y aplicar el esquema inicial o, para bases con migraciones 001 y 002, la migración `003_owner_scoped_diary.sql` tras respaldar datos.
5. Configurar el proxy HTTPS para `/api/v1` y los orígenes permitidos.
6. Configurar Firebase Authentication, AI Logic, App Check y credenciales del backend.
7. Validar carga, autenticación, inferencia y sincronización con datos sintéticos.

Estos pasos son una guía basada en el repositorio, no una ejecución de despliegue ni una configuración IaC de producción.

## 7. Seguridad y configuración

| Control | Aplicación |
|---|---|
| HTTPS | Transporte en producción |
| Firebase ID Token | Identidad individual verificada por Flask |
| App Check | Atestación de solicitudes privadas |
| CORS_ORIGINS | Orígenes exactos autorizados |
| Web Crypto | Cifrado local AES-GCM-256 y PBKDF2-SHA256 |
| MySQL | UID del servidor, transacciones y revisiones |
| Secretos | Variables de entorno o gestor de secretos; nunca Git |
| Red de base de datos | TLS verificado o red privada protegida |

Variables documentadas en Compose: `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD` y `GOOGLE_APPLICATION_CREDENTIALS`. Consultar `.env.example` para la configuración completa. No incluir valores secretos en documentación ni capturas. Los tokens App Check de depuración deben ser exclusivos de evaluación y revocarse después. Confirmar también la revocación de credenciales históricas señaladas por la guía de configuración.

## 8. Operación, monitoreo y recuperación

Controles recomendados (no acreditados como automatizados actualmente):

| Control | Acción |
|---|---|
| Disponibilidad | Supervisar PWA, API y conectividad de MySQL |
| Errores | Registrar códigos HTTP y fallos sin contenido académico ni tokens |
| Capacidad | Revisar latencia, memoria, almacenamiento y consumo de IA Cloud |
| Respaldo | Programar copias cifradas de MySQL y probar restauración |
| Recuperación | Mantener artefactos anteriores y procedimiento de reversión de despliegue |
| Migraciones | Respaldar y comprobar compatibilidad antes de actualizar |

RPO, RTO, región, cuotas, presupuesto, retención y frecuencia de respaldos quedan pendientes de definición operativa. No se afirma alta disponibilidad ni escalado automático configurado.

## 9. Verificación de aceptación

- [ ] La PWA carga mediante HTTPS y funciona offline tras preparación inicial.
- [ ] La inferencia local muestra `ON_DEVICE` en un dispositivo compatible.
- [ ] La inferencia Cloud muestra `IN_CLOUD` únicamente bajo autorización.
- [ ] El modo esencial funciona sin IA generativa.
- [ ] Las solicitudes privadas sin identidad o atestación válidas son rechazadas.
- [ ] La sincronización autorizada confirma revisiones y tolera reintentos.
- [ ] Los datos de estudiantes distintos permanecen aislados.
- [ ] Se comprueba la restauración de un respaldo en un entorno de prueba.

## 10. Referencias

- [README](https://github.com/231175-hub/OstrixAI/blob/main/README.md)
- [CONFIGURATION.md](https://github.com/231175-hub/OstrixAI/blob/main/docs/CONFIGURATION.md)
- [compose.local.yaml](https://github.com/231175-hub/OstrixAI/blob/main/compose.local.yaml)
- [Arquitectura complementaria](ARQUITECTURA.md)
