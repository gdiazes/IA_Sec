
# Guía Paso a Paso para Estudiantes
## Laboratorio 10: Simulador Web "SOC Andina" — Plan de Resiliencia con IA

> **Objetivo:** Operar un **SOC** (*Security Operations Center* / Centro de Operaciones de Seguridad) durante la caída de su motor de **IA** (*Artificial Intelligence* / Inteligencia Artificial), recoger evidencias reales de la simulación y entregar un **BCP** (*Business Continuity Plan* / Plan de Continuidad del Negocio) ejecutivo de **máximo 2 páginas en formato PDF** (*Portable Document Format* / Formato de Documento Portátil).

---

### Requisitos y recomendaciones previas
* **Navegador:** Abrir el enlace del simulador en **Google Chrome**, **Microsoft Edge** o **Firefox**.
* **Guardado automático:** Todo lo que escriban se guarda automáticamente en el navegador. No pulsen el botón `Reiniciar` salvo que deseen borrar todo y comenzar desde cero.
* **Dudas sobre siglas:** Pueden consultar en cualquier momento el botón **`Glosario de Siglas`** ubicado en la barra superior derecha (incluye el nombre en inglés y español de cada término).

---

## PASO 0 · Registro del equipo y datos base del escenario (5 min)

1. En el panel derecho (**Constructor del Plan de Continuidad**), abran la pestaña **`Equipo`**.
2. Registren el nombre del grupo, la sección y distribuyan los 4 roles de manera equitativa:
   * **Integrante 1:** Coordinador del documento + **Componente 1** (Detección y declaración).
   * **Integrante 2:** **Componente 2** (Activación del modo manual y filtros).
   * **Integrante 3:** **Componentes 3 y 4** (Top 5 alertas críticas y Escalamiento a Nivel 3).
   * **Integrante 4:** **Componente 5** (Lista de verificación de restauración segura).

### Datos fijos de "SOC Andina" que deben respetar en todo el plan:
* **Organización:** Mediana entidad financiera peruana regulada por la **SBS** (*Superintendency of Banking, Insurance and Private Pension Fund Administrators* / Superintendencia de Banca, Seguros y Administradoras de Fondos de Pensiones) y sujeta a la **Ley N° 29733** (Protección de Datos Personales).
* **Dotación disponible en el turno (09:30 h):** `1 Supervisor de turno`, `1 Ingeniero de guardia`, `4 Analistas L1` (*Level 1* / Nivel 1 — triaje) y `2 Analistas L2` (*Level 2* / Nivel 2 — investigación y contención).
* **Carga de alertas:** `~125 alertas/hora` en horario pico laboral.
* **Metas de continuidad:**
  * **RTO** (*Recovery Time Objective* / Objetivo de Tiempo de Recuperación) de **Modo Degradado:** `≤ 30 minutos`.
  * **RTO de Restauración Total de la IA:** `4 horas`.
  * **RPO** (*Recovery Point Objective* / Objetivo de Punto de Recuperación): `0 alertas perdidas` en ingesta del **SIEM** (*Security Information and Event Management* / Gestión de Información y Eventos de Seguridad).
* **Alcance de la IA:** La IA opera en **Nivel 0 / soporte L1** (triaje y priorización). El **Nivel 3** —**CISO** (*Chief Information Security Officer* / Director de Seguridad de la Información) y Comité de Crisis— es estrictamente humano.

---

## PASO 1 · Fase 1: Observar la línea base normal (3 min)

Antes de provocar la crisis, observen la consola izquierda durante 1 a 2 minutos y **tomen nota de los valores normales**:

| Dato a observar en pantalla | Dónde mirarlo | Para qué les servirá |
| :--- | :--- | :--- |
| **Latencia normal del motor de IA** (`~190 ms`) | Barra superior → `Estado Motor IA` | Referencia para verificar el retorno a la normalidad en el **Comp. 5**. |
| **Carga normal de 4 Analistas L1** (`~20 %`) | Medidor verde de carga L1 | Compararla luego contra la saturación sin IA en el **Comp. 2**. |
| **Clasificación automática** (`IA: BAJA / CRÍTICA`) | Tarjetas en la consola oscura | Entender qué capacidad exacta se pierde al caer la IA. |

* **Acción para avanzar:** Cuando el docente lo indique, pulsen el botón rojo **`Provocar Fallo del Motor de IA (Iniciar Crisis)`**.

---

## PASO 2 · Fase 2: Detectar el fallo y fijar `T0` → Completa el Componente 1 (10 min)

Al iniciar la crisis, el sistema simula la caída total del motor de IA. Ejecuten en orden los **3 botones** del aviso rojo:
1. **`1. Ejecutar Health Check IA`** (verificación técnica de salud).
2. **`2. Verificar RPO=0 en SIEM`** (comprobar que los registros crudos siguen guardándose).
3. **`3. Declarar Incidente (Fijar T0)`** (*Time Zero* / Tiempo Cero).

### Datos exactos que deben tomar de esta fase para redactar `Comp. 1: Detección`:
* **Indicadores de falla mostrados en pantalla:**
  * Tiempo sin procesar alertas (`> 5 minutos`).
  * Latencia disparada (`> 12,000 ms`).
  * Código y tasa de error (`HTTP 503` — *Hypertext Transfer Protocol* / Protocolo de Transferencia de Hipertexto — y `100 %` de errores de **API** [*Application Programming Interface* / Interfaz de Programación de Aplicaciones]).
* **Verificación de RPO = 0:** Observar que el contador `Logs SIEM (RPO=0)` sigue incrementándose aunque la IA esté caída.
* **Hora de inicio (`T0`):** Anotar la hora exacta en que declararon el incidente y a quién se debe notificar (**CISO** y **TI** [*Information Technology* / Tecnologías de la Información]).

---

## PASO 3 · Fase 3: Operar en Modo Degradado → Completa Componentes 2, 3 y 4 (40 min)

En cuanto fijan `T0`, comienza a correr el cronómetro superior de **RTO Modo Degradado (Meta ≤ 30 min simulados)** y las alertas entran con etiqueta `SIN CLASIFICAR`.

### A. Qué hacer en la consola izquierda:
1. **Observen brevemente el efecto FIFO (1 minuto):** Sin activar filtros, miren cómo sube la barra de carga de los 4 analistas L1 hacia rojo (**`SATURADO`**). Esto demuestra en vivo por qué el triaje en orden de llegada —**FIFO** (*First In, First Out* / Primero en Entrar, Primero en Salir)— colapsa frente a 125 alertas/hora.
2. **Activen los 5 Filtros Deterministas de Contingencia:** Marquen las 5 casillas para suprimir el ruido y concentrar al equipo solo en amenazas críticas. Al marcar los 5, el reloj superior **detendrá y registrará su tiempo real de RTO logrado**.
3. **Clasifiquen las alertas visibles usando los 3 botones de acción:**
   * **`Descartar ruido`** si es un evento menor o rutinario.
   * **`Escalar a L2`** para investigación técnica y contención reversible.
   * **`Escalar Nivel 3 (CISO)`** cuando confirmen un incidente crítico (ransomware, exfiltración masiva, compromiso de administrador de dominio o fraude en tesorería).

### B. Datos exactos a tomar de esta fase para sus Componentes 2, 3 y 4:

* **Para `Comp. 2: Modo Manual`:**
  * Tiempo de **RTO Modo Degradado** logrado por el equipo (barra superior).
  * Porcentaje de carga L1 **sin filtros (FIFO)** vs. **con los 5 filtros activos**.
  * Distribución concreta de la dotación real (`1 Supervisor`, `1 Ingeniero`, `4 L1`, `2 L2`) en las 4 ventanas de la matriz (`0:00–0:15 h`, `0:15–0:30 h`, `0:30–2:00 h` y control a la `1:00 h`).
* **Para `Comp. 3: Top 5` (tomen los datos técnicos reales que aparecen en las tarjetas de alertas):**
  * **Orígenes y palabras clave observadas en consola:**
    1. **Ransomware:** alertas de **EDR** (*Endpoint Detection and Response* / Detección y Respuesta en Puntos Finales), `vssadmin delete shadows`, cifrado masivo `.locked`.
    2. **Exfiltración de datos:** egresos de `4.2 GB` desde **BD** (*Database* / Base de Datos) de clientes, exportación masiva de registros sensibles (conectar con **Ley N° 29733** y **SBS**).
    3. **Credenciales privilegiadas:** creación anómala en grupo `Domain Admins`, actividad `Kerberoasting` / `DCSync`.
    4. **Phishing / BEC** (*Business Email Compromise* / Compromiso de Correo Electrónico Empresarial): regla de reenvío externo en buzón de Tesorería, suplantación de gerencia para transferencia urgente.
    5. **C2** (*Command and Control* / Comando y Control): *beaconing* hacia un **IOC** (*Indicator of Compromise* / Indicador de Compromiso) malicioso, tunelización **DNS** (*Domain Name System* / Sistema de Nombres de Dominio).
* **Para `Comp. 4: Nivel 3`:**
  * Cantidad de incidentes confirmados que escalaron en el contador **`Escalados L3 (CISO)`**.
  * Los 5 disparadores objetivos: incidente crítico confirmado, incumplimiento de RTO (`> 30 min` degradado o `> 4 h` total), saturación severa (`> 30–40 %` sin revisar), sospecha de ciberataque sobre la IA y obligación regulatoria (**SBS Resoluciones N° 877-2020 y 504-2021** / **Ley N° 29733**).

* **Acción para avanzar:** Cuando terminen el triaje y redacten los Componentes 1 al 4, pulsen el botón verde **`Proveedor reporta IA disponible → Pasar a Fase 4 (Restauración)`**.

---

## PASO 4 · Fase 4: Restauración segura (5 Compuertas) → Completa el Componente 5 (20 min)

El botón final de retorno a producción estará bloqueado hasta superar las **5 compuertas obligatorias**. Recojan los datos que arroja cada compuerta para llenar la tabla de la pestaña **`Comp. 5: Restauración`** (Ítem, Responsable y Evidencia):

| Compuerta en el simulador | Qué deben ejecutar | Datos exactos a recoger para el Componente 5 |
| :--- | :--- | :--- |
| **1. Estabilidad y causa raíz** | Pulsar `Confirmar estabilidad y causa raíz`. | Estabilidad `15 min`, latencia `185 ms`, errores `0 %`, Ticket **P1** (*Priority 1* / Prioridad 1): fallo de memoria sin intrusión. |
| **2. Integridad del modelo** | Pulsar `Verificar hash y versión estable`. | Versión verificada `modelo-siem-v4.2-known-good` y coincidencia criptográfica **SHA-256** (descarta manipulación). |
| **3. Lote de prueba (50 alertas)** | Pulsar `Ejecutar lote de 50 alertas`. | Precisión real (`48/50 = 96 %`) y `0 incidentes críticos omitidos`. |
| **4. Procesamiento de Backlog (`500 alertas`)** | *(Opcional)* Observar qué pasa si pulsan `Volcar de golpe` (CPU llega a `100 %`, el servicio colapsa y `Backlog pendiente` **no baja de 500**). Luego pulsar **`Ingesta controlada (Throttling: 50 alertas/min)`**. | Ver cómo `Backlog pendiente` desciende de **`500 → 0`** con carga estable en **`42 %`**. |
| **5. Conciliación y traspaso L3** | Pulsar `Ejecutar conciliación y confirmar traspaso L3`. | Confirmación de `RPO = 0`, `0 duplicados` y número exacto de casos en **`Escalados L3 (CISO)`** que continúan en **gestión humana independiente** (recuerden: la IA no cierra incidentes de Nivel 3). |

* **Acción de cierre:** Pulsen **`Aprobar Retorno a Producción y Cerrar Incidente de Continuidad`** y lean ambos recuadros de cierre (cierre de continuidad tecnológica vs. seguimiento humano de Nivel 3).

---

## PASO 5 · Revisión final y exportación del entregable en PDF (10 min)

Antes de generar su archivo final, verifiquen estos 4 puntos en el panel derecho:
1. **`Progreso BCP:`** Todos los campos de los 5 componentes están completos (cercano o igual al `100 %`).
2. **`Palabras redactadas:`** Mantenerse por debajo de `~1,100 palabras` (texto conciso y ejecutable, sin exceder **2 páginas**).
3. **Coherencia técnica:** Los tiempos (RTO 30 min / 4 h), la dotación (4 L1 + 2 L2) y las evidencias coinciden con lo ocurrido en su simulación.
4. **Exportación correcta a PDF:**
   * Pulsen **`Exportar PDF (≤ 2 págs)`** en la barra superior.
   * En la ventana de impresión seleccionen:
     * **Destino:** `Guardar como PDF`.
     * **Tamaño de papel:** `A4`.
     * **Más opciones → Gráficos de fondo:** **Activado** (obligatorio para que aparezcan los encabezados y el **Sello de Evidencia del Simulador**).
   * Verifiquen en la vista previa que el documento tenga **máximo 2 páginas** (si pasa a 3, reduzcan texto redundante o ajusten la escala a `90 %`).
   * Guarden el archivo como `Lab10_GrupoXX_BCP.pdf` y súbanlo al aula virtual.

---

## Mapa Rápido de Verificación (Datos del Simulador → Plan BCP)

| Dato capturado en el simulador | Componente donde debe aparecer |
| :--- | :--- |
| Latencia > 12,000 ms, `HTTP 503`, > 5 min sin procesar, `RPO = 0`, hora `T0` | **Componente 1** (Detección y declaración) |
| Saturación por FIFO vs. 5 filtros deterministas, tiempo RTO logrado, roles (4 L1 + 2 L2) | **Componente 2** (Modo manual — 2 horas) |
| Patrones técnicos reales de las alertas (`vssadmin`, `4.2 GB`, `Domain Admins`, `Tesorería`, `beaconing`) | **Componente 3** (Top 5 alertas críticas) |
| Incidentes confirmados (`Escalados L3`), umbrales de RTO (30 min / 4 h), SBS y Ley N° 29733 | **Componente 4** (Escalamiento Nivel 3) |
| Latencia `185 ms`, hash `SHA-256`, lote `48/50`, *throttling* `500 → 0`, conciliación + traspaso L3 + *post-mortem* | **Componente 5** (Checklist de restauración) |
| **Sello de Evidencia del Simulador** (se inserta automáticamente al exportar el PDF) | **Cabecera del PDF final (Evidencia auditable)** |
