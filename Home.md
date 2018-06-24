MDCS is a set of python tools for simulating/plotting/fitting spectra taken in multidimensional coherent spectroscopy.

### Requirements:
Bare Package:
numpy , pandas

Fitting Classes:
lmfit, emcee, corners


As of right now MDCS_Diagrams.py is the main file.  It includes two classes.  One for each Feynman diagram and one for generating multidimensional spectra.  The fitting code has not been uploaded.

An example is Two_Level.py.  This example calculates the MDCS of inhomogeneously broadened ensemble of two-level systems.


Example Usage:


import MDCS_Diagrams as MD

'Define Parameters i.e. how much bandwidth etc.'  

Important use THz/ps and meV as shown in the Two_Level.py example.

'Create a Diagram'
D1 = MD.Diagram(name = 'D1') #Let's name the diagram D1

D1.updateParams( [1,0,0,0,.4,.4,.4,.8,.001,.001]) #Use meV

Once you update the Params they are printed as:
*            meV       THz
*            Dipole^4  1.000  1.000000 "Amplitude term proportional to dipole moments to the fourth"
*            W_tau     0.000  0.000000 "Energy during tau"
*            W_T       0.000  0.000000 "Energy during T"
*            W_t       0.000  0.000000 "Energy during t"
*            g_tau     0.400  0.607707 "Linewidth during tau"
*            g_T       0.400  0.607707 "Linewidth during T"
*            g_t       0.400  0.607707 "Linewidth during t"
*            Sigma     0.800  1.215414 "Inhomogeneous linewidth but not FWHM, just sigma of a gaussian"
*            Delta     0.001  0.001519 "Chemical/Energy Shift, only applies during t" Can set to zero and use a different W_T
*            Delta_g   0.001  0.001519 "Interaction induced dephasing, only applies during t" Can set to zero and use a 
                           different g_T

Let's do another one!

D2 = MD.Diagram(name = 'D2')

D2.updateParams( [1,0,0,0,.4,.4,.4,.8,.001,.001])

Create the "System" spectra that you want to simulate
Spectra1 = MD.Spectra(D1,D2,name = '1')

Spectra1.FWM_S1(tMesh,tauMesh,Tdelay)

This will create FWM time and frequency domain data as Spectra1.FWMS1 and Spectra1.FWMS1_E

Note: If you want to use the same diagrams to generate a double quantum spectrum call 

Spectra1.FWM_S3(tMesh,tauMesh,Tdelay)

This will create saved spectra in Spectra1.FWMS3 (time) and Spectra1.FWMS3_E (energy)


