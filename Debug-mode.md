**Debug mode** can be activated during GamifiveSDK initialization and allows the developer to test a game before it is actually uploaded to Gamifive. 

Since some of the features implemented into GamifiveSDK depend on Gamifive's environment (API, configuration, etc.), the **debug mode** provides mocks for these features in order to simulate Gamifive's environment.

So, **if you're testing GamifiveSDK outside Gamifive's environment, you must use it in debug mode** by setting debug:true during initialization (see the readme).

Of course, once the game got uploaded to Gamifive, the SDK **must not** be used in debug mode!