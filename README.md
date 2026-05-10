# Atmospheric Refraction Simulator

**Repository:** [https://github.com/kotoezh/atmospheric_refraction_model](https://github.com/kotoezh/atmospheric_refraction_model)

A web-based tool designed to simulate and visualize the effects of atmospheric refraction on light rays over the Earth's curved surface. This simulator allows users to explore how different atmospheric conditions (temperature, pressure, humidity) affect the appearance of distant objects.

## Features

- **Interactive Ray Tracing:** Visualize the path of light rays from the observer to a target object.
- **Multiple Simulation Algorithms:**
  - **Numerical (Step-based):** High-precision integration of the ray path.
  - **Analytical (Layered):** Models the atmosphere as discrete layers with constant refractive indices.
  - **Analytical (Circular Arcs):** Efficiently approximates ray paths using circular arcs based on local refractive index gradients.
- **Adjustable Atmospheric Profiles:**
  - Control surface pressure, air temperature, and surface (water/land) temperature.
  - Configure relative humidity for both ambient air and the surface.
  - Adjust the smoothing factor for the exponential transition between surface and ambient conditions.
- **Visual Comparisons:**
  - **Ray Path Graph:** A cross-sectional view showing Earth's curvature, the target object, and the calculated ray trajectories.
  - **Observer View:** A simulated image of a checkerboard target as seen through the atmosphere.
  - **Ideal View (Vacuum):** A comparison view showing how the object would appear without atmospheric refraction.
- **Geometric Flexibility:** Set observer height, object height, distance, and Field of View (FOV).

## How it Works

The simulator uses the **Barometric formula** to determine pressure at various altitudes and the **Magnus-Tetens formula** to calculate vapor pressure based on temperature and relative humidity. The refractive index is then derived using a standard optical formula for air.

Ray trajectories are calculated based on **Bouguer's Law** and the local refractive index gradient, accounting for the spherical geometry of the Earth.

## Mathematical Models & References

The simulation is based on the following physical models and formulas:

### 1. Atmospheric Profile
- **Temperature & Humidity Gradient:** Uses an exponential decay model to simulate the transition between surface conditions and ambient air:
  $$T(z) = T_{air} + (T_{surface} - T_{air}) \cdot e^{-k \cdot z}$$
- **Barometric Formula:** Calculates air pressure $P$ at height $z$:
  $$P(z) = P_{surf} \cdot \exp\left(-\frac{g \cdot M \cdot z}{R \cdot T_{avg}}\right) \approx P_{surf} \cdot \exp\left(-\frac{0.03416 \cdot z}{T_{air} + 273.15}\right)$$
  *Reference:* [Wikipedia - Barometric Formula](https://en.wikipedia.org/wiki/Barometric_formula)
- **Vapor Pressure (Magnus-Tetens):** Calculates the saturation vapor pressure $e_s$:
  $$e_s = 6.112 \cdot \exp\left(\frac{17.67 \cdot T_C}{T_C + 243.5}\right)$$
  *Reference:* [Wikipedia - Magnus-Tetens Approximation](https://en.wikipedia.org/wiki/Clausius%E2%80%93Clapeyron_relation#Meteorology_and_climatology)

### 2. Refractive Index of Air
The simulator uses a simplified formula for the atmospheric refractivity $N$:
$$N = (n - 1) \cdot 10^6 = \frac{77.6 \cdot P}{T} - \frac{5.6 \cdot e}{T}$$
Where:
- $P$ is pressure in hPa
- $T$ is temperature in Kelvin
- $e$ is partial water vapor pressure
*Reference:* [Rüeger, J. M. (1996). Electronic Distance Measurement](https://link.springer.com/book/10.1007/978-3-642-80233-1)

### 3. Ray Tracing & Refraction
- **Bouguer's Law (Spherical Snell's Law):** Light rays follow a path such that the following remains constant:
  $$n(r) \cdot r \cdot \cos(\theta) = \text{const}$$
  Where $r$ is the distance from the Earth's center ($R + z$) and $\theta$ is the angle relative to the local horizontal.
  *Reference:* [Wikipedia - Snell's Law (Vector Form)](https://en.wikipedia.org/wiki/Snell%27s_law)
- **Relative Curvature:** The bending of the ray relative to the Earth's surface:
  $$\kappa_{rel} = \left(\frac{1}{n} \frac{dn}{dr} + \frac{1}{r}\right) \cos(\theta)$$

## Technologies Used

- **HTML5 & CSS3:** For the user interface and responsive layout.
- **Vanilla JavaScript:** Core simulation logic and ray-tracing algorithms.
- **Canvas API:** High-performance rendering for the ray graphs and visual simulations.

## Usage

1. Open `refraction_sim.html` in any modern web browser.
2. Adjust the **Geometric Parameters** to set the scene (e.g., observer at 2m looking at a 10m target 15km away).
3. Modify the **Atmospheric Profile** to simulate specific weather conditions (e.g., a "superior mirage" by setting the surface temperature lower than the air temperature).
4. Click **Simulate** to update the visualizations.

## Credits

- **Original Author:** [User/Project Owner]
- **Co-Author (Implementation & Documentation):** Gemini CLI (AI Assistant)
