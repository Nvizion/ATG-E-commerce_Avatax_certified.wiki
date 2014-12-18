# Development Specs:
These are the minimum softwares which are required to run the Avalara tax Integrator with ATG CSC.
ATG 10.1 or higher, CSC 10.1 or higher, jdk1.6.0_18 or higher, jboss-5.1.0.GA or higher, Oracle11/10.

## # 2.1	Installation steps for Avalara Tax integrator for ATG with CSC (No customizations):

*  Copy the “CSRAvalaraTax”, “CSRAvalaraTaxConnector” integrator modules under ATG_ROOT (ATG/ATG10.1)         directory.
* Change your account information details which are given by Avalara, in /config/com/Avalara/tax/integration/utils/AvalaraConnectionUtility component.
* accountNumber   -- Account number given by Avalara.
* licenseKey  --  licenseKey  number given by Avalara.
* Include CSRAvalaraTax and CSRAvalaraTaxConnector Integration modules as the last config layer while         building the application. (Build script might need to be updated to include these modules.)
* Deploy the EAR file in the server and start the CSC application.
* Navigate through your CSC interface and see tax is calculated from Avalara for return orders and update  orders, you can also verify the tax in Avalara tax admin console.

        
