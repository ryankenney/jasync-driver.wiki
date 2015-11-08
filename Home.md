jasync-driver
====================

**Treat asynchronous Java actions as synchronous. Don't just chain actions together, write standard declarative conditional logic, with callbacks abstracted out!**

No dependencies. 100% pure Java. Works with GWT. Tastes great. Less filling.

A Quick jasync-driver Example
--------------------

With jasync-driver, we can define the logic block as if everything is synchronous.
For example, given this logic involving asynchronous actions:

* Read User Permissions
* If User Has "edit" Permissions
	* Prompt User for New Value
	* Store New Value
	* If Store Fails
		* Notify User of Failure
* If User Does Not Have "edit" Permissions
	* Notify User of Permissions Issue

We can write this code:

```java
	final JasyncDriver driver = new JasyncDriver();
	driver.execute(new DriverBody() {
		public void run() {
			Permissions permissions = driver.execute(readUserPermissions, user);
			if (!driver.execute(hasEditPermission, permissions)) {
				driver.execute(notifyPermissionsError);
			} else {
				String userInput = driver.execute(promptUserForNewValue);
				Status storeStatus = driver.execute(updateStoredValue, userInput);
				if (storeStatus != Status.OK) {
					driver.execute(notifyStoreError);
				}
			}
		}
	});
```
Seems like magic, right? See the side menu for more information.