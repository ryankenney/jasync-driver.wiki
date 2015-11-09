Here is an example that includes all actions wrapped in AsyncTask/SyncTask objects
followed by the conditional logic that drives the whole thing. Note that the conditional
logic looks and feels like no asynchronous actions are involved.

If you want to play with this example in a debugger, checkout the code and run the the info.ryankenney.jasync_driver.example.Demos.demo() method.

```java
WebServer webServer;
UserInterface userInterface;
User user = new User("brad");

public ExampleApp(WebServer webServer, UserInterface userInterface) {
	this.webServer = webServer;
	this.userInterface = userInterface;
}

public void onUserClick(Runnable onComplete) {
	
	/* ===== All actions wrapped in AsyncTask/SyncTask ===== */ 
	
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
			return permissions.toString().contains("edit");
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

	/* ===== The main driver logic ===== */ 
	
	// ATTENTION: Familiarize yourself with the rules of DriverBody before
	// editing this block. The DriverBody.body() is recursively executed repeatedly,
	// with the result of Task executions read from cache.
	final JasyncDriver driver = new JasyncDriver(onComplete);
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