# Estimación y control de torque de un motor de CD con ESP32

> **Proyecto del 3er parcial** ·
> Equipo: Lomas Pérez Santiago y Covarrubias Sánchez Estefhany Betzabe
>  · Materia: Microrobotica · CETI · 

---

## 1. Descripción del proyecto

En un motor de corriente directa (CD) el **torque es proporcional a la corriente** que circula por la armadura:

```
τ = Kt · I
```

donde:

| Símbolo | Significado | Unidades |
|---------|-------------|----------|
| τ | Torque entregado por el eje | N·m |
| Kt | Constante de torque del motor | N·m/A |
| I | Corriente del motor | A |

Gracias a esta relación es posible **estimar el torque sin un sensor de torque**: basta medir la corriente. Este proyecto hace dos cosas:

1. **Medición y calibración:** calibrar un sensor de corriente (ACS712-05B), obtener la constante Kt del motor y graficar corriente y torque estimado en tiempo real.
2. **Control de torque:** implementar un lazo de control **PI de corriente** en un ESP32. El usuario indica un *torque objetivo*, el ESP32 lo convierte a *corriente objetivo* (`I = τ / Kt`) y ajusta el PWM del puente H para mantenerla, incluso si el eje es frenado con la mano o una carga.

---

## 2. Materiales y hardware

| Componente | Función |
|------------|---------|
| ESP32 (MicroPython) | Microcontrolador: lee sensores, ejecuta el control y genera el PWM |
| Driver de motor BTS7960 (IBT-2), puente H | Maneja la potencia del motor en ambos sentidos |
| Motor de CD con encoder | Actuador; el encoder entrega posición/velocidad |
| Sensor de corriente ACS712-05B | Mide la corriente del motor (±5 A, 185 mV/A) |
| Sensor infrarrojo | Detecta la posición de inicio (home) |
| Fuente de alimentación para el motor | Alimentación de potencia del puente H |
| Brazo + masa conocida | Para el cálculo experimental de Kt |

---

## 3. Conexiones

### 3.1 Tabla de pines del ESP32

| Constante en el código | GPIO | Conectado a | Descripción |
|------------------------|------|-------------|-------------|
| `PIN_RPWM` | 25 | BTS7960 – RPWM | PWM de giro en un sentido |
| `PIN_LPWM` | 26 | BTS7960 – LPWM | PWM de giro en el sentido contrario |
| `PIN_R_EN` | 27 | BTS7960 – R_EN | Habilitación del lado derecho |
| `PIN_L_EN` | 14 | BTS7960 – L_EN | Habilitación del lado izquierdo |
| `PIN_ENC_A` | 32 | Encoder – canal A | Señal de cuadratura A |
| `PIN_ENC_B` | 33 | Encoder – canal B | Señal de cuadratura B |
| `PIN_ACS` | 34 | ACS712 – OUT | Salida analógica del sensor de corriente |
| `PIN_SENSOR` | 18 | Sensor infrarrojo | Sensor de inicio (home) |

```python
PIN_RPWM = 25
PIN_LPWM = 26
PIN_R_EN = 27
PIN_L_EN = 14

PIN_ENC_A = 32
PIN_ENC_B = 33
PIN_ACS = 34
PIN_SENSOR = 18
```

### 3.2 Notas de cableado

- **Puente H:** `RPWM`/`LPWM` reciben el PWM; `R_EN`/`L_EN` se ponen en alto para habilitar el driver.
- **ACS712 en serie con el motor:** la corriente del motor debe pasar por las terminales del sensor para poder medirla.
- **Nivel de voltaje del ADC:** el ACS712 se alimenta a 5 V y su salida llega hasta ~5 V, pero el ADC del ESP32 solo tolera **3.3 V**. Se debe usar un **divisor de voltaje** en la salida del sensor (_[indicar valores de resistencias usados]_) y compensarlo en el cálculo.
- **GPIO 34** es solo entrada y pertenece al ADC1, por lo que funciona correctamente aun con WiFi apagado.
- **Tierras comunes:** ESP32, driver y sensores deben compartir GND.

## 4. Calibración del sensor de corriente (ACS712-05B)

### Resultados de calibración

| Parámetro | Valor |
|-----------|-------|
| Offset (mV) | 1650 |
| Sensibilidad (mV/A) | 0.066 |
| Ruido (± A) antes del filtro | 0.15 |
| Ruido (± A) después del filtro | 0.02 |

---

## 5. Cálculo de Kt (constante de torque)
5.1 Método con hoja de datos

Con los datos de bloqueo del motor (torque y corriente con el rotor detenido), la constante de torque se aproxima como:

$$K_t \approx \frac{\tau_{bloqueo}}{I_{bloqueo}}$$

Conversión de unidades: la hoja de datos da el torque en kg·cm, por lo que se convierte a N·m (1 kg·cm = 0.0980665 N·m):

$$\tau_{bloqueo} = 5.2\ \text{kg·cm} \times 0.0980665\ \frac{\text{N·m}}{\text{kg·cm}} = 0.5099\ \text{N·m}$$

Cálculo de Kt:

$$K_t \approx \frac{\tau_{bloqueo}}{I_{bloqueo}} = \frac{5.2\ \text{kg·cm}}{2.2\ \text{A}} = \frac{0.5099\ \text{N·m}}{2.2\ \text{A}} = \mathbf{0.2317}\ \frac{\text{N·m}}{\text{A}}$$
Dato (hoja de datos del motor)	Valor
Torque de bloqueo $\tau_{bloqueo}$	5.2 kg·cm = 0.5099 N·m
Corriente de bloqueo $I_{bloqueo}$	2.2 A
Kt (hoja de datos)	0.2317 N·m/A

---

## 6. Explicación del control de torque

El sistema implementado es un **controlador en lazo cerrado Proporcional-Integral (PI) de corriente de armadura**. Regula el torque mecánico del motor de forma indirecta, aprovechando su relación lineal con la corriente:

$$\tau = K_t \cdot I$$

Como el torque es proporcional a la corriente, **controlar el torque equivale a controlar la corriente**.

### 6.1 Diagrama de bloques

```
                 ┌───────────┐   I_obj   ┌────┐  PWM  ┌────────┐   ┌───────┐
 τ_objetivo ───► │ ÷ Kt      │ ────────► │ PI │ ────► │ BTS7960│──►│ Motor │──► τ
                 └───────────┘      ▲    └────┘       └────────┘   └───┬───┘
                                    │ (−)                              │ I
                                    │        ┌────────────────┐        │
                                    └─────── │ ACS712 + filtro │ ◄─────┘
                                             └────────────────┘
```

### 6.2 Funcionamiento del lazo de control (paso a paso)

Cada **40 ms** ($T_s = 0.04\ \text{s}$), el ESP32 ejecuta cinco etapas secuenciales:

1. **Conversión de referencia (torque a corriente).** El usuario fija un torque deseado en N·m y el controlador lo traduce a la corriente necesaria mediante la constante de torque del motor:

   $$I_{objetivo} = \frac{\tau_{objetivo}}{K_t}$$

2. **Retroalimentación y filtrado.** El sensor ACS712 entrega un voltaje proporcional a la corriente real del motor. El código promedia **120 lecturas** del ADC, resta el voltaje de reposo ($V_{cero}$) y aplica un **filtro pasa-bajas exponencial**, obteniendo una corriente limpia ($I_{medida}$) sin el ruido de conmutación del puente H.

3. **Cálculo del error.** Se compara la corriente deseada contra la medida en ese instante:

   $$e(k) = I_{objetivo} - I_{medida}(k)$$

4. **Ley de control PI.** El algoritmo calcula el ciclo de trabajo del PWM (de −100 % a +100 %) sumando dos acciones:

   $$u(k) = \underbrace{K_p \cdot e(k)}_{\text{proporcional}} + \underbrace{K_i \sum e(k) \cdot T_s}_{\text{integral}}$$

   - **Acción proporcional ($K_p \cdot e$):** reacciona de inmediato al tamaño del error actual. Si se frena el eje de golpe, ajusta el PWM al instante.
   - **Acción integral ($K_i \sum e \cdot T_s$):** acumula el error a lo largo del tiempo para eliminar el error en estado estacionario, de modo que el torque estimado alcance exactamente el torque objetivo. Incluye **saturación (anti-windup)**: el acumulador se limita para que no exceda el 100 %.

5. **Actuación (puente H).** La señal de control modula un PWM a **20 kHz** en el pin `RPWM` o `LPWM`, según el signo del torque pedido, variando el voltaje promedio aplicado al motor.

### 6.3 Parámetros del control

| Parámetro | Valor |
|-----------|-------|
| Periodo del lazo $T_s$ | 40 ms |
| Lecturas del ADC promediadas | 120 |
| Frecuencia del PWM | 20 kHz |
| Constante de torque $K_t$ | _[valor usado en el código]_ N·m/A |
| Ganancia proporcional $K_p$ | _[valor]_ |
| Ganancia integral $K_i$ | _[valor]_ |
| Coeficiente del filtro exponencial $\alpha$ | _[valor]_ |
| Límite del PWM (anti-windup) | ±100 % |

### 6.4 ¿Por qué un control PI y no un PID?

En lazos de control de corriente o torque normalmente se omite el término derivativo ($K_d$) por dos razones:

- **Dinámica eléctrica rápida.** La constante de tiempo eléctrica del motor ($L/R$) es muy pequeña, del orden de milisegundos, por lo que la corriente responde casi instantáneamente a los cambios de voltaje y no se necesita predicción derivativa.
- **Sensibilidad al ruido.** La derivada amplifica cualquier variación brusca de alta frecuencia. Como la lectura del ACS712 conserva ruido residual de la conmutación PWM, un término $K_d$ provocaría vibraciones e inestabilidad en el motor.

### 6.5 Principio físico de la compensación

El voltaje en un motor de CD cumple la ecuación:

$$V_{aplicado} = I \cdot R + K_e \cdot \omega$$

donde $K_e \cdot \omega$ es la **fuerza contraelectromotriz (Back-EMF)**, proporcional a la velocidad de giro $\omega$.

Cuando se frena el eje con la mano, la velocidad cae y la Back-EMF disminuye. Con un PWM fijo, la corriente se dispararía y el torque aumentaría sin control. El controlador PI detecta ese incremento en la corriente medida y **reduce automáticamente el ciclo de trabajo del PWM** para compensar la caída de velocidad, manteniendo la corriente (y por tanto el torque aplicado sobre la mano) constante.

El efecto contrario se observa al liberar el eje: el motor acelera, la Back-EMF crece y limita la corriente que puede entrar, por lo que el torque cae a un valor mínimo (el necesario para vencer la fricción interna), como se aprecia en la gráfica de la sección 7.2.

---


## 7. Resultados y gráficas
## 7.1 Clase 1: corriente medida y torque estimado

Corriente medida y torque estimado
<img width="1600" height="254" alt="image" src="https://github.com/user-attachments/assets/23183fad-b089-4565-80ee-e159684b4fb5" />

Línea azul: corriente medida (A).
Línea roja: torque estimado (N·m), calculado como $\tau = K_t \cdot I$.

Con el motor girando libre, la corriente se mantiene muy baja (cercana a 0.05 A) y el torque estimado es casi cero. Al frenar el eje, la corriente sube de forma notoria (hasta alrededor de 0.55–0.6 A) y el torque estimado sube con ella, hasta alrededor de 0.13 N·m. Al soltar el eje, ambas señales regresan a su valor de reposo. Se aprecian dos eventos de frenado (aprox. entre las muestras 75–230 y 365–480).

Esto confirma la relación del proyecto: al aumentar la corriente, aumenta el torque. La curva roja tiene la misma forma que la azul, escalada por $K_t$.
---

Esto confirma la relación del proyecto: **al aumentar la corriente, aumenta el torque**. La curva roja tiene la misma forma que la azul, escalada por $K_t$.

### 7.2 Clase 2: torque objetivo vs. torque estimado

<img width="1600" height="253" alt="image" src="https://github.com/user-attachments/assets/9c369fe2-c403-4783-84ac-6134cac40a07" />

- **Línea azul:** torque objetivo (N·m).
- **Línea roja:** torque estimado (N·m).

La prueba se realizó con un torque objetivo de **0.1 N·m**. Análisis por tramos (el eje X son muestras):

| Muestras | Etapa | Qué ocurre |
|:--------:|-------|------------|
| 50 – 230 | Reposo | El torque objetivo es 0 N·m y el torque estimado se mantiene estable sobre cero, lo que confirma que el offset del sensor ACS712 quedó bien calibrado. |
| 230 – 280 | Respuesta transitoria al escalón | Al pedir 0.1 N·m, el controlador PI responde de inmediato con un leve sobretiro (llega a ~0.11 N·m y oscila una vez) y se estabiliza en menos de 2 segundos. |
| 280 – 750 | Control con carga (eje frenado con la mano) | El PI ajusta el PWM dinámicamente para mantener el torque estimado en 0.1 N·m con error prácticamente nulo. Cerca de la muestra 640 hay una ligera variación en la fuerza aplicada con la mano, que el lazo corrige de inmediato. Este tramo demuestra que el control de torque funciona. |
| 750 – 995 | Liberación del eje (giro en vacío) | Se retira la carga y el eje gira libre. El motor acelera y su fuerza contraelectromotriz (Back-EMF) limita la corriente que puede entrar, incluso con el PWM al 100 %. El torque se estabiliza en ~0.02 N·m, el necesario para vencer la fricción interna. Un motor de CD no puede desarrollar un torque elevado si no tiene una carga contra la cual ejercer fuerza. |
| 995 en adelante | Apagado | La consigna regresa a 0 N·m, el PWM se corta y el torque estimado vuelve limpiamente a cero. |

| Métrica | Valor |
|---------|-------|
| Torque objetivo de prueba | 0.1 N·m |
| Sobretiro máximo | ~0.11 N·m (aprox. 10 %) |
| Error en estado estable (con carga) | Prácticamente nulo |
| Tiempo de establecimiento | Menos de 2 s |
| Comportamiento al frenar el eje | Mantiene 0.1 N·m, corrigiendo las variaciones de la fuerza aplicada |
| Comportamiento sin carga | Se estabiliza en ~0.02 N·m (límite por Back-EMF y fricción interna) |

---

## 8. Cómo ejecutar

1. Conectar el hardware según la sección 3.
2. Cargar `main.py` al ESP32 con MicroPython (MicroPico / Thonny / mpremote).
3. Con el motor detenido, esperar a que termine la calibración del offset del sensor.
4. Abrir **Teleplot** en VS Code y seleccionar el puerto serie del ESP32.
5. Enviar el torque objetivo por el puerto serie y observar las gráficas.
6. Frenar el eje con la mano o con una carga para comprobar que el torque se mantiene.


## 9. Conclusiones

- _[El torque puede estimarse a partir de la corriente gracias a la relación τ = Kt·I.]_
- _[Kt obtenido vs. hoja de datos y a qué se debe la diferencia.]_
- _[Desempeño del control PI y limitaciones observadas.]_


## 10. Referencias

- Hoja de datos del ACS712: https://www.allegromicro.com/-/media/files/datasheets/acs712-datasheet.pdf
- Teleplot para VS Code: https://marketplace.visualstudio.com/items?itemName=alexnesnes.teleplot
