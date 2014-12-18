# Overview
The Avalara Tax Integration with ATG was developed by the Nvizion team to integrate Avalara’s tax API with the ATG e-Commerce solution. This implementation has been certified by the Avalara team to work with their tax software solution.

# Development Specs

ATG 10.1 or higher, jdk1.6.0_18 or higher, jboss-5.1.0.GA or higher, Oracle11/10

# Installation

## Steps for Avalara Tax integrator for ATG application with no customizations :
 *  	Copy the “AvalaraTax”, “AvalaraTaxConnector” integrator modules under ATG_ROOT (ATG/ATG10.1) directory.
 *	Change your account information details which are given by Avalara, in  /config/com/Avalara/tax/integration/utils/AvalaraConnectionUtility component.
accountNumber   -- Account number given by Avalara.<br>
licenseKey  --  licenseKey  number given by Avalara.
 * 	Include AvalaraTax and AvalaraTaxConnector Integration modules as the last config layer while building the application. Eg: build script needs to update to include these modules.
 *	Run all the DB scripts in your database which are provided in DBScripts folder as per the schema name.
Scripts under ATGCORE folder in DBScripts folder– run in your ATG Core schema.
Scripts under ATGCATA folder in DBScripts folder - run under catalog schema.
 *      Deploy the EAR file in the server and start the ATG application.
 *      Navigate through your application and see the tax is calculated for order from Avalara, you can also verify the tax in Avalara tax admin console.

## Steps for Avalara Tax integrator for ATG application with customizations :
 *	Copy the “AvalaraTax”  integrator module under ATG_ROOT (ATG/ATG10.1) directory.
 *	Change your account information details which are given by Avalara, in /config/com/Avalara/tax/integration/utils/AvalaraConnectionUtility  component .
accountNumber   -- Account number given by Avalara.<br>
licenseKey  --  licenseKey  number given by Avalara.
 *	Create or Update the below mentioned component’s properties to make use of the AvalaraTax Integration module in your customized (current) module.

       *  /config/atg/commerce/order/processor/VerifyOrderAddresses
  addressVerificationProcessor=/atg/commerce/payment/AvalaraAddressVerificationProcessor
     *  /config/atg/commerce/pricing/calculators/TaxProcessorTaxCalculator
  $class=com.avalara.tax.integration.AvalaraTaxProcessTaxCalculator
  taxProcessor=/atg/commerce/payment/AvalaraTaxProcessor
  calculateTaxByShipping=false
  billingAddressPropertyName=billingAddress

 *	Merge the repository messaging and pipeline definition files from AvalaraTax module to your customized module. List of definition files need to be merged are mentioned below : 
     *	/config/atg/commerce/catalog/custom/ customCatalog.xml
     *	/config/atg/commerce/order/orderrepository.xml
     *	/config/atg/dynamo/messaging/dynamoMessagingSystem.xml
     *  /config/atg/commerce/commercepipeline.xml


