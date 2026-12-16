# H2Giga-eModule_Co-Simulation-Models: stack-unit submodels
The folder contains all **eModule** submodels of low-temperature water electrolysis stack-units, namely alkaline electrolysis (**AEL**), proton exchange membrane electrolysis (**PEMEL**) & anione exchange membrane electrolysis (**AEMEL**). The submodels are suitable for use with the other **eModule** peripheral submodels. Due to varying potential electrolysis system setups, there are different variations of each stack-unit submodel. The systems are set up according to the modular electrolysis systems of Lange et al. (2024). The pyhsical connections of models are realized by stream connections. A stream connection is defined by a 8x1 vector of system variables. The first vector element represents the mass flowrate in [*kg/s*]. The second to sixth vector element are the mass fraction [*0-1*] of the mass flows elements, namely H2O, KOH, O2, H2 and N2, in that order. The seventh vector element is the temperature in [*K*]. The last vector element is the pressure in [*Pa*]. 
More details about model assumptions and necessary connections in a system setup are described in the technologies subchapter.

## Alkaline Electrolysis Stack-Units
The AEL can be operated with a mixed or separated liquid circulation. Therefore there are two submodels, *ael_su_mixed_circulation* and *ael_su_separated_circulation*, with a different number of model inputs. 
The mixed circulation setup has one general liquid stream inlet, that is separated on equal parts between the anode and cathode side in the stack-unit. The separated circulation setup has one liquid stream inlet for the anode side and one liquid stream inlet for the cathode side of the stack-unit. 
Other model inputs are the production rate setpoint of the stack-unit, from [*0-100 %*], a boolean Power State input (true = Power On, false = Power Off), and the ambient temperature in [K]. 

## Proton Exchange Membrane Electrolysis Stack-Units
The PEMEL can be operated with liquid inlet stream in both channels or only in the anode channel. Therefore there are two submodels, *pemel_su_1in* and *pemel_su_2in*, with different model inputs. 
The *pemel_su_1in* submodel has a single stream inlet for the liquid inlet to the anode channel. Other model inputs are the production rate setpoint of the stack-unit, from [*0-100 %*], a boolean Emergency Stop input (true = Emergency Stop Triggered, false = Emergency Stop Off), and the ambient temperature in [K]. Additionally, there is an input for the cathode outlet pressure, to calculate the gas outlet flowrate on the cathode side. 
The *pemel_su_2in* submodel has two stream inlets for seperated liquid inlets to the anode and cathode channel. Other model inputs are the production rate setpoint of the stack-unit, from [*0-100 %*], a boolean Power State input (true = Power On, false = Power Off), and the ambient temperature in [K].

## Anion Exchange Membrane Electrolysis Stack-Units
The AEMEL is only operated with the liquid inlet stream at the anode channel. Therefore, the functionality and interface is identical to the *pemel_su_1in* submodel. 

## References
[Lange et al., 2024]    Lange, H., Klose, A., Beisswenger, L., Erdmann, D., & Urbas, L. (2024). Modularization approach for large-scale electrolysis systems: A review. Sustainable Energy & Fuels, 8(6), 1208–1224. https://doi.org/10.1039/D3SE01588B

