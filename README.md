# Design-of-FIR-Filters-using-rectangular-window
#          DESIGN OF FIR DIGITAL FILTERS USING RECTANGULAR WINDOW
# AIM: 
          
  To generate design of low pass FIR digital filter using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for LPF,HPF,BPF, BSF
~~~scilab
clc;
clear;
close;

N = 21;
fc = 0.25;
fc1 = 0.15;
fc2 = 0.35;

// Low Pass
scf(1);
hn = wfir("lp", N, [fc], "re", []);
plot2d(hn);
xtitle("Low Pass FIR Filter");

// High Pass
scf(2);
hn = wfir("hp", N, [fc], "re", []);
plot2d(hn);
xtitle("High Pass FIR Filter");

// Band Pass
scf(3);
hn = wfir("bp", N, [fc1 fc2], "re", []);
plot2d(hn);
xtitle("Band Pass FIR Filter");

// Band Stop
scf(4);
hn = wfir("sb", N, [fc1 fc2], "re", []);
plot2d(hn);
xtitle("Band Stop FIR Filter");
~~~


# OUTPUT for LPF,HPF,BPF, BSF
<img width="1913" height="1007" alt="Screenshot 2026-12-08 104003" src="https://github.com/user-attachments/assets/d849ed9f-327a-49a8-a90f-71557ae918d3" />
<img width="1917" height="1007" alt="Screenshot 2026-12-08 104138" src="https://github.com/user-attachments/assets/4564e107-1ff5-4422-9ecf-51f532c94e2b" />
<img width="1910" height="1007" alt="Screenshot 2026-12-08 104219" src="https://github.com/user-attachments/assets/6fa24cc3-9099-40ad-aca9-d0ed19a79d05" />
<img width="1916" height="1010" alt="Screenshot 2026-12-08 104246" src="https://github.com/user-attachments/assets/835bc3f6-93d2-459a-907a-45e324547ab1" />





# RESULT
The FIR Digital Filters namely Low Pass Filter (LPF), High Pass Filter (HPF), Band Pass Filter (BPF), and Band Stop Filter (BSF) were successfully designed using the Rectangular Window method in SCILAB, and the corresponding impulse response/filter characteristics were obtained successfully.
