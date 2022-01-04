# Info
* Welcome to the documentation for the Retail Tycoon API
* This is primarily used to make scripts for Retail Tycoon, you can find an example script [here](https://github.com/BigBoyKlem/RetailTycoonAPI/blob/main/example.lua).

```lua
<void> LoadFromSlot(<int> slotNumber)
```
Loads the player's store from `slotNumber`.
```lua
<void> SaveToSlot(<int> slotNumber)
```
Saves the player's store to `slotNumber`.
```lua
<void> DeleteSlot(<int> slotNumber)
```
Deletes the player's save from `slotNumber`.
```lua
<void> ChangeTycoonName(<string> tycoonName)
```
Sets the player's tycoon name to `tycoonName`.
```lua
<void> OpenTycoon(<void>)
```
Opens the player's tycoon.
```lua
<void> CloseTycoon(<void>)
```
Closes the player's tycoon.
```lua
<void> SetWorkerAmount( <WorkerType> workerType, <int> workerAmount )
```
Sets the amount of workers for `workerType` to `workerAmount`.
```lua
<void> UpgradeSign( <int> upgradeLevel )
```
Upgrades the players sign to `upgradeLevel`.
```lua
<void> UpgradeParkingLot( <int> upgradeLevel )
```
Upgrades the players parking lot to `upgradeLevel`.
```lua
<void> ChangeStoreColor( <Color3> storeColor )
```
Sets the stores color to `storeColor`
```lua
<bool> GetStoreOpened( <void> )
```
Returns a boolean depending if the player's store is open.
```lua
<void> RestockStore( <void> )
```
Restocks all shelves, freezers, etc in the player's store.
```lua
<void> CatchRobber( <void> )
```
Catches any robber that is inside of the player's store.
```lua
<void> ClearStore( <void> )
```
Sells all furniture, bulldozes all floors, walls and ceilings.
```

# Types
```lua
<int> WorkerType
```