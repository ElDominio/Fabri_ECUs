
# Fabri Open Source ECU Project

**Fabri** is a collection of open-source Engine Control Unit (ECU) running rusEFI hardware designs. These boards are designed for **Through-Hole Technology (THT)**, making them ideal for DIY enthusiasts who prefer to hand-solder their own units.

<img src="./assets/images/brainboardf407.jpeg" width="400" alt="AlphaECU Brainboard">

### ⚠️ NO WARRANTY & NO SUPPORT

* **As-Is:** These files are provided without any warranty. You are responsible for your own engine.
* **No Support:** This is a hardware repository. No technical support, troubleshooting, or installation help is provided.
* **Off-Road Use Only:** These units are not intended for use on public roads.

---

## 🛠 Design Specifications

* **Routing:** All boards were routed using the **Electra AI Autorouter** for professional-grade trace optimization.
* **Format:** Designed in **EasyEDA Standard**.
* **Assembly:** These are **THT boards**. You order the bare PCBs and the components separately, then solder them yourself.

---
<p align="center">
  <img src="./assets/images/3000gt2d.png" width="400" />
  <img src="./assets/images/3000gt3d.png" width="400" />
</p>

## 📦 How to Produce Your ECU

### 1. Order the PCBs (JLCPCB)

1. Download this repository as a ZIP and extract it.
2. Navigate to the `/Production` folder of your chosen ECU.
3. Go to [JLCPCB.com](https://jlcpcb.com) and upload the `[Model]_Gerber.zip` file.
4. Standard settings (Green, 1.6mm thickness) are usually sufficient.
5. Complete your order to receive the bare green boards.

### 2. Order the Components (LCSC)

The Bill of Materials (BOM) is formatted for easy searching on LCSC, which shares a supply chain with JLCPCB.

1. Open the `[Model]_BOM.csv` file in the `/Production` folder using Excel or Google Sheets.
2. Go to [LCSC.com](https://lcsc.com).
3. Copy the **LCSC Part Number** (e.g., `C12345`) from your BOM.
4. Paste it into the LCSC search bar to find the exact component.
5. Add the required quantity to your cart.

> **Note:** Always double-check the "Package/Case" column in the BOM to ensure the part matches the THT footprint on the board (e.g., TO-220, Radial, etc.).

---

## 🧠 Required Modules (The "Brain" & "Senses")

The **Fabri** PCBs act as a motherboard (carrier). They handle the high-power traces and connectivity, but they **require** external modules to function. You must install the following components into the designated headers:

### 1. The Brainboard

This is the logic center that runs the engine management firmware (e.g., rusEFI).

* **Required:** [AlphaECU Brainboard (STM32F407)](https://alphaxpr.com/collections/accesories/products/alphaecu-brainboard-stm32f407-rusefi-daughterboard)

### 2. Signal Conditioning

To read engine RPM and position (Crank/Cam), you must install conditioning modules based on your sensor type:

* **For VR (Variable Reluctance) Sensors:** [MAX9924 Single Channel Conditioner](https://alphaxpr.com/collections/accesories/products/vr-sensor-signal-conditioner-max9924-single-channel)
* **For Hall Effect / Optical Sensors:** [Universal Dual Channel Hall Conditioner](https://alphaxpr.com/collections/accesories/products/universal-ecu-hall-sensor-signal-conditioner-dual-channel)

> **Note:** Most Fabri designs feature dual footprints to allow you to mix and match these modules depending on your specific engine's sensor configuration.

<p align="left">
  <img src="./assets/images/9924converter.jpeg" width="200" title="VR Conditioner" />
  <img src="./assets/images/hallfixexternal.jpeg" width="200" title="Hall Conditioner" />
</p>

---

## 📂 Repository Structure

| Folder | Purpose |
| --- | --- |
| `/Design` | Contains the `.json` source for **EasyEDA Standard**. |
| `/Production` | Contains the **Gerber** (for the board) and **BOM** (for the parts). |

---

## 🏎 Supported Units

* **3000GT:** Mitsubishi 3000GT / GTO VR4.
* **DSM:** 1G/2G Eclipse, Talon, Laser.
* **Corolla XRS:** 2ZZ-GE platform.
* **Miata NA:** First-generation Mazda Miata.
* **Honda P28:** OBD1 Honda Civic/Integra footprint.
* **Nissan 64-Pin:** SR20DET, KA24DE, and similar layouts.
* **Ford Windsor:** 5.0L / 5.8L V8 (TFI/EEC-IV).
* **Fabri Uni-66:** Universal unit (6 Ignition / 6 Injection).

---

## 📜 License

This hardware is licensed under the **TAPR Open Hardware License**.

* You may manufacture these boards for personal or commercial use.
* If you modify the design and distribute it, you must make the new design files available under the same license.
* Refer to the `LICENSE` file in this repository for the full legal text.


---

# Proyecto de ECU de Código Abierto "Fabri"

**Fabri** es una colección de diseños de hardware para Unidades de Control de Motor (ECU) de código abierto corriendo rusEFI. Estas placas están diseñadas con **Tecnología de Agujero Pasante (THT)**, lo que las hace ideales para entusiastas del DIY que prefieren soldar sus propias unidades a mano.
<img src="./assets/images/brainboardf407.jpeg" width="400" alt="AlphaECU Brainboard">


### ⚠️ SIN GARANTÍA Y SIN SOPORTE TÉCNICO

* **Tal cual (As-Is):** Estos archivos se proporcionan sin ninguna garantía de funcionamiento. Tú eres el único responsable de lo que suceda con tu motor.
* **Sin Soporte:** Este es un repositorio de hardware, no un servicio de asistencia. No se ofrece soporte técnico, resolución de problemas ni ayuda con la instalación.
* **Uso exclusivo fuera de la vía pública:** Estas unidades no están destinadas para su uso en vehículos que circulen por calles o carreteras públicas.

---

## 🛠 Especificaciones de Diseño

* **Ruteado:** Todas las placas han sido ruteadas utilizando el **Autorouter AI Electra**, un motor de ruteado industrial que optimiza las pistas de manera profesional.
* **Formato:** Diseñadas en **EasyEDA Standard**.
* **Ensamblaje:** Son **placas THT**. Tú mismo pides las placas vírgenes y los componentes por separado para luego soldarlos.

---
<p align="center">
  <img src="./assets/images/3000gt2d.png" width="400" />
  <img src="./assets/images/3000gt3d.png" width="400" />
</p>

## 📦 Cómo fabricar tu ECU

### 1. Pedir las placas (JLCPCB)

1. Descarga este repositorio como un archivo ZIP y extráelo.
2. Ve a la carpeta `/Production` de la ECU que hayas elegido.
3. Entra en [JLCPCB.com](https://jlcpcb.com) y sube el archivo `[Modelo]_Gerber.zip`.
4. Los ajustes estándar (Color verde, 1.6mm de grosor) suelen ser suficientes.
5. Finaliza el pedido para recibir las placas de circuito impreso (PCB) vírgenes.

### 2. Pedir los componentes (LCSC)

La Lista de Materiales (BOM) está configurada para facilitar la búsqueda en LCSC, que comparte cadena de suministro con JLCPCB.

1. Abre el archivo `[Modelo]_BOM.csv` que está en la carpeta `/Production` usando Excel o Google Sheets.
2. Entra en [LCSC.com](https://lcsc.com).
3. Copia el **LCSC Part Number** (ejemplo: `C12345`) de tu lista BOM.
4. Pégalo en la barra de búsqueda de LCSC para encontrar el componente exacto.
5. Añade la cantidad necesaria a tu carrito.

> **Nota:** Verifica siempre la columna "Package/Case" en el BOM para asegurar que la pieza coincida con el espacio físico en la placa (ej. TO-220, Radial, etc.).

---

## 🧠 Módulos Necesarios (El "Cerebro" y los "Sentidos")

Las placas **Fabri** actúan como una placa base (carrier). Gestionan las pistas de potencia y conectividad, pero **requieren** módulos externos para funcionar. Debes instalar los siguientes componentes en los cabezales (headers) designados:

### 1. El Brainboard

Es el centro lógico que ejecuta el firmware de gestión de motor (ej. rusEFI).

* **Requerido:** [AlphaECU Brainboard (STM32F407)](https://alphaxpr.com/collections/accesories/products/alphaecu-brainboard-stm32f407-rusefi-daughterboard)

### 2. Acondicionamiento de Señal

Para leer las RPM y la posición del motor (Crank/Cam), debes instalar módulos de acondicionamiento según tu tipo de sensor:

* **Para Sensores VR (Reluctancia Variable):** [Acondicionador MAX9924 Single Channel](https://alphaxpr.com/collections/accesories/products/vr-sensor-signal-conditioner-max9924-single-channel)
* **Para Sensores Hall / Ópticos:** [Acondicionador Universal Dual Channel Hall](https://alphaxpr.com/collections/accesories/products/universal-ecu-hall-sensor-signal-conditioner-dual-channel)

<p align="left">
  <img src="./assets/images/9924converter.jpeg" width="200" title="VR Conditioner" />
  <img src="./assets/images/hallfixexternal.jpeg" width="200" title="Hall Conditioner" />
</p>
---

## 📂 Estructura del Repositorio

| Carpeta | Propósito |
| --- | --- |
| `/Design` | Contiene el archivo fuente `.json` para **EasyEDA Standard**. |
| `/Production` | Contiene los **Gerbers** (para la placa) y el **BOM** (para las piezas). |

---

## 🏎 Unidades Compatibles

* **3000GT:** Mitsubishi 3000GT / GTO VR4.
* **DSM:** 1G/2G Eclipse, Talon, Laser.
* **Corolla XRS:** Plataforma 2ZZ-GE.
* **Miata NA:** Mazda Miata de primera generación.
* **Honda P28:** Formato OBD1 para Honda Civic/Integra.
* **Nissan 64-Pin:** Layout para SR20DET, KA24DE y similares.
* **Ford Windsor:** Motores V8 5.0L / 5.8L (TFI/EEC-IV).
* **Fabri Uni-66:** Unidad universal (6 encendidos / 6 inyecciones).

---

## 📜 Licencia

Este hardware está bajo la licencia **TAPR Open Hardware License**.

* Puedes fabricar estas placas para uso personal o comercial.
* Si modificas el diseño y lo distribuyes, debes publicar los nuevos archivos de diseño bajo la misma licencia.
* Consulta el archivo `LICENSE` en este repositorio para leer el texto legal completo.
