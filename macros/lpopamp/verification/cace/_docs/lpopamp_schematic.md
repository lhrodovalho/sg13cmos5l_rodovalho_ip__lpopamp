
# CACE Summary for lpopamp

**netlist source**: schematic

|      Parameter       |         Tool         |     Result      | Min Limit  |  Min Value   | Typ Target |  Typ Value   | Max Limit  |  Max Value   |  Status  |
| :------------------- | :------------------- | :-------------- | ---------: | -----------: | ---------: | -----------: | ---------: | -----------: | :------: |
| vos                  | ngspice              | vos                  |           -5 mV |  -2.082 mV |         0 mV |  -1.202 mV |         5 mV |  -0.775 mV |   Pass ✅    |
| idd                  | ngspice              | idd                  |          150 uA | 166.689 uA |       175 uA | 178.575 uA |       200 uA | 190.032 uA |   Pass ✅    |
| av                   | ngspice              | av0p1hz              |           80 dB |  96.799 dB |        90 dB | 104.541 dB |          any | 113.922 dB |   Pass ✅    |
| cmrr                 | ngspice              | cmrr0p1hz            |           60 dB |  84.015 dB |          any |  88.592 dB |          any |  89.201 dB |   Pass ✅    |
| psrr                 | ngspice              | psrr0p1hz            |           55 dB |  58.525 dB |          any |  63.072 dB |          any |  67.206 dB |   Pass ✅    |
| gbw                  | ngspice              | gbw                  |         1 megHz | 1.751 megHz |          any | 2.448 megHz |          any | 3.214 megHz |   Pass ✅    |
| pm                   | ngspice              | pm                   |       50 degree | 53.526 degree |          any | 56.049 degree |          any | 58.139 degree |   Pass ✅    |


## Plots
