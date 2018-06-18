# Welcome to the FreeRTOS_01 wiki! #

## Projeto de exemplo de utilização do FreeRTOS com o tm4c123gh6pm. ##
### Configuração do projeto ###
#### Adicionar Variavel de build ####
1. No ccs, em windows -> preferences
2. Em Code Composer Studio -> Build -> Variables
3. Adicionar a variável TIVAWARE com o valor C:/ti/TivaWare_C_Series-2.1.3.156/

#### Configurar Compilador ####
1. Project -> Preferences -> Build -> Arm Compiler -> Include Options
2. em Add dir to #include search path adicionar
   - ${TIVAWARE}
   - ${PROJECT_ROOT}/third_party/FreeRTOS/Source/include
   - ${PROJECT_ROOT}/third_party/FreeRTOS/Source/portable/CCS/ARM_CM4F
3. Project -> Preferences -> Build -> ARM Linker -> File Search Path
4. em include library file or command file as input 
   - Adicionar "${TIVAWARE}/driverlib/ccs/Debug/driverlib.lib"

#### Interrupções ####
Verificar que no arquivo tm4c123gh6pm_startup_ccs.c devem ser adicionadas as linhas

``` c
//*****************************************************************************
//
// External declarations for the interrupt handlers used by the application.
//
//*****************************************************************************
// To be added by user
extern void xPortPendSVHandler(void);
extern void vPortSVCHandler(void);
extern void xPortSysTickHandler(void);
```
sendo ```vPortSVCHandler``` utilizada no ```SVCall handler```, ```xPortPendSVHandler``` para o ```PendSV handler``` e o ```xPortSysTickHandler``` no  The ```SysTick handler```