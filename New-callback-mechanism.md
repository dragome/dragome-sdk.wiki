``` java
	AsyncServiceExecutor<PersonService> asyncServiceExecutor= ServiceFactory.createAsyncService(PersonService.class);
	asyncServiceExecutor.executeAsync(asyncServiceExecutor.getService().getPersons(), new AsyncCallback<List<Person>>()
	{
		public void onError()
		{
		}

		public void onSuccess(List<Person> result)
		{
			System.out.println(result);
		}
	});
```