
# RX Calculator — Cool Roof Savings Estimator (Thermal Comfort v2)

This build adds a **temperature-dependent** comfort model and **insulation-aware** indoor temperatures.

### Model summary
- **Surface temperature** scales with **SRI**; dark (low SRI) roofs can be **>30°C** hotter than ambient on hot days, while high-SRI cool roofs run closer to ambient.  
- **Hotter ambient → larger delta** between cool and dark roofs (benefit increases on hotter days).  
- **Indoor temperature** is reduced by insulation (XPS/PU) by scaling the roof-to-indoor coupling with the **U-value** (lower U → lower indoor rise).

### Sources
- U.S. DOE: conventional roofs can reach ~**65°C** (150°F) under summer sun.  
- U.S. EPA: cool roofs can lower **indoor** temperatures by **~1.2–3.3°C** in non‑AC homes.  
- CRRC/industry: cool roofs can be **20–40°F (11–22°C)** cooler than dark roofs; some report up to **70°F (≈39°C)**.

