Decision point D1. How do you get server time and keep it correct while offline and after an app restart?
Answer D1: Using SystemClock.elapsedRealtime() to get current server time 
currentServerTime = savedServerTime +(current elapsedRealtime +150 - saved elapsedRealTime)

Decision point D5. The catalog changes on the server while 3 orders are still unsynced: which prices are sent and printed?
Answer D5: When orders are created, the price is cached locally, and that cached price is sent and printed through, still unsynced.
Decision point D6. Your Room schema and JSON shapes. No sample is given; design them yourself.

Checkpoint C3. The POST reaches the server, but the app is killed before it reads the response. Walk through what happens on the next launch, step by step.
Answer C3: When POST reaches the server  it completes its own task and saves Idempotency-Key.
And Client(app) side first saves the post request information locally with  Idempotency-Key before any post request.
When the app relaunches then the WorkManager check  POST is successfully completed or pending . If it gets pending then retry to send  that post again  with the same Idempotency-Key.
And finally post again and  get successfully completed message for that same POST and Synced
And the server also has to use the Idempotency-Key mechanism.
