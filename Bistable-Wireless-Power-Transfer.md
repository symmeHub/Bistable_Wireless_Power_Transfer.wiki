# Welcome to the Non-linear Electromecanique Receiver for Wireless Power Transfer project!

![Bistable_WPT_Logo](https://github.com/user-attachments/assets/a7078e45-85d0-47c3-9dbf-860515d3938f)

## Aim
The use of implanted biomedical devices has significantly increased in modern medicine. To supply these devices without requiring regular surgery, we focus on **wireless power transfer through the human body**.

## Health impact of magnetic field
Exposure to strong and high frequency magnetic fields **induce eddy currents within the human body**. If sufficiently large, these currents could cause unwanted stimulation of nerves and muscles, and affect other biological processes. Another undesired outcome is **the patient body warming up to the hyperthermia**. This phenomenon is the results of eddy currents circulating through the body, but might also come from the mouvement of water molecules subject to the magnetic field (like in a microwave oven) depending on its frenquency. [[1]](https://www.epfl.ch/campus/security-safety/en/lab-safety/hazards/static-magnetic-fields-hazard/)

<img src="https://github.com/user-attachments/assets/46f58914-6c0f-4f93-92b5-3d5531b64fe8" height="280">\
\
To prevent the use of dangerous magnetic field, **organizations like the ICNIRP suggest the use of norms and guidelines**. [[2]](https://www.icnirp.org/cms/upload/publications/ICNIRPemfgdl.pdf)

<img src="https://github.com/user-attachments/assets/d38b80d6-c6b1-4a06-b19b-9c3c4ab42e58" width="500">\
\
As seen on the diagram, in order to use a magnetic field with a greater amplitude, **the frequency of said magnetic field must be decreased** to avoid any risk on the health of the patient.\
Moreover, **lower frequency magnetic fields will have an easier time passing through conductive materials** like a steel housing of an implanted device and **wont cause EMI in nearby electronic circuits**.

## Wireless Power Transfer for Medical Application
The most traditional WPT transmitters technology work on the principle of electromagnetic induction. When a sinusoidal magnetic field pass in a coil, it produce a sinusoidal electric current of the same frequency.\
<img src="https://github.com/user-attachments/assets/37370a01-53e8-48fc-ab30-3e3c5faa72fb" width="500">\
Those receivers operate at a magnetic field of ~1 Mhz, which put heavy constraint on the amplitude of the magnetic field used according to health standards.\
To resolve this issue, some research groups proposed using electromechanical receivers instead. The simplest design works by replacing the coil by a cantilever beam with a magnet at its tip. The sinusoidal magnetic field applies a force on the magnet that bends the beam. Then, a piezoelectric material converts the mechanical energy into electrical energy.  

<img src="https://github.com/user-attachments/assets/2c6d4efe-4872-4d48-82b9-04e0e5fcba56" width="500">\
\
With this kind of receiver, the operating frequency of the system can go as low as 50-100Hz which is still to high to use a magnetic field with a significant amplitude. To further decrease this frequency, the only way is increasing the magnetic mass and thus the volume. This is contradictory with the purpose of the receiver which must be miniaturized to fit inside a human body.\
\
To solve these issues, **we aim to design a miniaturized receiver that works with a magnetic field of ~1 Hz**, to limit the absorption into the body and allow greater efficiency at no risk to health.

![Inductive_vs_Electrodynamic_WPT](https://github.com/user-attachments/assets/48f62a1f-4ea7-4e89-b4dc-7d425449f220)

## Concept
The key limitation of aforementioned receivers are their linear behaviour. This results in systems with a sinusoidal response with the same frequency as the excitation, which means that **if a receiver works best for a certain frequency, the magnetic field must be of the same frequency** for an optimal power transfer.
Since we have such a heavy constraint on the frequency of the magnetic field, **we need a system that would still operate at its optimal frequency even when excited at a very low frequency**. One way to achieve this is by using a non-linear electromechanical receiver.\
\
**The proposed receiver uses a buckled beam architecture that induces Duffing-type non-linearity**. A magnet is placed at the center of the buckled beam to allow the system to tip over from a stable position to another with the variation of the magnetic field. An Amplified Piezoelectric Actuator (APA) is used to convert the mechanical energy of the system into electrical energy.

<img src="https://github.com/user-attachments/assets/50f384fb-b7aa-4e48-a82d-2f1c9a4ef84a" width="600">

## Working principle
As said before, the main purpose of using a electromecanical non-linear receiver is to multiply the excitating frequency. As such, the displacement of the magnetic mass should illustrate this behaviour. Through analitical analysis, we calculate the governing differential equations of the system [[3]](https://iopscience.iop.org/article/10.1088/1361-665X/ac8d3d/meta). From these equations, we perform a numerical analysis to determine the response of the receiver to a sinusoidal excitation:

<img width="450" alt="deplacement" src="https://github.com/user-attachments/assets/7850213b-1c44-4a84-9caa-947c67d1430e">\
<img width="500" alt="deplacement" src="https://github.com/user-attachments/assets/e8e7517c-67c8-432e-9fb1-4d7b6de66e9c">\
\
Even so the excitation is a sinusoidal wave, the behaviour of the receiver is close of a linear receiver impulse reponse. Therefore, the theoritical limits of energy harvesting from a linear harvester–from the need to preserve the sinusoidal steady state–no longer apply. Instead, **the goals** are **to harvest all the available energy from the magnetic mass movement**, and more importently, **to optimize the design of the bistable receiver in order to get the highest energy impulse from the highest magnitude magnetic field**-and thus the need to work at an extremly low frequency to comply with health guidelines-.