# Basic usage

Let's say you want to create a requests flow like this:

1. Get app configs.
2. Get a home page data and b. navigation menu data at the same time
3. Update the UI with responses of step 2.

The first step is to create the individual functions that retrieve the data: 
```java
private void getAppConfigs(final RequestSession session) {
    //assume that configManager is an existing callback based API for fetching config data.
    configManager.getAppConfig(new Callback<Config> {
        public void onSuccess(Config config) {
            if (config == null) {
                session.fail("no config");
            } else {
                session.done(config);
            }
        }
        public void onFailure(Error error) {
            session.fail(error);
        }
    }
}
private void getNavigation(Config config, final RequestSession session) {
    //assume that contentManager is an existing callback based API for fetching content data.
    contentManager.getNavigation(config, new Callback<NavigationData> {
        public void onSuccess(NavigationData data) {
            if (data == null) {
                session.fail("no navigation");
            } else {
                session.done(data);
            }
        }
        public void onFailure(Error error) {
            session.fail(error);
        }
    }
}
private void getHomeData(Config config, final RequestSession session) {
    //assume that contentManager is an existing callback based API for fetching content data.
    contentManager.getHomeData(config, new Callback<HomeData> {
        public void onSuccess(HomeData data) {
            if (data == null) {
                session.fail("no home data");
            } else {
                session.done(data);
            }
        }
        public void onFailure(Error error) {
            session.fail(error);
        }
    }
}
```
The second step is to create a Reqs object:
```java
Reqs reqs = Reqs.create();
```
Then add the request to get the app config:
```java
reqs.then(new Request() {
    @Override
    public void onCall(RequestSession session) {
        getAppConfigs(session);
    }
});
```
Then add 2 requests to get home data and navigation data which will be executed in parallel and after the request to get app config responsed:
```java
reqs.then(new Request() {
    @Override
    public void onCall(RequestSession session) {
        Config config = session.getLastStepData(Config.class); 
        //getLastStepData can return the response in last step which match the class param.
        getHomeData(config, session);
    }
}, new Request() {
    @Override
    public void onCall(RequestSession session) {
        Config config = session.getLastStepData(Config.class);
        getNavigation(config, session);
    }
});
```
define what to do when the requests flow is done:
```java
reqs.done(new Reqs.OnDoneListener() {
        @Override
        public void onSuccess(Reqs reqs, List<Response> responses) {
            HomeData homeData = reqs.getLastStepData(HomeData.class);
            NavigationData navigationData = reqs.getLastStepData(NavigationData.class);
            showHomePage(navigationData, homeData);
        }

        @Override
        public void onFailure(Response failedResponse) {
            showError(failedResponse.getData(Error.class));
        }
    });
```
the last step is start the requests flow:
```java
reqs.start();
```
As you may have guessed(known), the above steps can be chained in one statement.
```java
Reqs reqs = Reqs.create().then(new Request() {
    @Override
    public void onCall(RequestSession session) {
        getAppConfigs(session);
    }
}).then(new Request() {
    @Override
    public void onCall(RequestSession session) {
        Config config = session.getLastStepData(Config.class);
        //getLastStepData can return the response in last step which match the class param.
        getHomeData(config, session);
    }
}, new Request() {
    @Override
    public void onCall(RequestSession session) {
        Config config = session.getLastStepData(Config.class);
        //getLastStepData can return the response in last step which match the class param.
        getNavigation(config, session);
    }
}).done(new Reqs.OnDoneListener() {
        @Override
        public void onSuccess(Reqs reqs, List<Response> responses) {
            HomeData homeData = reqs.getLastStepData(HomeData.class);
            NavigationData navigationData = reqs.getLastStepData(NavigationData.class);
            showHomePage(navigationData, homeData);
        }

        @Override
        public void onFailure(Response failedResponse) {
            showError(failedResponse.getData(Error.class));
        }
    });
```
Don't forget to call start():
```java
reqs.start();
```
