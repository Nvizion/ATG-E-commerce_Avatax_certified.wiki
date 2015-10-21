![](https://github.com/Nvizion/ATG-E-commerce_Avatax_certified/blob/master/images/1.png)
<br>
# Overview 
The Avalara Tax Integration Module provides the Tax calculations of any ATG E-commerce application with Avatax tax calculation web services. This module has provided all the configurations of Avatax, and which is easier to modify at server level also.

### Development Specs

* **ATG** 10.1 or higher
* **JDK** 1.6.0_18 or higher 
* **JBoss**-5.1.0.GA or higher
* **Oracle** 10 or higher

### Installation Steps for Avalara Tax integrator with ATG E-Commerce 
 *  	Copy the “**AvalaraTax**”, “**AvalaraTaxConnector**” integrator modules under ATG_ROOT (e.g. ATG/ATG10.1) directory.
 *	Change your account information details which are given by Avalara, in  **/config/com/Avalara/tax/integration/utils/AvalaraConnectionUtility** component.
**accountNumber**= Account number given by Avalara.<br>
**licenseKey**= licenseKey  number given by Avalara.
 * 	Include AvalaraTax and AvalaraTaxConnector Integration modules as the last config layer while building the application. Eg: build script needs to update to include these modules.
 *	Run all the DB scripts in your database which are provided in DBScripts folder as per the schema name.
Scripts under ATGCORE folder in DBScripts folder– run in your ATG Core schema.
Scripts under ATGCATA folder in DBScripts folder - run under catalog schema.
 *      Deploy the EAR file in the server and start the ATG application.
 *      Navigate through your application and see the tax is calculated for order from Avalara, you can also verify the tax in Avalara tax admin console.

### Installation Steps for Avalara Tax integrator for ATG E-Commerce CSC
 *	Copy the “**CSRAvalaraTax**”, “**CSRAvalaraTaxConnector**” integrator modules under ATG_ROOT (ATG/ATG10.1) directory.
 *	Change your account information details which are given by Avalara, in **/config/com/Avalara/tax/integration/utils/AvalaraConnectionUtility** component.
**accountNumber**=Account number given by Avalara<br>
**licenseKey**=licenseKey  number given by Avalara
 *	Include **CSRAvalaraTax** and **CSRAvalaraTaxConnector** Integration modules as the last config layer while building the application. (Build script might need to be updated to include these modules.)
 *	Deploy the EAR file in the server and start the CSC application.

* Navigate through your CSC interface and see tax is calculated from Avalara for return orders & update orders, you can also verify the tax in Avalara tax admin console.<br>


##### Provide the Avalara account details in the AvalaraConnectionUtility file to make the integration as execpted <br>
![](https://github.com/Nvizion/ATG-E-commerce_Avatax_certified/blob/master/images/avalara connection utility.png)

[Download Avalara jar](https://github.com/Nvizion/ATG-E-commerce_Avatax_certified/blob/master/Avalara-modules.zip)