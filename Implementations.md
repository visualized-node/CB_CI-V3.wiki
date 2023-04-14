# Welcome to the Implementations tab! 🧪

The Implementations tab teaches you how to implement the module in your backend, handle different things regarding the module, etc...

## 1. Base Implementation
First of all, require the module in a Script inside ServerScriptService, and make sure CB_CI is inside the Script:

```lua
   local CommandHandler = require(script:WaitForChild("CB_CI"))
```

Now once you have required the module, connect to the PlayerAdded event retrieving the Player and then connecting to the Player's Chatted event:

```lua
local CommandHandler = require(script:WaitForChild("CB_CI"))

game.Players.PlayerAdded:Connect(function(Player)
   Player.Chatted:Connect(function(Message)

  end)
end)
```

Then, use the module's **FastParse** method providing Player and Message as arguments of the method:

```lua
local CommandHandler = require(script:WaitForChild("CB_CI"))

game.Players.PlayerAdded:Connect(function(Player)
   Player.Chatted:Connect(function(Message)
     CommandHandler.FastParse(Player, Message)
  end)
end)
```

And voilà, you got yourself working essential commands, you can now pass to the next step! 🤗