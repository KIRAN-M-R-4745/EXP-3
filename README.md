## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** |KIRAN | **Reg. No.:** |260168835 |
|---|---|---|---|
| **Date:** | 5/12/2026| **Batch / Section:** |260ODJ102 |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram

*[ Insert the direct connection circuit diagram here ]*

**Figure 1:** Staircase wiring – direct connection
<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/c1812b02-c8d0-49e7-8d0a-881fb65809e9" />

### Tabulation 1: Truth table – direct connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*
<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/715e79e5-507f-47a6-b665-40b351eb3e6d" />

| S. No. | Switch S1 position | Switch S2 position | Lamp status (ON / OFF) |
|:---:|:---:|:---:|:---:|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |

## B. CROSS CONNECTION

### Circuit diagram

*[ Insert the cross connection circuit diagram here ]*

**Figure 2:** Staircase wiring – cross connection
<img width="1280" height="740" alt="image" src="https://github.com/user-attachments/assets/6970f641-5f5a-4a43-95dc-a9129ab75612" />

### Tabulation 2: Truth table – cross connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*
<img width="1280" height="904" alt="image" src="https://github.com/user-attachments/assets/6ea37c6f-648b-4247-bcb4-e23d218e3cc7" />

| S. No. | Switch S1 position | Switch S2 position | Lamp status (ON / OFF) |
|:---:|:---:|:---:|:---:|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |

## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation
*[ Paste the Proteus direct connection simulation screenshot here ]*


**Figure 3:** Proteus simulation – direct connection
<img width="1315" height="824" alt="Screenshot 2026-11-14 102010" src="https://github.com/user-attachments/assets/c1853d49-dc81-43c8-a722-5f9e91aa3cb4" />

### B. Cross connection – simulation

*[ Paste the Proteus cross connection simulation screenshot here ]*
**Figure 4:** Proteus simulation – cross connection
<img width="1179" height="744" alt="Screenshot 2026-11-14 102315" src="https://github.com/user-attachments/assets/90d11eeb-99bf-4ed7-8f2c-817d7b7558af" />

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
