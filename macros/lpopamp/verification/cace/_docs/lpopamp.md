# lpopamp

- Description: Low power operational amplifier macro for IHP 130nm
- PDK: ihp-sg13cmos5l

## Authorship

- Designer: Luis Henrique Rodovalho
- Company: NaN
- Created: December 1, 2026
- License: Apache-2.0 WITH SHL-2.1
- Last modified: None

## Pins

- inm
  + Description: Inverting input
  + Type: signal
  + Direction: input
- inp
  + Description: Non-inverting input
  + Type: signal
  + Direction: input
- out
  + Description: Output
  + Type: signal
  + Direction: inout
- avdd
  + Description: Analog voltage supply
  + Type: power
  + Direction: inout
  + Vmin: 3.0
  + Vmax: 5.5
- avss
  + Description: Analog ground
  + Type: ground
  + Direction: inout
- vsub
  + Description: Substrate input
  + Type: ground
  + Direction: inout
- en
  + Description: Enable
  + Type: signal
  + Direction: input
- ib
  + Description: Bising current
  + Type: signal
  + Direction: inout

## Default Conditions

- vdd
  + Description: Analog power supply voltage
  + Display: VDD
  + Unit: V
  + Typical: 3.3
- ib
  + Description: Biasing current
  + Display: IB
  + Unit: A
  + Typical: 7.75u
- cl
  + Description: Capacitive load
  + Display: CL
  + Unit: F
  + Typical: 30p
- rl
  + Description: Resistive load
  + Display: RL
  + Unit: Ohm
  + Typical: 5k
- corner_mos
  + Description: Process corner MOSFET
  + Display: Corner MOSFET
  + Typical: tt
- temp
  + Description: Ambient temperature
  + Display: Temperature
  + Unit: °C
  + Typical: 27

## Symbol

![Symbol of lpopamp](lpopamp_symbol.svg)

## Schematic

![Schematic of lpopamp](lpopamp_schematic.svg)
