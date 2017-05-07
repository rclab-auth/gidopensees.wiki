# Features

### Materials

- **Standard Uniaxial Materials**
	- Elastic
	- Elastic Perfectly Plastic
	- Elastic Perfectly Plastic with Gap
	- Parallel 
	- Series
- **Uniaxial Steel Materials**
	- Steel01
	- Reinforcing Steel
- **Uniaxial Concrete Materials**
	- Concrete01 (zero tensile strength)
	- Concrete02 (linear tension softening)
	- Concrete04 (Popovics)
	- Concrete06
- **Other Uniaxial Materials**
	- Viscous
- **Multidimensional (nD) Materials**
	- Elastic Isotropic
	- Elastic Orthotropic
	- J2Plasticity
	- Damage2p
	- PressureIndependMultiYield
	- PressureDependMultiYield
- **Section Force-Deformation Materials**
	- Fiber
	- Plate Fiber
	- Elastic Membrane Plate

### Elements

- **ZeroLength Elements**
- **Truss Elements**
	- Truss
		- compatible with Elastic/Elastic Perfectly Plastic/Elastic Perfectly Plastic with Gap/Steel01/Viscous materials
	- Corotational Truss
		- compatible with Elastic/Elastic Perfectly Plastic/Elastic Perfectly Plastic with Gap/Steel01/Viscous materials
- **Beam-Column Elements**
	- Elastic Beam-Column
		- compatible with nD Elastic Isotropic material
	- Elastic Timoshenko Beam-Column
		- compatible with nD Elastic Isotropic material
	- Force-Based Beam-Column
		- compatible with Section Force-Deformation Fiber material
	- Displacement-Based Beam-Column
		- compatible with Section Force-Deformation Fiber material
- **Surface Elements**
	- Triangular (Tri31)
		- compatible with all nD materials
	- Quadrilaterals (Quad)
		- compatible with all nD materials
	- Shell
		- compatible with all nD materials
- **Solid Elements**
	- Standard Brick Element (stdBrick)
		- compatible with all nD materials

### Restraints/Constraints

- **Restraints**
	- Fix on nodes
	- Fix on line nodes
	- Fix on surface nodes
- **Constraints**
	- Body constraints (equalDOF) on nodes
	- Body constraints (equalDOF) on line nodes
	- Rigid diaphragm

### Loads

- **Forces**
	- Point forces
	- Line forces
	- Line uniform forces
	- Surface forces
- **Ground motion**
	- Ground motion from record
	- Sine ground motion

### Mass

- **Masses**
	- Point masses
	- Line masses
	- Surface masses

### Damping

- **Global rayleigh damping**
- **Rayleigh damping on specific regions**
	- Rayleigh damping on nodes including all elements of which all nodes 
	- Rayleigh damping on elements including all the connected elements

### Records

- **Records dialog window**

### Analysis Types

- **Eigenvalue (using point masses)**
- **Linear Static**
- **Nonlinear Static (Pushover)**
	- Load control
	- Displacement control
	- Monotonic or Cyclic
- **Linear Transient**
- **Nonlinear Transient**
	- Uniform ground motion excitation
	- Uniform sine excitation
	- Multi support ground motion excitation
	- Multi support sine excitation