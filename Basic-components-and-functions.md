### Reqs
*Reqs* describe a requests flow. The requests calls (wrapped in *Request*) of the different steps in the flow are stored in this object. This object has states and it also stores the responses data (wrapped in *Response*).

##### Creating a Reqs instance
A *Reqs* instance can be created with *Reqs.create* or copied with *Reqs.createWithReqs*. 
##### Adding new Requests
New requests will be added to the *Reqs* object by calling these functions:

* *reqs.then(Request... requests)*
* *reqs.then(List<Request> requests)*
* *reqs.thenReqs(final Reqs reqs)*
* *reqs.thenReqs(final Reqs reqs, boolean pausable)*
* *reqs.switchRequests(OnSwitchListener... onSwitchListeners)*

##### Life-cycle
* Idle - this is the initial state of a *Reqs* object. A *Reqs* cannot go back this state after calling *start()*. (which means a flow cannot be reset to its initial state)
* Requesting - The state after calling *start()* or after calling *resume()* when the *Reqs* object is in *Paused* state.
* Paused - The after calling *pause* when the state is *Requesting*
* Completed - the state when the flow is completed.
* Cancelled - the state when the flow is cancelled.

By calling *reqs.resume()*, *reqs.pause()* and *reqs.cancel()* in the respective *Activity* or *Fragment* life-cycle callback functions (e.g. onResume, onPause in an Activity), the flow can be paused, resumed or stopped depending on the state of the *Activity*. This can resolve some issues that happen when the request responded but the *Activity* is not visible, especially in dealing with *Fragment*.

### Request
By creating a new *Request* instance and implementing *Request.onCall*, a request call action can be defined. The instances of this class are immutable so a request object can be reused in different steps in a request flow.  
*Request.onNext* and *Request.onFailure* can be overrided optionally to define what to do when a request call succeeded or failed.
##### *request.retry(int maxRetryCount)*
A new request object that will retry maximum *maxRetryCount* times will be created by calling this function on an existing *Request* object.
##### *AsyncRequest*
Similar to the AsyncTask provided by Android sdk, this is a sub-class of *Request* that can do works in background thread and post result to main thread when finished.
##### *ForEachRequest*
By using this class, you can execute multiple request that do the same work but with different parameter in a list.
##### *SwitchRequest*
This is a sub-class of *Request* that can execute different *Request* depending on the current situation. For example, it can be used to describe a logic like this: *If user is signed in then do a request to get an authorized session else do a request to get a guest session.*
##### *ReqsRequest*
This is a sub-class of *Request*. A *ReqsRequest* object can be used to wrap a Reqs request flow. Everytime ReqsRequest.onCall is executed, a new *Reqs* instance is created and *reqs.start* is called on the new *Reqs* instance. *ReqsRequest* can be used to describe more complex requests flow and reuse existing *Reqs* requests flow.


### RequestSession
A *RequestSession* instance represents an individual execution of a requeset. It is also used to pass the response data to the *Reqs* instance which is executing the request.
##### *requestSession.done(Object data)*
Call this to pass the successful response data. A *Response** object to created to wrap the response data.
##### *requestSession.fail(Object data)*
Call this to pass the error response data. If the request has no maximum retry count set, the request flow will be interrupt and its parent *Reqs* will execute *Reqs.OnDoneListener.onFailure*. If the request has maximum retry set then *Request.onCall* will be executed again to get the successful response for the number of times defined in *request.retry(int maxRetryCount)*.  A *Response** object to created to wrap the response data.
##### *requestSession.retry(Object data)*
This is similar to *requestSession.fail(Object data)* except that it can force a retry when a maximum retry count is not set.
##### *requestSession.failNoRetry(Object data)*
Similar to *requestSession.fail(Object data)* except that calling this can interrupt the request session immediately so that no more retry will be done.

### Response
A *Response* instance is created to wrap a response data.
##### *response.getData*
Call this function to get back the actual response data passed from a *RequestSession* object.