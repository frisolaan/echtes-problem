# Kiri:Moto für den Prusa MK4 einrichten (für die Lehrperson)

Kiri:Moto (https://grid.space/kiri/) bringt kein Profil für den Prusa MK4 mit. Vorhanden sind nur Prusa i3 MK2S, i3 MK3S+ und MINI. Darum wird einmal pro Browser ein eigenes Gerät «Prusa MK4 (Schule)» angelegt. Kiri:Moto speichert es im Browser. Auf jedem Schulgerät beziehungsweise in jedem Browser ist die Einrichtung also einmal nötig.

## 1 Gerät anlegen

1. grid.space/kiri öffnen. Falls nötig, unter «Sprache» auf Deutsch umstellen.
2. «Setup» → «Geräte» → bei den vordefinierten Geräten «Prusa i3 MK3S+» wählen.
3. «Kopieren» und die Kopie in «Prusa MK4 (Schule)» umbenennen.
4. Druckbett: Breite 250, Tiefe 210, Höhe 220. Düse 0.4, Filament 1.75.
5. Unter «GCode Makros» den Inhalt von **Header** und **Footer** vollständig durch die Skripte unten ersetzen.
6. Prozess bzw. Profil für PLA: Schichthöhe 0.2 mm, Düse 215 °C, Bett 60 °C. Als «PLA Schule» speichern.

## 2 Header (Start-G-Code)

Übernommen aus dem offiziellen PrusaSlicer-Profil «Original Prusa MK4 Input Shaper 0.4 nozzle» (PrusaSlicer-settings-prusa-fff, PrusaResearch 2.5.16). Platzhalter auf Kiri:Moto umgestellt (`{temp}`, `{bed_temp}`), Bedingungen für PLA aufgelöst, `M555` (Druckbereich) weggelassen. Dadurch wird beim Mesh-Bed-Leveling das ganze Bett abgetastet, was etwas länger dauert.

```
M17 ; enable steppers
M862.1 P0.4 ; nozzle check
M862.3 P "MK4" ; printer model check
M862.5 P2 ; g-code level check
M862.6 P"Input shaper" ; FW feature check
M115 U8.0.0+17068
G90 ; use absolute coordinates
M83 ; extruder relative mode
M140 S{bed_temp} ; set bed temp
M104 T0 S170 ; set extruder temp for bed leveling
M109 T0 R170 ; wait for temp
M84 E ; turn off E motor
G28 ; home all without mesh bed level
G1 X42 Y-4 Z5 F4800
M302 S155 ; lower cold extrusion limit to 155C
G1 E-2 F2400 ; retraction
M84 E ; turn off E motor
G29 P9 X10 Y-4 W32 H4
M106 S100
G0 Z40 F10000
M190 S{bed_temp} ; wait for bed temp
M107
M84 E ; turn off E motor
G29 P1 ; invalidate mbl & probe print area
G29 P1 X0 Y0 W50 H20 C ; probe near purge place
G29 P3.2 ; interpolate mbl probes
G29 P3.13 ; extrapolate mbl outside probe area
G29 A ; activate mbl
M104 S{temp}
G0 X0 Y-4 Z15 F4800 ; move away and ready for the purge
M109 S{temp}
G92 E0
M569 S0 E ; set spreadcycle mode for extruder
G92 E0 ; reset extruder position
G1 E2 F2400 ; deretraction
G0 E7 X15 Z0.2 F500 ; purge
G0 X25 E4 F500 ; purge
G0 X35 E4 F650 ; purge
G0 X45 E4 F800 ; purge
G0 X48 Z0.05 F8000 ; wipe, move close to the bed
G0 X51 Z0.2 F8000 ; wipe, move quickly away from the bed
G92 E0
M221 S100 ; set flow to 100%
```

## 3 Footer (End-G-Code)

Im Prusa-Original hängt der Z-Hub von der Objekthöhe ab. Hier fährt der Kopf stattdessen relativ hoch. Die Firmware begrenzt die Bewegung an der maximalen Höhe.

```
G91
G1 Z1 F720 ; move print head up
G90
M104 S0 ; turn off temperature
M140 S0 ; turn off heatbed
M107 ; turn off fan
G1 X241 Y170 F3600 ; park
G91
G1 Z20 F300 ; move print head up
G90
G4 ; wait
M572 S0 ; reset PA
M593 X T2 F0 ; disable IS
M593 Y T2 F0 ; disable IS
M84 X Y E ; disable motors
```

## 4 Vor dem ersten Einsatz

- **Erster Testdruck beaufsichtigt**, zum Beispiel ein kleiner Würfel. Beobachten: Homing, Mesh-Bed-Leveling, Reinigungslinie, erste Schicht. Das Profil ist von den offiziellen Prusa-Skripten abgeleitet, aber noch nicht an deinem Gerät getestet.
- Steht ein **MK4S** statt eines MK4 da, in der Header-Zeile `M862.3 P "MK4"` durch `P "MK4S"` ersetzen. Sonst meldet der Drucker ein falsches Modell.
- Ist die Firmware älter als in `M115 U8.0.0+17068` erwartet, zeigt der Drucker nur einen Hinweis. Firmware aktualisieren oder die Zeile entfernen.
- Kiri:Moto exportiert `.gcode` (kein `.bgcode`). Der MK4 druckt beides.
- Für ein anderes Material Düse/Bett im Profil anpassen. Die Temperatur fürs Leveling (170 °C) gilt für PLA.
