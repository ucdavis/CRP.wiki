Database Changes:
* Financial Account:
Added FinancialSegementString
Made Chart and Account nullable



PreDeployment Steps:
1. Go through accounts and ones that are no longer active/valid deactivate


Deployment Steps:
1. Update the database
2. Update/Add Setting UseCoa (true/false)
3. Write a script to set Financial Account Info: Set Name to Account, add FSS for all accounts ???
