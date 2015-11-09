Here are the two critical rules when implementing DriverBody:

* [Ensure that DriverBody is stable as it is executed after each AsyncTask returns](#ensure-that-driverbody-is-stable-as-it-is-executed-after-each-asynctask-returns)
* [Never use try/catch around AsyncTask/SyncTask executions within the JasyncDriver body
](#never-use-trycatch-around-asynctasksynctask-executions-within-the-jasyncdriver-body)

Ensure that DriverBody is stable as it is executed after each AsyncTask returns
-------------------

Behind the scenes, DriverBody.run() is executed several times for each execution of JasyncDriver.execute(). (See [How it Works](How it Works (Under the Covers)) for more info.)
Because of this, the conditional logic within the DriverBody must remain stable while the sofware waits for asynchrnous responses.
If the logic depends upon variables that could change during the wait, there's a chance the execution
order could change within DriverBody, causing an unexpected result. JasyncDriver does have some internal detection for these situations, but it's primarily up to you to avoid them.

The simplest solution is to enforce a more direct rule: **Never access (read/write) any mutable variables except those in the
method scope of DriverBody, or in the method scope of the parent method (since DriverBody is usually an anonymous class)**.
If you need to access other variables create a AsyncTask/SyncTask to do so. In contrast to the rest of DriverBody.run(),
AsyncTask/SyncTask objects that are execute within are each only executed once. After that, DriverBody receives a
cached result instead.

So, following this rule, here is an example of what not to do (see comments):

```java
		final JasyncDriver driver = new JasyncDriver();
		driver.execute(new DriverBody() {
			public void run() {
				Permissions permissions = driver.execute(readUserPermissions, user);
				// ERROR: Accessing a class variable! (defined outside of the DriverBody method)
				// This needs to be wrapped in a SyncTask
				if (updateServerValueCheckbox.isSet()) {
					// WARNING: This method may or may access external variables
					// within. We can't tell from here, so it's safest to wrap
					// it in a SyncTask to ensure that edits to the method body do
					// not break the DriverBody.
					if (!hasEditPermission(permissions)) {
						driver.execute(notifyPermissionsError);
					} else {
						String userInput = driver.execute(promptUserForNewValue);
						Status storeStatus = driver.execute(updateStoredValue, userInput);
						if (storeStatus != Status.OK) {
							driver.execute(notifyStoreError);
						}
					}
				}
			}
		});
```

Never use try/catch around AsyncTask/SyncTask executions within the JasyncDriver body
-------------------

Never use try/catch blocks to around the execution of AsyncTask/SyncTask. Instead, do any exception handling within the body of the AsyncTask/SyncTask. jasync-driver uses exceptions (Error)
to interrupt execution when waiting for a response from an asynchronus action, so they need to be able to leak
out of the DriverBody.

Here is an example of what not to do:

```java
		final JasyncDriver driver = new JasyncDriver();
		driver.execute(new DriverBody() {
			public void run() {
				// ERROR: Do not use try/catch blocks within the DriverBody.
				// Instead, incorporate the try/catch logic into the body of one or
				// more AsyncTask/SyncTask.
				try {
					driver.execute(readUserPermissions, user);
				} catch (Exception e) {
					driver.execute(notifyUserOfReadError);
				}
			}
		});
```

Here's a fixed version of that code, which includes the exception handling inside of the relevant AsyncTask
(see comments):

```java
/* ===== All actions wrapped in AsyncTask/SyncTask ===== */ 

final AtomicBoolean lastRequestFailed = new AtomicBoolean(false);

final AsyncTask<User,Permissions> readUserPermissions = new AsyncTask<User,Permissions>() {
	public void run(final User user, final ResultHandler<Permissions> resultHandler) {
		webServer.readUserPermissions(user, new ReturnCallback<Permissions> () {
			public void handleResult(Permissions result) {
				// Exception handling has been moved inside of this AsyncTask
				try {
					resultHandler.reportComplete(result);
				} catch (Exception e) {
					// The exceptional result is stored in an external variable.
					// That is fine because we're using AsyncTask/SyntTasks
					// to access the variable.
					lastRequestFailed.set(true);							
				}
			}
		});
	}
};

final SyncTask<Void,Void> notifyUserOfReadError = new SyncTask<Void,Void>() {
	public Void run(Void arg) {
		userInterface.showError("Failed to read from server");
		return null;
	}
};

final SyncTask<Void,Boolean> getLastRequestFailed = new SyncTask<Void,Boolean>() {
	public Boolean run(Void arg) {
		return lastRequestFailed.get();
	}
};

/* ===== The main driver logic ===== */ 

final JasyncDriver driver = new JasyncDriver();
driver.execute(new DriverBody() {
	public void run() {
		// NOTE: Now now exception handling here,
		// but instead it is inside of readUserPermissions
		driver.execute(readUserPermissions, user);
		if (driver.execute(getLastRequestFailed)) {
			driver.execute(notifyUserOfReadError);
		}
	}
});
```