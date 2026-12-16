# H2Giga-eModule_Co-Simulation-Models
This folder collects the implemented Functional-Mock-Up-Units (FMUs) of PEA M16 in the P2O-Lab. 

## Main Model Interfaces
Model: `M16_EL40_ac.fmu`

### Model purpose
This FMU calculates the dynamic system output streams, minimal Service-Logic implementation and Standard-Integration-Profile (SIP) variables of an Alkaline Membrane Electrolyzer System containing, a Stack-Unit, two gas separation vessels, a pump, a heat exchanger with fan cooling and connecting pipes. 
The FMU must be connected to fresh water inlet stream vector (defined in the main input section), a productionRate-Setpoint from 0-100, a ControlOp Command of the Service Electrolyze (e.g. 4 for Command start), and an Emergency Stop Signal for successful operation.
The FMU was tested for a fixed-step solver configuration with 1s as a fixed time-step.

### Main Inputs

| Name | Description | Dimension / Type | Constraints |
|---|---|---|---|
| `stream_In` | Input material stream to the electrolyzer system (e.g. DI-water) | 8x1 double Material Stream defined as: Stream flowrate [*kg/s*], H2O mass fraction [*kg/kg*], KOH mass fraction [*kg/kg*], O2 mass fraction [*kg/kg*], H2 mass fraction [*kg/kg*], N2 mass fraction [*kg/kg*], Stream temperature [*K*], Stream pressure [*Pa*] | Flowrates can not be negative, Temperatures can not be below 273.15 K, Pressures can not be below 0 Pa |
| `Service_Electrolyze_ControlOp` | Electrolyze-Service operator control commands according to VDI/VDE/NAMUR 2658-4 Table 14 | 1x1 double |  |
| `productionRate_Setpoint` | Production-rate setpoint in % | 1x1 double | [0-100] |
| `EmergencyStop` | Emergency-stop signal | 1x1 double | 0 = Emergency Stop Triggered, 1 = Normal Operation |

### Main Outputs

| Name | Description | Dimension / Type | Constraints |
|---|---|---|---|
| `stream_H2_Out` | Hydrogen product stream | 8x1 double Material Stream defined as: Stream flowrate [*kg/s*], H2O mass fraction [*kg/kg*], KOH mass fraction [*kg/kg*], O2 mass fraction [*kg/kg*], H2 mass fraction [*kg/kg*], N2 mass fraction [*kg/kg*], Stream temperature [*K*], Stream pressure [*Pa*] | Flowrates can not be negative, Temperatures can not be below 273.15 K, Pressures can not be below 0 Pa |
| `stream_H2_Vent` | Hydrogen vent or relief stream | 8x1 double Material Stream defined as: Stream flowrate [*kg/s*], H2O mass fraction [*kg/kg*], KOH mass fraction [*kg/kg*], O2 mass fraction [*kg/kg*], H2 mass fraction [*kg/kg*], N2 mass fraction [*kg/kg*], Stream temperature [*K*], Stream pressure [*Pa*] | Flowrates can not be negative, Temperatures can not be below 273.15 K, Pressures can not be below 0 Pa |
| `stream_O2_Out` | Oxygen product stream | 8x1 double Material Stream defined as: Stream flowrate [*kg/s*], H2O mass fraction [*kg/kg*], KOH mass fraction [*kg/kg*], O2 mass fraction [*kg/kg*], H2 mass fraction [*kg/kg*], N2 mass fraction [*kg/kg*], Stream temperature [*K*], Stream pressure [*Pa*] | Flowrates can not be negative, Temperatures can not be below 273.15 K, Pressures can not be below 0 Pa |
| `water_consumption_O2_side` | Water consumption on the oxygen side | 1x1 double flowrate signal [*kg/s*] | Flowrate setpoint can not be negative |
| `stack-unit_SIP` | Stack Standard Integration Profile | 10x1 double SIP Output: Current Production Rate [*%*], current energy consumption [*W*], estimated degradation [*%*], operating hours [*h], current hydrogen production [*kg/h], hydrogen content in the system [*kg*], H2inO2 [*%*], O2inH2 [*%*], single cell voltage [*V*], single cell current density [*A/m2*]| Data type and structure not yet fully specified |
| `Electrolyze_ServiceState` | Current Electrolyze-Service operating state according to VDI/VDE/NAMUR 2658-4 Table 14 | 1x1 double | State values not fully specified |

## References
[VDI/VDE/NAMUR 2658-4] Modelling of module services. in VDI/VDE/NAMUR 2658 - Automation engineering of modular systems in the process industry, no. 4. 2022.
