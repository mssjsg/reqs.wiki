To create more complex requests flow, you can use *ReqsRequest* and *SwitchRequest*

By using *ReqsRequest*, you can wrap an existing request flow *Reqs* object. Therefore, you can easily link serveral existing requests flow together. Reqs.thenReqs is the convenient method for creating *ReqsRequest* instance.

e.g.
```java
Reqs signInReqs = Reqs.create(new Request() {
        @Override
        public void onCall(RequestSession session) {
            doRequest("initializing", session);
        }
    }, new Request() {
        @Override
        public void onCall(RequestSession session) {

            doRequest("signin...", session);
        }
    });

Reqs loadDataReqs = Reqs.create(new Request() {
        @Override
        public void onCall(RequestSession session) {
            doRequest("load data", session);
        }
    });

Reqs reqs =  Reqs.create().then(new ReqsRequest(signInReqs)).then(new ReqsRequest(loadDataReqs));
```
or
```java
Reqs reqs =  Reqs.create().thenReqs(signInReqs)).thenReqs(loadDataReqs);
```
By default the Reqs held in a *ReqsRequest* will be paused when the main Reqs is paused but you can disable this by setting the pausable parameter:
```java
new ReqsRequest(reqs, false) //pausable is false
```

By using SwitchRequest, you can generate a new Request object at runtime, you can do different requests in a step depending on what data responded in last step or any variables at the moment the request is called.

e.g.
```java
Reqs.create().then(new Request() {
        @Override
        public void onCall(RequestSession requestSession) {
        	
        	//.... do something

            requestSession.done(true); //pass true to next step
        }
    }).switchRequests(new Reqs.OnSwitchListener() {
        @Override
        public Request onSwitch(Reqs reqs) {

            boolean happy = reqs.getLastStepData(Boolean.class);

            if (happy) {
                return new Request() {
                    @Override
                    public void onCall(RequestSession session) {
                        session.done(new Data("happy"));
                    }
                };
            } else {
                return new Request() {
                    @Override
                    public void onCall(RequestSession session) {
                        session.done(new Data("sad"));
                    }
                };
            }

        }
    }
```