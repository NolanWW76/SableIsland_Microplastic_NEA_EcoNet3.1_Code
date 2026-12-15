# SableIsland_Microplastic_NEA_EcoNet3.1_Code
# This is code for my assignment on making an NEA model
# This model is on the trophic transfer of microplastics in coastal sable Island. 
# Reference area: 57.04 km2
# Time unit: Days
# EcoNet3.1 Method Used: Adaptive time-step (Runge-Khutta-Fehlberg)
# EcoNet3.1 Total Time (t): 1825
# EcoNet3.1 Sensitivity: 0.001

# Initial Storages (particles/m2)
Terrestrial_Vegetation = 0.04031381
Marine_Zooplankton = 1624.35484
Intertidal_Invertebrates = 0.15935484
Small_Foraged_Fish = 0.000488065
Pelagic_Birds = 0.000003573
Intertidal_Birds = 0.00000003068
Seals = 0.01386746
Wild_Horses = 0.000060975

# Boundary Inputs (Particles/m2/d) 
* -> Marine_Zooplankton c=9746.12955
* -> Intertidal_Invertebrates c=0.159345906
* -> Pelagic_Birds c=0.0000000825445
* -> Seals c=0.00291585

# Boundary Outputs / Egestion and Environmental Losses (%/d)
Terrestrial_Vegetation -> * c=0.001005401
Marine_Zooplankton -> * c=6.0
Intertidal_Invertebrates -> * c=1.0
Small_Foraged_Fish -> * c=1.0
Pelagic_Birds -> * c=0.04621
Intertidal_Birds -> * c=1.0
Seals -> * c=0.2084075
Wild_Horses -> * c=1.0

# Trophic Transfers and Fecal Deposition (donor-controlled rates, %/d)
Marine_Zooplankton -> Small_Foraged_Fish c=0.000000318624
Marine_Zooplankton -> Pelagic_Birds c=0.00000000002541
Marine_Zooplankton -> Intertidal_Birds c=0.000000000009444
Small_Foraged_Fish -> Pelagic_Birds c=0.00008456
Small_Foraged_Fish -> Seals c=0.0603466
Seals -> Terrestrial_Vegetation c=0.0039825
Terrestrial_Vegetation -> Wild_Horses c=0.0015125
Terrestrial_Vegetation -> Intertidal_Invertebrates c=0.000221962
Intertidal_Invertebrates -> Intertidal_Birds c=0.00000009626
