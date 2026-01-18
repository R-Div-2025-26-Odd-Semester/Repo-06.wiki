MOTOR SELECTION FOR CONVEYOR BELT

Type of mechanism = Belt driven conveyor

Drive type = DC geared motor

Length of conveyor belt = 35 cm

Mass of conveyor belt = 180 g

Mass of rollers and shafts = 120 g

Mass of supporting acrylic structure = 250 g

Total moving mass
= 180 + 120 + 250
= 550 g

Coefficient of friction (belt–roller) = 0.3 (assumed)

Force required to move belt
= μ × m × g
= 0.3 × 0.55 × 9.81
= 1.62 N

Radius of drive roller = 2.5 cm

Required torque
= 1.62 × 2.5 × 10⁻²
= 0.0405 Nm

Torque in kg-cm
= 0.41 kg-cm

Factor of Safety (FOS) = 2

Torque after applying FOS
= 0.41 × 2
= 0.82 kg-cm

Motor Selected

30 RPM DC Geared Motor

Rated torque ≈ 3–5 kg-cm

* The selected 30 RPM DC geared motor provides torque well above the required value, ensuring smooth and reliable conveyor operation.

MOTOR SELECTION FOR SHOULDER PART

Volume of acrylic link = 85 cm³

Density of acrylic sheet = 1.18 g/cm³

Mass of acrylic link
= 85 × 1.18
= 100.3 g

Volume of gripper + clamp = 25 cm³

Density of aluminium = 2.7 g/cm³

Mass of clamp
= 25 × 2.7
= 67.5 g

Mass of object to be lifted = 120 g

Mass of motor mounted on link = 55 g

Total mass
= 100.3 + 67.5 + 120 + 55
= 342.8 g

Effective arm length from shoulder shaft = 14 cm

Force acting due to gravity
= 342.8 × 10⁻³ × 9.81
= 3.36 N

Required torque
= 3.36 × 14 × 10⁻²
= 0.470 Nm

Torque in kg-cm
= 4.79 kg-cm

Factor of Safety (FOS) = 1.5

Torque after applying FOS
= 4.79 × 1.5
= 7.18 kg-cm

Motor Selected

MG995 Servo Motor

Rated torque ≈ 10 kg-cm at 4.8 V

* Hence, MG995 servo motor is suitable for shoulder rotation.

MOTOR SELECTION FOR BASE PART

Mass of complete upper arm assembly = 520 g

Radius of rotation from base shaft = 16 cm

Force due to gravity
= 520 × 10⁻³ × 9.81
= 5.10 N

Required torque
= 5.10 × 16 × 10⁻²
= 0.816 Nm

Torque in kg-cm
= 8.32 kg-cm

Factor of Safety (FOS) = 1.5

Torque after applying FOS
= 8.32 × 1.5
= 12.48 kg-cm

Motor Selected

MG995 Servo Motor

Rated torque ≈ 10–12 kg-cm (practically acceptable due to intermittent load)

* MG995 servo motor is selected for base rotation.

MOTOR SELECTION FOR GRIPPER PART

Type of gripper = Ready-made mechanical gripper

Actuation = Single micro servo motor

Mass of gripper jaws and linkages = 45 g

Mass of object to be gripped = 80 g

Mass of connecting screws and brackets = 15 g

Total mass acting on gripper
= 45 + 80 + 15
= 140 g

Effective gripping arm length = 3 cm

Force due to gravity
= 140 × 10⁻³ × 9.81
= 1.37 N

Required torque
= 1.37 × 3 × 10⁻²
= 0.041 Nm

Torque in kg-cm
= 0.42 kg-cm

Factor of Safety (FOS) = 1.5

Torque after applying FOS
= 0.42 × 1.5
= 0.63 kg-cm

Motor Selected

SG90 Micro Servo Motor

Rated torque ≈ 1.8 kg-cm at 4.8 V

*The available torque of the SG90 servo motor is significantly higher than the required torque, hence it is suitable for gripper operation.

ADAPTOR SELECTION 
<html>
<body>
<!--StartFragment--><h2 data-start="260" data-end="280">Adapter Selection</h2>
<p data-start="282" data-end="473">The system consists of servo motors for actuation, a DC geared motor for linear motion, and an ESP32 microcontroller for control. Two separate adapters are used based on voltage requirements.</p>
<hr data-start="475" data-end="478">
<h3 data-start="480" data-end="520">Components Powered Using 5 V Adapter</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Component | Quantity | Voltage | Load Current (each)
-- | -- | -- | --
Tower Pro MG995 Servo Motor | 2 | 5 V | 1200 mA
Tower Pro SG90 Servo Motor | 1 | 5 V | 250 mA
ESP32 | 1 | 5 V | 250 mA

</div></div>
<p data-start="1171" data-end="1190">After applying FOS:</p>
<p data-start="1192" data-end="1218">= 1.2 × 0.3<br data-start="1203" data-end="1206">
= <strong data-start="1208" data-end="1218">0.36 A</strong></p>
<hr data-start="1220" data-end="1223">
<h2 data-start="1225" data-end="1251">Final Adapter Selection</h2>
<ul data-start="1253" data-end="1365">
<li data-start="1253" data-end="1310">
<p data-start="1255" data-end="1310"><strong data-start="1255" data-end="1275">5 V, 4 A Adapter</strong> → For ESP32 and all servo motors</p>
</li>
<li data-start="1311" data-end="1365">
<p data-start="1313" data-end="1365"><strong data-start="1313" data-end="1334">12 V, 1 A Adapter</strong> → For 30 RPM DC geared motor</p>
</li>
</ul>
<p data-start="1367" data-end="1508">
* Separate adapters are used to ensure sufficient current supply, prevent voltage drops, and protect the ESP32 from high-current motor loads.</p><!--EndFragment-->
</body>
</html>