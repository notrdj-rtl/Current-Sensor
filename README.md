===============================================================================
 CURRENT READER  v1.2
 4-channel transimpedance readout for graphene IR sensors
 S. Khan - MNDL - 10/16/2026 - KiCad 10
===============================================================================

TABLE OF CONTENTS
  1. Introduction
     1.1 Quick use guide
     1.2 How it works
  2. Specifications
     2.1 Components
     2.2 Channel map
     2.3 Resistor requirement
     2.4 Known limitations
  3. Methods
     3.1 Ways to use the board
     3.2 Equations
     3.3 Changing gain (parts marked "s")
     3.4 Assembly
  4. Firmware
  5. Revision history
  6. Footnotes


-------------------------------------------------------------------------------
1. INTRODUCTION
-------------------------------------------------------------------------------

1.1 Quick use guide

  1. Power the board with a 5 V, center-positive adapter in the barrel jack,
     or with USB-C on the XIAO. Using both at once is safe.
  2. Plug sensors into CH1-CH4. Pin 1 (square pad, "+") is the sensor
     input; pin 2 ("-") is GND.
  3. Firmware sets a bias voltage for each channel and reads the output of
     each channel.
  4. To change a channel's gain, swap the parts marked "s" (Section 3.3).

  WARNING: 5 V ONLY. A 9 V or 12 V adapter will damage the board.

1.2 How it works

  Each channel is a transimpedance amplifier (TIA). It turns a small sensor
  current into a voltage.

  - The DAC sets a bias voltage (Vbias) on IN+. The 1k/1uF filter removes
    DAC noise.
  - The op-amp holds IN- at Vbias, so the sensor sees exactly Vbias.
  - The sensor current flows through Rf, which raises Vout above Vbias.
  - The ADC reads Vout. The XIAO ESP32-C6 controls the DAC and the ADC over
    I2C.


-------------------------------------------------------------------------------
2. SPECIFICATIONS
-------------------------------------------------------------------------------

2.1 Components

  Ref        Part                          Notes
  ---------  ----------------------------  ------------------------------------
  U4         Seeed XIAO ESP32-C6           Controller; I2C on D4/SDA, D5/SCL
  J2         Adafruit ADS1115 breakout     16-bit ADC, I2C address 0x48
  J7         MCP4728 breakout              4-ch 12-bit DAC, I2C address 0x60,
                                           LDAC tied to GND
  U1, U3     OPA2381AIDGKR (VSSOP-8)       Dual op-amps, 2 channels each
  J1         DC-005 barrel jack            5.5 x 2.1 mm, center-positive
  D1         1N5819 Schottky               Reverse-polarity and USB back-feed
                                           protection
  J3-J6      1x2 pin headers, 2.54 mm      Sensor inputs CH1-CH4
  R1,R4,
  R5,R8      20 kOhm (default)             Rf, feedback/gain  ("s")
  C2,C7,
  C8,C11     15 nF (default)               Cf, feedback filter ("s")
  R2,R3,
  R6,R7      1 kOhm                        Bias filter
  C4,C6,
  C9,C10     1 uF                          Bias filter
  C3, C5     1 uF                          Op-amp supply decoupling
  R29, R30   4.7 kOhm                      I2C pull-ups, SDA/SCL (optional)

  Board:      90 x 47 mm, 2 layers, 1.6 mm, all through-hole except U1/U3
  Supply:     5 V in; 3.3 V rail from the XIAO; total draw is a few mA
  Output:     ~0.05 to 3.2 V per channel
  Bandwidth:  ~530 Hz with the default Rf/Cf
  Bias:       0 to 2.047 V in 0.5 mV steps (DAC internal reference)
  Sampling:   ADS1115 up to 860 SPS shared, ~150-200 SPS per channel

2.2 Channel map

  Silk   Connector   Rf / Cf     Op-amp   ADC input    DAC output
  -----  ----------  ----------  -------  -----------  ----------
  CH1    J3          R1 / C2     U1-B     Vo1 -> A0    VA -> VB1
  CH2    J4          R4 / C7     U1-A     Vo2 -> A1    VB -> VB2
  CH3    J6          R8 / C11    U3-B     Vo3 -> A2    VC -> VB3
  CH4    J5          R5 / C8     U3-A     Vo4 -> A3    VD -> VB4

2.3 Resistor requirement

  - Use 1/4 W or 1/8 W, 1% metal-film resistors with leads of 0.55 mm or
    less. The footprint pitch is 10.16 mm.
  - Capacitors: C0G/NP0 ceramic or film, 5 mm lead pitch.
  - Do NOT use the lab's BOJACK 2 W kit. The bodies (~15 mm) are too long
    for the footprints, and the leads (~0.8 mm) are too thick. Rf only
    dissipates microwatts, so higher wattage gains nothing.

2.4 Known limitations

  - No overvoltage protection. The barrel jack must get 5 V only.
  - All four channels are read one after another, not simultaneously
    (the ADS1115 multiplexes its inputs).
  - All copper tracks are 0.127 mm, including power. This is OK for these
    short runs.
  - The 3.3 V rail is shared with the ESP32's Wi-Fi, so expect some noise
    during transmission.
  - Wi-Fi range may be reduced by the parts near the XIAO. An external
    U.FL antenna fixes this.
  - The MCP4728 breakout has two VCC pins, tied together on this board.
    Check with a multimeter that they are the same net on your breakout.
  - Expected harmless KiCad warnings: footprint-filter mismatches on the
    breakouts and the XIAO, and "library not included" for the XIAO and
    OPA2381 symbols. In panel files only, you will also see "shorting"
    errors on the XIAO's unused pins.


-------------------------------------------------------------------------------
3. METHODS
-------------------------------------------------------------------------------

3.1 Ways to use the board

  a) Biased sensor (photoconductor). Set Vbias (e.g. 50-200 mV) and read
     the current. IR light changes the conductance, and Vout follows.
  b) Bias sweep (I-V curve). Step Vbias, wait ~5 ms for the filter, read
     Vout, and repeat. Gives the sensor resistance and its response
     across bias.
  c) Self-powered sensor (photovoltaic/thermoelectric). Set Vbias to a
     mid-level (~1.0-1.5 V) as a reference. Current in either direction
     then moves Vout above or below that level.
  d) Chopped IR source. Pulse the IR source and compare on/off readings.
     This removes the DC baseline and drift. Keep the chop rate to about
     20-40 Hz.
  e) Different sensors per channel. Each channel has its own bias (DAC)
     and its own gain ("s" parts), so four different devices can run
     at once.

3.2 Equations

  Output voltage        Vout = Vbias + Is * Rf
                             = Vbias * (1 + Rf/Rs)   (resistive sensor)
  Sensor current        Is   = (Vout - Vbias) / Rf
  Sensor resistance     Rs   = Vbias / Is
  Photocurrent          dI   = dVout / Rf
  Bandwidth             f    = 1 / (2 * pi * Rf * Cf)
  Headroom rule         Vbias * (1 + Rf/Rs) + Iphoto_max * Rf  <=  ~3.0 V

3.3 Changing gain (parts marked "s")

  The resistors and capacitors marked "s" on the silkscreen are Rf and Cf
  for each channel. They are interchangeable, so you can change the gain
  per channel.

  - Larger Rf: more volts per amp. Use it for weak signals or
    high-resistance sensors.
  - Smaller Rf: less gain. Use it for low-resistance sensors, so the
    output does not hit the 3.3 V rail.
  - Changing Rf also changes the bandwidth. Scale Cf the other way to keep
    the bandwidth the same.
  - Record the installed Rf for each channel. Firmware needs it to convert
    Vout to current.
  - For tool-free swapping, see Footnote [1].

3.4 Assembly

  1. Boards arrive as a 2 x 1 panel. Snap them apart BEFORE soldering, then
     file the mousebite nubs smooth.
  2. Solder U1 and U3 (SMD) first, using flux. Check the pin-1 marks.
  3. Solder the low parts: resistors, capacitors, and D1 (stripe toward
     the XIAO).
  4. Solder the connectors: the barrel jack, CH1-CH4, and the headers for
     the XIAO, ADS1115, and MCP4728.
  5. Clean the flux off with isopropyl alcohol, especially around the
     op-amp inputs. Flux residue causes leakage at IN-.
  6. First power-up, with no breakouts or sensors installed: check for
     5 V at VBUS and 3.3 V at the 3V3 pin.
  7. Install the breakouts and run an I2C scan. You should see 0x48 and
     0x60.


-------------------------------------------------------------------------------
4. FIRMWARE
-------------------------------------------------------------------------------

  TBA. Firmware will be written after the hardware has been tested.


-------------------------------------------------------------------------------
5. REVISION HISTORY
-------------------------------------------------------------------------------

  v1.0  Initial design. Bare ADS1115/MCP4728 ICs, pin-header power input.
  v1.1  Initial design, revised. Layout cleanup, XIAO antenna keepout,
        power polarity markings.
  v1.2  Final printed board (10/16/2026). Barrel-jack power, ADS1115 and
        MCP4728 breakout boards, CH1-CH4 labels, interchangeable "s"
        gain parts, 2 x 1 mousebite panel.


-------------------------------------------------------------------------------
6. FOOTNOTES
-------------------------------------------------------------------------------

  [1] Optional quick-change sockets (proposal)
      For tool-free gain changes, solder single machined round-pin
      (turned-pin) socket pins, 2.54 mm strip, into the "s" footprints.
      Then push the Rf and Cf leads into the sockets.
      - The leads must be 0.55 mm or less (see 2.3).
      - Seat the parts low or add a dab of glue, so they stay put during
        transport.
      - The sockets add only ~1 pF and negligible leakage if the board is
        cleaned.

  [2] Possible configurations and future designs
      - Overvoltage protection: add a 5.6 V / 5 W zener (1N5339) plus a
        ~500 mA PTC fuse at the jack input.
      - Widen the power tracks (+5 V, +3.3 V) to 0.5 mm.
      - Add an external U.FL antenna for better Wi-Fi range.
      - Use a simultaneous-sampling ADC if all four channels must be read
        at the same instant.
      - Use guard rings around the IN- nodes for very low (pA-level)
        currents.
      - Add a gate-voltage output if GFET-type sensors are used.

===============================================================================
