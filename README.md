# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:** |jeyasuriya v | **Reg. No.:** |26009995 |
|---|---|---|---|
| **Date:** | | **Batch / Section:** | |

---

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter

<img width="930" height="347" alt="726835683-ed089715-bc9a-47e6-babf-e3f4990c06cb" src="https://github.com/user-attachments/assets/a43016c3-c46b-4b31-b13c-b2e36ba39d2d" />


**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter

<img width="921" height="282" alt="726836057-f6292ffb-6882-4cb5-b1c1-0093e057aec7" src="https://github.com/user-attachments/assets/371e5ba8-d500-4aba-8070-819adde56e50" />


**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter

<img width="765" height="312" alt="726836284-1339ca84-896e-4948-96c1-e01677f654b5" src="https://github.com/user-attachments/assets/da6cf5ed-b136-43dd-b4b6-90b1e8a18e42" />


**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter

<img width="736" height="247" alt="726836505-74ebc804-8ced-4caa-8dcd-b309ef4ecf3f" src="https://github.com/user-attachments/assets/12652bf7-fd18-4405-9299-c1530e077994" />


**Figure 4:** Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform


<img width="728" height="542" alt="726836998-30eb2ea2-9b4a-4bb8-9430-e9ed1d3d03a3" src="https://github.com/user-attachments/assets/e4da7738-8d13-4e03-8008-a428aae4da9c" />
<img width="928" height="581" alt="726837397-3a4ffd87-9987-4f13-a914-e70b52e215e6" src="https://github.com/user-attachments/assets/a2c1a024-70bc-4d3b-b9d2-a556ac7e938e" />


**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform

<img width="717" height="560" alt="726838052-cabdcbcb-1b44-427a-9101-66bc253f5f63" src="https://github.com/user-attachments/assets/e621baa4-5c22-4bab-9e66-55190c604767" />
<img width="933" height="578" alt="726838454-a8a756a1-9b46-4123-9de7-889b12183376" src="https://github.com/user-attachments/assets/d4b04d0f-a688-4407-a81e-1d49be03248a" />


**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform

<img width="692" height="542" alt="726838684-4271aeb2-6330-4668-be14-b85b082b5643" src="https://github.com/user-attachments/assets/eede334e-7fa7-4e72-a534-c9e847ecfa65" />
<img width="933" height="567" alt="726838942-ee1818db-59d4-4e95-bf43-b3fe6d9183dd" src="https://github.com/user-attachments/assets/5442e96d-5a45-4022-931d-72cd82b14d0f" />


**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform

<img width="743" height="557" alt="726839239-df909b03-a50e-43f7-b7ff-13ddde26c628" src="https://github.com/user-attachments/assets/67e8bc89-6775-4337-a9e3-b09d626d07ee" />
<img width="932" height="577" alt="726839554-078963ad-fc76-4bb1-bf5a-a7ff33b932d2" src="https://github.com/user-attachments/assets/4098140d-d826-4f63-b211-9a27a086c23d" />


**Figure 8:** Proteus waveform – full wave bridge rectifier with filter

## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
