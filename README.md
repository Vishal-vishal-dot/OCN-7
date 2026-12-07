# MEASUREMENT OF FIBER OPTIC LOSS - SIMULATION

## AIM
To measure propagation loss and bending losses for two different wavelengths in plastic optical fiber using Python simulation.

## SOFTWARE REQUIRED
* Python 3.x
* Python IDE

## PROCEDURE
1. Import the required Python libraries, namely NumPy, Pandas, and Matplotlib, for calculations, tabulation, and plotting graphs.

2. Define the fiber lengths, input and output amplitudes, and bending diameters with their corresponding input and output amplitudes.

3. Calculate propagation loss for different fiber lengths using the input and output amplitudes.

4. Calculate bending loss for different bending diameters using the corresponding input and output amplitudes.

5. Display the calculated propagation and bending losses in tabular form using Pandas DataFrames.

6. Generate sinusoidal waveforms to compare input and output signals for different fiber lengths and bending diameters.

7. Plot the graphs with appropriate titles, axis labels, legends, and grid lines, and observe the variation in optical signal loss.

## PROGRAM
```
import numpy as np, pandas as pd, matplotlib.pyplot as plt
vin = 2.0
L = np.array([1, 3])
D = np.array([10, 8, 6, 4, 3, 2, 1])
out_L = {"660 nm": [1.60, 0.95], "950 nm": [1.75, 1.30]}
out_D = [1.55, 1.50, 1.42, 1.28, 1.10, 0.82, 0.48]
for w, v in out_L.items():
    a = np.log(v[0] / v[1]) / (L[1] - L[0])
    print(f"\nPropagation Loss - {w}")
    print(pd.DataFrame({"Length (m)": L, "I/P (V)": vin, "O/P (V)": v}).to_string(index=False))
    print(f"Attenuation = {a:.4f} Np/m = {a * 20 / np.log(10):.4f} dB/m")
print("\nBending Loss - 660 nm")
print(pd.DataFrame({"Diameter (cm)": D, "I/P (V)": vin, "O/P (V)": out_D}).to_string(index=False))
plt.figure(figsize=(7, 4))
for w, v in out_L.items():
    plt.plot(L, v, "o-", label=w)
plt.xlabel("Fiber Length (m)"); plt.ylabel("Output Amplitude (V)"); plt.title("Propagation Loss")
plt.legend(); plt.grid(); plt.show()
plt.figure(figsize=(7, 4))
plt.plot(D, out_D, "s-")
plt.xlabel("Bending Diameter (cm)"); plt.ylabel("Output Amplitude (V)"); plt.title("Bending Loss")
plt.grid(); plt.show()
t = np.linspace(0, 0.004, 1000)
wave = lambda a: a * np.sin(2 * np.pi * 1000 * t)
show = [10, 6, 3, 1]
plt.figure(figsize=(10, 5))
for d in show:
    vo = out_D[list(D).index(d)]
    plt.plot(t, wave(vin), label=f"Input {d} cm")
    plt.plot(t, wave(vo), "--", label=f"Output {d} cm")
plt.xlabel("Time (s)"); plt.ylabel("Voltage (V)"); plt.title("Bending Loss")
plt.legend(ncol=2, loc="center"); plt.grid(); plt.show()
plt.figure(figsize=(10, 5))
for w, v in out_L.items():
    for l, vo in zip(L, v):
        plt.plot(t, wave(vin), label=f"Input {l} m ({w})")
        plt.plot(t, wave(vo), "--", label=f"Output {l} m ({w})")
plt.xlabel("Time (s)"); plt.ylabel("Voltage (V)"); plt.title("Propagation Loss")
plt.legend(ncol=2, loc="center right"); plt.grid(); plt.show()
```

## OBSERVATION
<img width="968" height="1600" alt="image" src="https://github.com/user-attachments/assets/e186d3fe-38e2-411e-bd39-492bd38d91e3" />
<img width="857" height="470" alt="image" src="https://github.com/user-attachments/assets/1822c4f6-967a-42f7-a66a-adce8a0bfab6" />
<img width="857" height="470" alt="image" src="https://github.com/user-attachments/assets/f816df6a-0b76-4b9b-aa54-af2f9022420d" />
<img width="613" height="393" alt="image" src="https://github.com/user-attachments/assets/be7fffd3-59dd-4e16-9af8-fb4f66ce15ac" />
<img width="613" height="393" alt="image" src="https://github.com/user-attachments/assets/f13cca55-ce59-48ba-81aa-af6d64743b8a" />



## RESULT
Propagation loss and bending losses for 660nm and 950nm wavelengths were measured.
Attenuation values compared and bending loss characteristics plotted.
