# Guía Paso a Paso: Campaña de Simulación de Phishing Educativo con Gophish

Esta guía documenta el flujo completo de extremo a extremo para desplegar, configurar y evaluar una **campaña de simulación de phishing autorizada y pedagógica** utilizando [Gophish Releases](https://github.com/gophish/gophish/releases), bajo un enfoque de *Human Risk Management (HRM)* y cultura justa (*no punitiva*).

---

## 📊 Diagrama de Flujo Detallado de la Campaña

*(GitHub renderiza automáticamente el siguiente diagrama interactivo mediante Mermaid.js)*

```mermaid
flowchart TD
    %% Definición de estilos
    classDef gov fill:#1e293b,stroke:#334155,color:#ffffff,stroke-width:2px
    classDef infra fill:#0f766e,stroke:#115e59,color:#ffffff,stroke-width:2px
    classDef config fill:#1d4ed8,stroke:#1e40af,color:#ffffff,stroke-width:2px
    classDef userAction fill:#b45309,stroke:#92400e,color:#ffffff,stroke-width:2px
    classDef risk fill:#b91c1c,stroke:#7f1d1d,color:#ffffff,stroke-width:2px
    classDef success fill:#15803d,stroke:#14532d,color:#ffffff,stroke-width:2px
    classDef pedag fill:#6d28d9,stroke:#5b21b6,color:#ffffff,stroke-width:2px

    %% FASE 0: Gobernanza
    subgraph F0 ["FASE 0: Gobernanza, Ética y Alcance"]
        A[Autorización Formal de Dirección / TI]:::gov --> B[Alineación con el SOC / Helpdesk]:::gov
        B --> C[Definición del Grupo Piloto y Reglas No Punitivas]:::gov
    end

    %% FASE 1: Infraestructura
    subgraph F1 ["FASE 1: Despliegue Técnico Local (Gophish)"]
        C --> D[Descarga de Binario desde GitHub Releases]:::infra
        D --> E[Configuración de config.json]:::infra
        E --> E1[Admin Server: 127.0.0.1:3333 TLS]:::infra
        E --> E2[Phish Server: 0.0.0.0:80 HTTP]:::infra
        E1 & E2 --> F[Primer Arranque y Cambio de Password Temporal]:::infra
    end

    %% FASE 2: Configuración de los 4 Pilares
    subgraph F2 ["FASE 2: Configuración de Componentes en Gophish"]
        F --> G1[1. Sending Profile<br/>Configuración de Relay SMTP]:::config
        F --> G2[2. Landing Page<br/>Página Educativa 'Teachable Moment'<br/>Sin guardar contraseñas reales]:::config
        F --> G3[3. Email Template<br/>Pretexto asistido por IA + Variables<br/>FirstName y URL rastreada]:::config
        F --> G4[4. Users & Groups<br/>Importación CSV del Grupo Piloto]:::config
    end

    %% FASE 3: Ejecución
    subgraph F3 ["FASE 3: Lanzamiento y Vector de Entrega"]
        G1 & G2 & G3 & G4 --> H[Creación y Lanzamiento de Campaña]:::config
        H --> I[Generación de Token Único ?rid=ID por Usuario]:::config
        I --> J[Entrega de Correo en Bandeja del Colaborador]:::userAction
    end

    %% FASE 4: Árbol de Decisión del Usuario
    subgraph F4 ["FASE 4: Respuesta del Colaborador y Telemetría"]
        J --> K{¿Qué acción toma<br/>el colaborador?}:::userAction

        %% Camino 1: Reporte (Éxito)
        K -->|Identifica señales de alerta| L1[No hace clic y reporta al SOC / TI]:::success
        L1 --> M1[Evento Gophish: Reported]:::success
        M1 --> N1[Refuerzo Positivo y Reconocimiento]:::success

        %% Camino 2: Apertura pasiva
        K -->|Solo abre el correo| L2[Carga píxel de rastreo y cierra]:::userAction
        L2 --> M2[Evento Gophish: Email Opened]:::userAction

        %% Camino 3: Clic en enlace
        K -->|Cae en urgencia / autoridad| L3[Hace clic en el enlace rastreado]:::risk
        L3 --> M3[Evento Gophish: Clicked Link]:::risk

        %% Camino 4: Envío de formulario
        M3 --> K2{¿Intenta ingresar<br/>credenciales?}:::risk
        K2 -->|No, nota la anomalía| O1[Visualiza Landing Page Educativa]:::pedag
        K2 -->|Sí, envía formulario| M4[Evento Gophish: Submitted Data<br/>Credencial descartada por seguridad]:::risk
        M4 --> O1
    end

    %% FASE 5: Cierre Pedagógico y Mejora Continua
    subgraph F5 ["FASE 5: Debriefing, Métricas y Mejora Continua"]
        O1 --> P1[Teachable Moment Inmediato:<br/>Explicación de las 5 banderas rojas]:::pedag
        P1 --> P2[Asignación de Microcurso de Refuerzo 5 min]:::pedag
        N1 & M2 & P2 --> Q[Consolidación Anónima de Métricas:<br/>Click Rate vs. Report Rate y MTTR]:::gov
        Q --> R[Ajuste de Dificultad para Próximo Ciclo]:::gov
    end
```

### Arquitectura de Red del Ejercicio (Vista Esquemática)

```text
+-----------------------------------------------------------------------+
|                       RED INTERNA DE LABORATORIO                      |
|                                                                       |
|  +--------------------+         HTTPS (:3333)        +-------------+  |
|  | Administrador / TI | ---------------------------> |             |  |
|  +--------------------+                              |  SERVIDOR   |  |
|                                                      |   GOPHISH   |  |
|  +--------------------+          SMTP (:25/587)      |             |  |
|  | Relay SMTP Interno | <--------------------------- | (SQLite DB) |  |
|  +--------------------+                              +-------------+  |
|            |                                                ^         |
|            | 1. Envía correo con enlace único (?rid=xyz)    |         |
|            v                                                |         |
|  +--------------------+                                     |         |
|  |   Colaborador      | ------------------------------------+         |
|  | (Grupo Piloto)     |  2. Clic en enlace -> HTTP (:80)              |
|  +--------------------+  3. Recibe "Teachable Moment" (Landing Page)  |
+-----------------------------------------------------------------------+
```

---

## 🛠️ Requisitos y Consideraciones de Gobernanza
* **Autorización:** Todo ejercicio debe contar con aprobación formal de la organización (Dirección / TI) y realizarse exclusivamente con fines pedagógicos.
* **Sistema Operativo:** Linux (Ubuntu/Debian), Windows o macOS. Esta guía detalla el despliegue sobre **Linux de 64 bits**.
* **Puertos requeridos:**
  * `3333/TCP`: Panel de administración web (restringido a `127.0.0.1` o red de gestión).
  * `80/TCP` (o `443/TCP`): Servidor web de simulación que presenta la página educativa.

---

## 🚀 Paso 1: Descarga e Instalación de Gophish

1. **Crear el directorio y descargar el binario oficial:**
   Ejecuta en la terminal de tu servidor:
   ```bash
   mkdir -p /opt/gophish && cd /opt/gophish

   # Descargar la versión precompilada desde GitHub Releases (ejemplo: v0.12.1)
   wget https://github.com/gophish/gophish/releases/download/v0.12.1/gophish-v0.12.1-linux-64bit.zip

   # Descomprimir y asignar permisos de ejecución
   unzip gophish-v0.12.1-linux-64bit.zip
   chmod +x gophish
   ```

2. **Configurar los parámetros de red (`config.json`):**
   Edita el archivo `config.json` para definir las interfaces de escucha:
   ```json
   {
     "admin_server": {
       "listen_url": "127.0.0.1:3333",
       "use_tls": true
     },
     "phish_server": {
       "listen_url": "0.0.0.0:80",
       "use_tls": false
     },
     "db_name": "sqlite3",
     "db_path": "gophish.db"
   }
   ```
   * **`admin_server.listen_url`**: Mantener en `127.0.0.1:3333` para acceso local o vía túnel SSH.
   * **`phish_server.listen_url`**: Configurado en `0.0.0.0:80` para recibir las conexiones de los usuarios cuando hacen clic en el enlace de la simulación.

---

## 🔑 Paso 2: Primer Inicio y Acceso Administrativo

1. **Ejecutar Gophish:**
   ```bash
   sed -i 's/127.0.0.1:3333/0.0.0.0:3333/g' config.json
   sudo ./gophish
   # En otra ventana ejecutar:
   wget -O /opt/mailhog https://github.com/mailhog/MailHog/releases/download/v1.0.1/MailHog_linux_amd64 && chmod +x /opt/mailhog && nohup /opt/mailhog > /opt/mailhog.log 2>&1 &
   ```
2. **Obtener la contraseña temporal:**
   En la primera ejecución, Gophish imprime en la terminal una contraseña generada aleatoriamente para el usuario `admin`:
   ```text
   level=info msg="Please login with the username admin and the password a1b2c3d4e5f6..."
   ```
3. **Primer inicio de sesión:**
   * Abre en el navegador `https://127.0.0.1:3333` (acepta la advertencia del certificado autofirmado).
   * Ingresa con el usuario `admin` y la contraseña temporal.
   * Define una nueva contraseña robusta cuando el sistema lo solicite.

---

## ⚙️ Paso 3: Configuración de los Cuatro Pilares en Gophish

Configura los módulos del menú lateral izquierdo siguiendo este orden:

### 1. Perfil de Envío (`Sending Profiles`)
Define el servidor de correo que despachará los mensajes de la simulación:
* Ve a **Sending Profiles** > **New Profile**.
* **Name:** `SMTP Relé Interno`.
* **From:** `Seguridad y Operaciones TI <notificaciones@seguridad-simulada.local>`.
* **Host:** Dirección y puerto de tu servidor SMTP autorizado (ej. `127.0.0.1:1025` si usas *MailHog/Mailpit* en laboratorio, o el relay interno corporativo).
* Haz clic en **Send Test Email** para verificar la conectividad antes de guardar.

### 2. Página de Destino Educativa (`Landing Pages`)
En lugar de robar contraseñas reales, se configura una página de **retroalimentación inmediata (*Teachable Moment*)**:
* Ve a **Landing Pages** > **New Page**.
* **Name:** `Teachable Moment - Concientización Interna`.
* En el editor **HTML**, inserta la plantilla formativa:
  ```html
  <!DOCTYPE html>
  <html lang="es">
  <head>
    <meta charset="UTF-8">
    <title>Ejercicio de Concientización</title>
  </head>
  <body style="font-family: Arial, sans-serif; background-color: #f4f6f9; text-align: center; padding: 40px;">
    <div style="background: #ffffff; max-width: 650px; margin: 0 auto; padding: 30px; border-radius: 8px; box-shadow: 0 2px 10px rgba(0,0,0,0.1);">
      <h2 style="color: #c0392b;">¡Atención! Esto ha sido una simulación autorizada de seguridad</h2>
      <p>Tranquilo(a), tu equipo y tus credenciales <strong>están completamente a salvo</strong>.</p>
      <div style="background: #eef6ff; border-left: 5px solid #1d4ed8; padding: 15px; text-align: left; margin: 25px 0;">
        <h4>🚩 Señales de alerta que debiste identificar en el correo:</h4>
        <ul>
          <li><strong>Sentido de urgencia artificial:</strong> Amenaza de suspensión en 24 horas.</li>
          <li><strong>Remitente inusual:</strong> El dominio no corresponde al canal oficial de TI.</li>
          <li><strong>Solicitud crítica:</strong> El área de TI jamás solicita validar contraseñas mediante enlaces por correo.</li>
        </ul>
      </div>
      <p>Si detectas un correo similar en el futuro, no hagas clic y repórtalo inmediatamente a <strong>seguridad@empresa.local</strong>.</p>
    </div>
  </body>
  </html>
  ```
* *Nota de privacidad:* Si incluyes un formulario de prueba y marcas `Capture Submitted Data`, asegúrate de dejar **desmarcada** la opción `Capture Passwords` para no almacenar ninguna credencial en texto claro.

### 3. Plantilla de Correo (`Email Templates`)
Crea el pretexto de ingeniería social utilizando las etiquetas dinámicas de Gophish:
* Ve a **Email Templates** > **New Template**.
* **Name:** `Migración Portal de Autenticación`.
* **Subject:** `[IMPORTANTE] Validación obligatoria: Migración del portal de acceso`.
* En la pestaña **HTML**, utiliza las variables de plantilla de Gophish:
  * `{{.FirstName}}`: Nombre del colaborador.
  * `{{.URL}}`: Enlace único rastreado que apunta a tu *Landing Page*.
  ```html
  <p>Estimado(a) {{.FirstName}},</p>
  <p>Como parte de la actualización de seguridad programada para este fin de semana, es obligatorio confirmar la vigencia de su cuenta corporativa en las próximas 24 horas para evitar el bloqueo temporal de sus accesos:</p>
  <p style="margin: 25px 0;">
    <a href="{{.URL}}" style="background-color: #1d4ed8; color: #ffffff; padding: 12px 20px; text-decoration: none; border-radius: 5px; font-weight: bold;">
      Validar Mis Credenciales Ahora
    </a>
  </p>
  <p>Por políticas de confidencialidad operativa, no reenvíe este mensaje a otras áreas.</p>
  <p>Atentamente,<br><strong>Dirección de Infraestructura y Operaciones TI</strong></p>
  ```
* Marca la casilla **Add Tracking Image** para registrar el evento de apertura del mensaje.

### 4. Usuarios y Grupos (`Users & Groups`)
* Ve a **Users & Groups** > **New Group**.
* **Name:** `Grupo Piloto - Finanzas y TI`.
* Añade los destinatarios manualmente o importa una plantilla CSV con el formato:
  ```csv
  First Name,Last Name,Email,Position
  Carlos,Mendoza,cmendoza@empresa.local,Analista Contable
  Ana,Salazar,asalazar@empresa.local,Especialista TI
  ```

---

## 🎯 Paso 4: Lanzamiento de la Campaña (`Campaigns`)

1. Ve a **Campaigns** > **New Campaign**.
2. Completa los campos de ejecución:
   * **Name:** `Campaña Awareness Q1 - Pretexto de Urgencia TI`.
   * **Email Template:** `Migración Portal de Autenticación`.
   * **Landing Page:** `Teachable Moment - Concientización Interna`.
   * **URL:** Dirección IP o dominio interno donde escucha el puerto 80 de Gophish (ej. `http://192.168.1.50` o `http://entrenamiento.interno.lan`).
   * **Launch Date:** Fecha y hora de inicio del ejercicio.
   * **Sending Profile:** `SMTP Relé Interno`.
   * **Groups:** `Grupo Piloto - Finanzas y TI`.
3. Haz clic en **Launch**.

---

## 📈 Paso 5: Monitoreo de Métricas y Cierre Pedagógico

En la vista de resultados de la campaña (`Results`), Gophish traza la línea de tiempo de cada destinatario mediante los siguientes estados:

| Métrica en Gophish | Significado Operativo | Acción en el Programa de Awareness |
| :--- | :--- | :--- |
| **Email Sent** | Correo entregado por el servidor SMTP. | Validar tasa de entrega efectiva. |
| **Email Opened** | El usuario abrió el correo (cargó el píxel). | Medición de alcance base. |
| **Clicked Link** | El usuario hizo clic en el enlace `{{.URL}}`. | El usuario desplegó el *Teachable Moment* inmediato. |
| **Submitted Data** | El usuario envió datos en un formulario. | Asignar microentrenamiento de refuerzo de 5 minutos. |
| **Email Reported** | El usuario reportó el correo al equipo de TI/SOC. | **Indicador clave de éxito:** emitir reconocimiento positivo. |

### Principios de Debriefing y Mejora Continua
1. **Cultura sin culpa (*Blameless Culture*):** Nunca exhibir listas nominales de quiénes hicieron clic. Los reportes para la gerencia se presentan de forma agregada por departamento.
2. **Enfoque en el tiempo de reporte (MTTR):** El objetivo no es solo reducir los clics, sino lograr que el primer reporte al SOC ocurra en los primeros minutos tras el lanzamiento de la campaña.
3. **Cierre del ciclo:** Exportar los resultados en CSV desde Gophish para comparar la evolución conductual frente a la siguiente campaña trimestral.
