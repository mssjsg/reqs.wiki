*Reqs* and *RequestSession* provides methods to retrieve result data from the previous responded requests.

####RequestSession
```java
<T> T getLastStepData(Class<T> c)
```
You can get the data object in class c responded in the last step.
```java
<T> List<T> getLastStepDataList(Class<T> c)
```
You can get the list of the data objects in class c responded in the last step.

e.g.
```java
Reqs.create(new Request() {
        @Override
        public void onCall(final RequestSession requestSession) {  //Step1a
            doRequest("Request A", new Callback<Data> {
            	public void execute(Data responseData) {
					requestSession.done(responseData);
            	}
            }
            });
        }
    }, new Request() {
        @Override
        public void onCall(final RequestSession requestSession) {  //Step1b
            doRequest("Request A", new Callback<Data> {
            	public void execute(Data responseData) {
					requestSession.done(responseData);
            	}
            }
            });
        }
    }).then(new Request() {  //Step2

        @Override
        public void onCall(RequestSession session) {
            List<Data> dataList = session.getLastStepDataList(Data.class); 
            //dataList will get the 2 Data instances responded in step 1a and 1b.
            
            doRequest("Request A", new Callback<Data> {
            	public void execute(Data responseData) {
					requestSession.done(responseData);
            	}
            }
            });
        }
    }).then(new Request() {  //Step3

        @Override
        public void onCall(RequestSession session) {
            Data data = session.getLastStepData(Data.class); //data will get the Data instance responded in step2
        }
    }).start();
```
As you can see above, there are 2 requests in the first step, getLastStepDataList is called in step 2 to try to get the list of Data instances responded in step 1 and getLastStepData is called in step 3 to get the data responded in step 2.

####Reqs
Reqs class provide similar methods to get the response data of last steps. In addition to *getLastStepData* and *getlastStepDataList*, it also provided *getAllResponses* (seldom useful), *getData* and *getDataList* for retrieving data results in previous requests. For details, please check the javadoc of these methods and the demo app.


