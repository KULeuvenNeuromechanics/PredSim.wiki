*To do: this page needs further improvement*

## PredSim workflow
Running the main script starts the simulation workflow:

### Step 1. User inputs
The minimally required input is an OpenSim model file. Optional settings can be used to tune neuro-muscular properties, set constraints (e.g. speed, periodic vs symmetric gait, number of synergies), adapt solver settings. An OpenSim motion file can be selected as initial guess.

### Step 2. Pre-processing 
OpenSimAD generates a function of the model’s inverse dynamics. Through the OpenSim API, muscle properties are read from the model. Muscle-tendon lengths and moment arms are evaluated for random poses spanning the physiological range, then approximated with polynomials. 

### Step 3. Create CasADi functions
MATLAB implementations of muscle dynamics, metabolic energy model and other model components (e.g., actuators, lumped stiffness), and the fitted polynomials are transcribed into CasADi functions. These functions contain an expression graph, which is used to calculate exact derivatives based on the chain rule. Figure 1 in [Falisse et al., 2019](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0217730) illustrates an example.

### Step 4. Optimal control problem
CasADi functions are combined to describe the full model dynamics. The OCP is formulated with a third order Radau collocation scheme. After setting bounds and initial guess, the OCP is solved using CasADi and IPOPT.

### Step 5. Post-processing
Kinematics and muscle activations are written to an OpenSim motion file. Inverse dynamics, metabolic energy, etc. are evaluated at the solution. All results and metadata are saved as a MATLAB data file.

### Step 6. Analysis
Code to plot and save figures is included.


## Folder structure

## Passing information between functions
Structs

### S (Settings)
Contains _all_ user inputs
All fields should have a default entry (set in getDefaultSettings), except limited amount of required inputs
See readme.md for more info
After PreProcessing, must be considered read-only.

### model_info
Contains all relevant information about the model
Created during PreProcessing, based on OpenSim model and Settings.
After PreProcessing, must be considered read-only.

### f_casadi
Contains all CasADi functions, created by subfunctions of createCasadiFunctions.
After createCasadiFunctions, must be considered read-only.

### R (Results)
Contains all results
Fields with results of optimisation variables are added at the end of OCP_formulation. Other fields are added through subfunctions of PostProcessing


