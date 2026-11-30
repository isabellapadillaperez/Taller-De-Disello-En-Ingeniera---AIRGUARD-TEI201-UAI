# AIRGUARD — Monitoreo de Calidad de Aire y Ventilación Asistida para Talleres Mecánicos

**Curso:** Taller de Diseño en Ingeniería (TEI201) — Universidad Adolfo Ibáñez (Peñalolén)  
**Equipo — Grupo 10:** Isabella Padilla, Agustín Acuña y Nicolás Contreras  
**Lema:** *"Airguard: respirar mejor, trabajar tranquilo"*

---

## 1. Contexto y Problemática

En talleres mecánicos, los trabajadores suelen quedar expuestos durante periodos prolongados (15 a 40 minutos o más) a gases de escape, motores en ralentí y vapores de solventes, especialmente en zonas con *"bolsones de aire estancado"* al fondo del recinto. A esto se suma que el transporte representa cerca del **45%** de los contaminantes, que el uso de mascarillas resulta incómodo o se lleva bajo la barbilla durante tareas exigentes, que los ventiladores de pedestal suelen recircular el aire sin renovar adecuadamente y que muchos riesgos se naturalizan en la rutina diaria pese a generar sofocación, pausas hacia el portón, cefaleas y ardor ocular.

**Alineación con Objetivos de Desarrollo Sostenible (ODS):**
- **ODS 3 (Salud y Bienestar):** Reducir la exposición a contaminantes atmosféricos y vapores nocivos en el entorno laboral.
- **ODS 8 (Trabajo Decente y Crecimiento Económico):** Mejorar las condiciones de seguridad e higiene laboral sin entorpecer la movilidad ni el trabajo manual del mecánico.

---

## 2. Solución y Arquitectura General

**AIRGUARD** es un dispositivo portátil y ergonómico de monitoreo de calidad de aire y extracción/ventilación asistida diseñado para acompañarse mediante **arnés corporal** (manos libres) en talleres mecánicos.

- **Detección continua:** Mide señales analógicas asociadas a gases y vapores mediante un sensor **MQ-135** conectado a un microcontrolador **ESP32**.
- **Visualización en tiempo real:** Muestra el estado del aire y la concentración estimada en **PPM** sobre una pantalla **OLED I2C de 1.3" (controlador SH1106)**.
- **Respuesta y ventilación:** Integra etapa de control y extracción mediante microventiladores de 5V (tipo Raspberry Pi) accionados a través de **transistor NPN S8050 en configuración emisor común** (base con resistencia de $1\text{ k}\Omega$, emisor a GND y colector al retorno de los ventiladores, evolucionando desde la etapa inicial con módulo MOSFET / IRF520).

---

## 3. Modelo 3D y Diseño Mecánico

La estructura está pensada para alojar de forma ordenada la electrónica y facilitar el acceso interno mediante un sistema de **tapa trasera deslizable vertical**, junto con anclajes para arnés regulable y rejillas/aberturas de ventilación.

**Archivos y piezas del modelo 3D:**
- `carcasa.stl` — Carcasa principal impresa en 3D con alojamiento para componentes, calado frontal para pantalla OLED SH1106, acople superior/recámara para el sensor MQ-135, anclajes para arnés y aberturas de flujo de aire.
- `tapa_deslizante.stl` — Tapa trasera de cierre deslizable vertical para acceso y mantención interna.
- Piezas / referencias complementarias del conjunto: `Caja ventilador.stl`, `Solo placa con sensor.stl`, `Gancho grande.stl` y `Gancho cuadrado.stl`.

> **Sugerencia de imágenes en el repo:** Guarda tus capturas en `/images` y enlázalas aquí (por ejemplo: `![Desglose del prototipo](images/desglose-airguard.png)`, `![Uso con arnés](images/prototipo-arnes.jpg)` y `![Circuito final](images/circuito-s8050.jpg)`).

---

## 4. Hardware y Conexiones

- **Microcontrolador:** ESP32 Dev Module.
- **Sensor de gases:** MQ-135 conectado al pin analógico **GPIO 34** (mediante divisor de tensión resistivo para mantener la señal dentro del rango seguro de 3.3V del ADC).
- **Pantalla OLED:** Display I2C de 1.3" (**SH1106**, `128x64`) con librería `U8g2` en **GPIO 21 (SDA)** y **GPIO 22 (SCL)**.
- **Etapa de control y ventilación:** Control por pin digital/PWM (ej. **GPIO 25**) hacia el **transistor S8050 (emisor común)** con resistencia de base de $1\text{ k}\Omega$ para gobernar los microventiladores de 5V.

---

## 5. Firmware y Umbrales de Operación

- **Archivo fuente:** `AIRGUARD_MQ135_OLED.zip` (o código en `/firmware`).
- **Procesamiento:** Promedio de **15 muestras** analógicas con intervalo de $10\text{ ms}$ y cálculo empírico de concentración en **PPM** (`116.60 * pow(ratio, -2.76)`, acotado entre `350` y `5000` PPM), con salida por puerto serie (`115200` baudios).

### Umbrales de Calidad de Aire en Pantalla

| Concentración (PPM) | Diagnóstico en Pantalla | Interpretación Operativa |
| :--- | :--- | :--- |
| `< 800 PPM` | **BUENA** | Condición base / entorno ventilado |
| `800 - 1600 PPM` | **REGULAR** | Presencia moderada de gases o solventes; atención preventiva |
| `> 1600 PPM` | **PELIGRO!** | Concentración elevada / condición crítica en el taller |

---

## 6. Protocolo de Validación Física

Pruebas realizadas con el circuito montado (**ESP32 + MQ-135 + OLED SH1106**):

1. **Línea base:** En aire ambiente limpio, el sistema inicia y estabiliza en lectura baja (`Estado: BUENA`, alrededor de `350 PPM`).
2. **Respuesta a gas/hidrocarburos volátiles:** Al acercar una emisión de gas butano al sensor, se activa el indicador LED físico del módulo y la pantalla conmuta a `Estado: PELIGRO!`, subiendo hasta el tope de lectura (`5000 PPM`).
3. **Recuperación:** Al retirar el gas y ventilar la zona, la concentración disminuye progresivamente hasta volver a la condición basal.

---

## 7. Estructura Sugerida del Repositorio

```text
AIRGUARD/
├── README.md
├── firmware/               # Código del ESP32 / AIRGUARD_MQ135_OLED.zip
├── hardware/               # Archivos .stl (carcasa.stl, tapa_deslizante.stl, etc.) y esquemas
├── images/                 # Lámina de desglose, fotos con arnés, modelo 3D y circuito final
└── docs/                   # Documentación técnica, guion del pitch (3 min) y evidencias de prueba
