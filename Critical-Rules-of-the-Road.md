Two Rules to Never Violate
--------------------

* [Wrap all reads/writes of non-local data in AsyncTasks/SyncTasks](#wrap-all-readswrites-of-non-local-data-in-asynctaskssynctasks)
* [In general, don't use try/catch in the AsyncDriver body](#never-use-trycatch-around-asynctasksynctask-executions-within-the-jasyncdriver-body)

Wrap all reads/writes of non-local data in AsyncTasks/SyncTasks
-------------------

Here is an example of what not to do (see comments):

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

jasync-driver can only function properly if all access to variables outside of the **method scope** is wrapped by AsyncTask/SyncTask and executed by driver.execute(Task).

Never use try/catch around AsyncTask/SyncTask executions within the JasyncDriver body
-------------------

Never use try/catch blocks to capture exceptions escaping from AsyncTask/SyncTask. jasync-driver uses exceptions (Error)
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

Here's a fixed version of that code, which shows the exception handling inside of the AsyncTask
(see comments):

```java
	WebServer webServer;
	UserInterface userInterface;
	User user;
	
	public void onUserClick() {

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
	}
```