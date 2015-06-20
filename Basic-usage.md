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
private void getNavigation(final RequestSession session) {
    //assume that contentManager is an existing callback based API for fetching content data.
    contentManager.getNavigation(new Callback<NavigationData> {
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
private void getHomeData(final RequestSession session) {
    //assume that contentManager is an existing callback based API for fetching content data.
    contentManager.getHomeData(new Callback<HomeData> {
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
