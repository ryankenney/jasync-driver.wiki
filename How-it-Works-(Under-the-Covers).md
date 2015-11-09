Execution Overview
--------------------

Here is the the basic internal execution of jasync-executor:

* JasyncDriver launches the DriverBody method
* When the DriverBody hits an AsyncTask:
	* JasyncDriver launches the asynchronous action with a callback to wake up JasyncDriver on return
	* JasyncDriver throws an Exception (Error) to quickly terminate the DriverBody
* Eventually the asynchronous action's callback wakes up JasyncDriver
* JasyncDriver caches any value returned by the asynchronous action
* JasyncDriver launches the DriverBody method
* When the DriverBody hits the same AsyncTask, it simply uses the cached return value instead of executing it again
* (the same process is repeated for each AsyncTask until the DriverBody exists cleanly)

The net effect is that thet DriverBody is potentially run many, many times,
but the AsyncTasks/SyncTasks are each run only once (or run as many times as they appear in the DriverBody--they can be reused).

Example of Internal Execution
--------------------

Here is a modified code example that includes logging to demonstration order of execution:

> Note that this is also prime example of why you cannot access external variables within a DriverBody without an AsyncTask/SyncTask wrapper.
> System.out.printf() is being called many more times than a developer would first expect.
> 
> However, in this particular case we're using these log messages to demonstrate the actual exeuction order of things.

```java
WebServer webServer;
UserInterface userInterface;
User user = new User("brad");

public ExampleAppWithLogging(WebServer webServer, UserInterface userInterface) {
	this.webServer = webServer;
	this.userInterface = userInterface;
}

/* ===== All actions wrapped in AsyncTask/SyncTask ===== */ 

public void onUserClick(final Runnable onComplete) {
	
	final AsyncTask<User,Permissions> readUserPermissions = new AsyncTask<User,Permissions>() {
		public void run(final User user, final ResultHandler<Permissions> resultHandler) {
			System.out.println("== Executing [readUserPermissions] ==");
			webServer.readUserPermissions(user, new ReturnCallback<Permissions> () {
				public void handleResult(Permissions result) {
					resultHandler.reportComplete(result);
				}
			});
		}
	};

	final SyncTask<Permissions,Boolean> hasEditPermission = new SyncTask<Permissions,Boolean>() {
		public Boolean run(Permissions permissions) {
			System.out.println("== Executing [hasEditPermission] ==");
			return permissions.toString().contains("edit");
		}
	};

	final SyncTask<Void,Void> notifyPermissionsError = new SyncTask<Void,Void>() {
		public Void run(Void arg) {
			System.out.println("== Executing [notifyPermissionsError] ==");
			userInterface.showError("User does not have edit permission");
			return null;
		}
	};

	final AsyncTask<Void,String> promptUserForNewValue = new AsyncTask<Void,String>() {
		public void run(final Void  arg, final ResultHandler<String> resultHandler) {
			System.out.println("== Executing [promptUserForNewValue] ==");
			userInterface.promptForNewValue(new ReturnCallback<String> () {
				public void handleResult(String result) {
					resultHandler.reportComplete(result);
				}
			});
		}
	};

	final AsyncTask<String,Status> updateStoredValue = new AsyncTask<String,Status>() {
		public void run(final String value, final ResultHandler<Status> resultHandler) {
			System.out.println("== Executing [updateStoredValue] ==");
			webServer.storeValue(value, new ReturnCallback<Status> () {
				public void handleResult(Status result) {
					resultHandler.reportComplete(result);
				}
			});
		}
	};

	final SyncTask<Void,Void> notifyStoreError = new SyncTask<Void,Void>() {
		public Void run(Void arg) {
			System.out.println("== Executing [notifyStoreError]  ==");
			userInterface.showError("Store action failed!");
			return null;
		}
	};

	/* ===== The main driver logic ===== */ 
	
	// ATTENTION: Familiarize yourself with the rules of DriverBody before
	// editing this block. The DriverBody.body() is recursively executed repeatedly,
	// with the result of Task executions read from cache.
	final JasyncDriver driver = new JasyncDriver(onComplete);
	driver.execute(new DriverBody() {
		public void run() {
			System.out.printf("Launching DriverBody%n");
			Permissions permissions = driver.execute(readUserPermissions, user);
			System.out.printf("Value of permissions: %s%n", permissions);
			Boolean hasPermission = driver.execute(hasEditPermission, permissions);
			System.out.printf("Value of hasPermission: %s%n", hasPermission);
			if (!hasPermission) {
				driver.execute(notifyPermissionsError);
			} else {
				String userInput = driver.execute(promptUserForNewValue);
				System.out.printf("Value of userInput: %s%n", userInput);
				Status storeStatus = driver.execute(updateStoredValue, userInput);
				System.out.printf("Value of storeStatus: %s%n", storeStatus);
				if (storeStatus != Status.OK) {
					driver.execute(notifyStoreError);
				}
			}
		}
	});
}
```
And here's the resulting output:

```
Launching DriverBody
== Executing [readUserPermissions] ==
[WEB SERVER] Requesting User Permissions for: brad
[WEB SERVER] Recieved User Permissions: view,edit
Launching DriverBody
Value of permissions: view,edit
== Executing [hasEditPermission] ==
Value of hasPermission: true
== Executing [promptUserForNewValue] ==
[UI] Ask User for New Value
[UI] User Provided New Value: foobar
Launching DriverBody
Value of permissions: view,edit
Value of hasPermission: true
Value of userInput: foobar
== Executing [updateStoredValue] ==
[WEB SERVER] Requesting Store Value: foobar
[WEB SERVER] Received Store Value Result: FAILURE
Launching DriverBody
Value of permissions: view,edit
Value of hasPermission: true
Value of userInput: foobar
Value of storeStatus: FAILURE
== Executing [notifyStoreError]  ==
[UI] Notify User: Store action failed!
```
As you can see, the body of DriverBody was executed many times (thus the repeating "Value of" output), but the tasks were each executed once.

If you want to play with this example in a debugger, checkout the code and see info.ryankenney.jasync_driver.example.Demos.demoWithLogging().