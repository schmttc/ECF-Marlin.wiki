# Forked Marlin Repositories
The two main repositories are forked from Marlin/Marlin (Firmware) and Marlin/Configurations. This way we can update our codebase with a fork sync, and create pull requests back.

Unique branches with the “ecf-” prefix are used to host our code and keep it separate from upstream

We follow the branch naming pattern ecf-[model]-[mainboard]

# Modified Files
The files below are included in Marlin mainline from 2.0.9.3
* src\feature\easythreed_ui.cpp - Button behavior main code
* src\feature\easythreed_ui.h - Button behavior C header file
* src\pins\stm32f1\pins_MKS_ROBIN_LITE.h - Added pin definitions for EXP1 port reassigned from LCD to Buttons, ET4000+ mainboard
* src\MarlinCore.cpp - Triggers for UI code
## Configurations
### config/examples/EasyThreeD/ET4000PLUS/
* Configured for EasyThreeD K7
