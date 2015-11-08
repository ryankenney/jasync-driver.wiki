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

From here, you have to wrap each of the asynchronous actions in a Task object,
but the resulting code is arguably much more legible. Here is a more complete example:

```java
WebServer webServer;
UserInterface userInterface;
User user;

public void onUserClick() {
	
	final AsyncTask<User,Permissions> readUserPermissions = new AsyncTask<User,Permissions>() {
		public void run(final User user, final ResultHandler<Permissions> resultHandler) {
			webServer.readUserPermissions(user, new ReturnCallback<Permissions> () {
				public void handleResult(Permissions result) {
					resultHandler.reportComplete(result);
				}
			});
		}
	};

	final SyncTask<Permissions,Boolean> hasEditPermission = new SyncTask<Permissions,Boolean>() {
		public Boolean run(Permissions permissions) {
			return permissions.permissions.contains("edit");
		}
	};

	final SyncTask<Void,Void> notifyPermissionsError = new SyncTask<Void,Void>() {
		public Void run(Void arg) {
			userInterface.showError("User does not have edit permission");
			return null;
		}
	};

	final AsyncTask<Void,String> promptUserForNewValue = new AsyncTask<Void,String>() {
		public void run(final Void  arg, final ResultHandler<String> resultHandler) {
			userInterface.promptForNewValue(new ReturnCallback<String> () {
				public void handleResult(String result) {
					resultHandler.reportComplete(result);
				}
			});
		}
	};

	final AsyncTask<String,Status> updateStoredValue = new AsyncTask<String,Status>() {
		public void run(final String value, final ResultHandler<Status> resultHandler) {
			webServer.storeValue(value, new ReturnCallback<Status> () {
				public void handleResult(Status result) {
					resultHandler.reportComplete(result);
				}
			});
		}
	};

	final SyncTask<Void,Void> notifyStoreError = new SyncTask<Void,Void>() {
		public Void run(Void arg) {
			userInterface.showError("Store action failed");
			return null;
		}
	};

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
}
```