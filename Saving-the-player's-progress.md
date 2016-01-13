`GamifiveSDK` allows you to save and load a JavaScript object in order to keep track of the player's progress.

At the moment, localStorage is used for this purpose, but in the next version of the SDK this data will be saved via our API, so the player will be able to retrieve his progress cross-device.

We will refer to the first case with the term "local" and to the second case with "remote".

# Local save & load

Saving the data locally is a synchronous operation so all you have to do is

1. define an object which holds the player's data

`// the structure of this object is just an example`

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

2. save the object 
`GamifiveSDK.saveUserData(playerProgress); `

3. retrieve it synchronously
`var myProgress = GamifiveSDK.loadUserData(); `


# Remote save & load - NOT IMPLEMENTED YET