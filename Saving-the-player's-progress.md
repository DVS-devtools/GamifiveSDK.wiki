`GamifiveSDK` allows you to save and load a JavaScript object in order to keep track of the player's progress.

These objects are saved via an API to our backend, so you can save and retrieve the player's progress cross-browser or even cross-device.


`// define an object which holds the player's data`

`var playerProgress = { `
    `level1: { `
        `unlocked: true, `
        `stars: 3`
    `}, `
    `level2: {`
        `unlocked: false, `
        `stars: 0`
    `} `
`};`

`// save the object`

`GamifiveSDK.saveUserData(playerProgress); `

`// retrieve it synchronously`

`var myProgress = GamifiveSDK.loadUserData();`

**WARNING: if you use GamifiveSDK.loadUserData like a synchronous function, a cached value will be returned. **

If you want to have a "fresh" value from the API, you must call it like an asynchronous function, passing a callback that takes as input parameter the value returned by the API:

`var myProgress = GamifiveSDK.loadUserData(function(data){ `
`myProgress = data; // here is the "fresh" value from the API`
`});`

Please note that our API won't be available in debug mode, so the asynchronous call with the callback won't be testable in debug mode.