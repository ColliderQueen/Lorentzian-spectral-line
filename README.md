#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Created on Fri Dec 27 02:42:25 2024

@author: benhammoudasalma
"""

import numpy as np
import matplotlib.pyplot as plt

# Parameters for the Lorentzian curve
gamma = 1.0  # Half-width at half-maximum (HWHM)
center = 0    # Center frequency
x_range = np.linspace(-10, 10, 1000)  # Frequency range

# Lorentzian function
def lorentzian(x, center, gamma):
    return (1 / np.pi) * (gamma / ((x - center)**2 + gamma**2))

# Calculate intensity values for the Lorentzian shape
intensity = lorentzian(x_range, center, gamma)

# Plotting
plt.figure(figsize=(8, 6))
plt.plot(x_range, intensity, color='blue', label='Lorentzian Spectral Line')

# Adding labels and title
plt.title('Lorentzian Spectral Line', fontsize=14)
plt.xlabel('Frequency', fontsize=12)
plt.ylabel('Intensity', fontsize=12)

# Adding the legend
plt.legend()

# Set background color to white
plt.gcf().set_facecolor('white')

# Show the plot
plt.grid(True)
plt.show()
