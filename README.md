# AC Automation System – Siemens LOGO! PLC

A **Siemens LOGO!** program that automatically controls a group of up to **7 air-conditioning units (Q1–Q7)**.
It shares the running time between the units, checks that each running unit really works,
reacts to room temperature, and shows the system status on the LOGO! display.

> Industrial training project · INSEE Cement (Sri Lanka) · 2025
> Programmed in **LOGO!Soft Comfort V8.4** (function block diagram).

---

## What the program does

| Section in the program | What it does |
|---|---|
| **Running feedback and failure check** | Each AC has a running-feedback input. If a unit is switched on but its feedback does not come, the program marks it as failed and turns on a **warning indicator**. |
| **Power In** | The system works only while the power-healthy signal is present. |
| **Temperature Input** (AI1) | An analog threshold switch on the room temperature decides when extra units are needed (on / off with hysteresis). |
| **Unit rotation** | Up / down counters and timers select which units run and which are in **standby ("sleeping")**, so the running hours are shared between the ACs. |
| **Sleeping Devices Amount Change** | A button sets how many units are kept in standby. |
| **Device Status Selection Button** | Steps through **message texts** on the LOGO! display that show the status of each unit. |
| **Setting Select Button** | Selects the setting page on the display. |
| **Warning Indicators** | Outputs for unit failure / alarms. |

![LOGO! program overview](images/logo_program_overview.png)

<details>
<summary>Closer view (feedback check, power, temperature input, status display)</summary>

![LOGO! program detail](images/logo_program_detail.png)

</details>

## Files

| File | What it is |
|---|---|
| `logo-program/AC_Automation_LOGO.lsc` | Main LOGO! program |
| `logo-program/archive/AC_Automation_LOGO_edit_2025-12.lsc` | Later edited copy (Dec 2025) |
| `logo-program/archive/AC_Automation_LOGO_v1.lsc` | First version |
| `images/` | Pictures of the program |

## How to open

1. Install **LOGO!Soft Comfort** (V8.x).
2. **File → Open** → `logo-program/AC_Automation_LOGO.lsc`.
3. Use **Tools → Simulation** to try it without hardware: switch the inputs and watch Q1–Q7 and the display texts.

## Skills

Siemens LOGO! · LOGO!Soft Comfort · Function block diagram (FBD) · Industrial automation · HVAC control · Duty / standby rotation

## Author

**Nawod Yohan** · Electronics & Automation
[LinkedIn](https://www.linkedin.com/in/nawod-yohan-mihiranga) · [Instagram](https://www.instagram.com/nawod.yohan/)
