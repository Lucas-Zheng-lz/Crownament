<img width="1600" height="600" alt="Cronio Banner" src="https://github.com/user-attachments/assets/3a106b10-126d-4add-9472-5e9c1d430a75" />

# Crownament

A Christmas Crow Ornament to Hang On Your Christmas Tree!

<img width="40%" alt="PCB Display" src="https://cdn.hackclub.com/01a294a9-7612-746b-989a-b786d5e914b3/image.png" />

A Christmas Tree Ornament in the shape of a crow, which looks awesome. It is also a 555 LED Chaser that flashes 10 lights in sequence using a 4817 IC. This will make your Christmas tree look more festive and cooler than anyone else's.


## The Design Process
<p align="center">
  <img width="48%" alt="Front of PCB" src="https://cdn.hackclub.com/01a294cf-7c53-7728-b209-0a256eb07a26/Screenshot%202026-12-20%20135525.png" />

  <img width="48%" alt="Back of PCB" src="https://cdn.hackclub.com/01a294cf-5562-7812-8a1b-95d875d3f829/image_2026-12-20_135545855.png" />
</p>


I first decided what shape I wanted it to be: a crow. Then I went into Clip Studio Paint to design it in color, then converted the areas I wanted to be black to white. Converted it to an SVG and a DXF and uploaded it to KiCad. I had to make some minor changes in the edge cut layer, as it didn't convert cleanly.

* **Shape:** I chose a crow randomly.
* **Routing:** Wiring up all the components was pretty simple. I added a ground plane afterwards.
* **Custom Art:** I hand-drew the illustrations in Clip Studio Paint on a separate device, transferred them over, and converted them into SVGs and DXFs for KiCad. There were some scaling issues, grouping issues, and Layering issues.

## Schematic
<img width="457" height="316" alt="PCB Schematic" src="https://cdn.hackclub.com/01a294b3-d93a-7436-8c0e-a2a3e936cfc1/image_2026-12-20_132544464.png" />


## Bill of Materials (BOM) & Cost
DigiKey number is in parentheses.

| Item | Cost |
| :--- | :--- |
| **PCB COST (Includes shipping)** | $8.60 |
| **1uF Cap (399-4389-ND) x1** | $0.31 |
| **0.01uF Cap (1255PH-ND) x1** | $0.50 |
| **LED (846-SLR-56VRT32CT-ND) x10** | $5.50 |
| **01x02 Socket (952-2262-ND) x1** | $0.10 |
| **1k Resistor (CF14JT1K00TR-ND) x1** | $0.10 |
| **470 Ohm Reistor (2019-CF1/4CT52R474JTR-ND)** | $0.10 |
| **50k Potentiometer (T93YA-50K-ND)** | $2.19 |
| **NE55P (296-NE555P-ND)** | $0.59 |
| **4817 IC (296-2037-5-ND)** | $1.39 |
| **Total** | **$19.38** |

## Art
<p align="center">
  <img width="1000" height="1000" alt="Cronio" src="https://github.com/user-attachments/assets/59ac006a-50b0-4a5b-a484-6d7ef63ce025" />

  <img width="1000" height="1000" alt="CronioSVG" src="https://github.com/user-attachments/assets/326a005e-3e6b-4049-bd67-a2fc995db9f7" />
</p>

These, along with the banner, were pretty cool to make. I wasn't sure originally how to color, especially since I have to convert to black and white.


## Acknowledgments

* Built using the **Hack Club Advent** Day 6 Guide.
