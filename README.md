local Rayfield = loadstring(game:HttpGet('https://sirius.menu'))()

local player = game.Players.LocalPlayer

local function getCharacter()
    return player.Character or player.CharacterAdded:Wait()
end

local Window = Rayfield:CreateWindow({
   Name = "Patata HUB",
   LoadingTitle = "Yükleniyor...",
   LoadingSubtitle = "by You",
   ConfigurationSaving = {Enabled = false}
})

local MainTab = Window:CreateTab("Ana Özellikler", 4483362458)

-- SPEED
MainTab:CreateSlider({
   Name = "Hız",
   Range = {16, 200},
   Increment = 1,
   CurrentValue = 16,
   Callback = function(Value)
       local char = getCharacter()
       local hum = char:FindFirstChildOfClass("Humanoid")
       if hum then
           hum.WalkSpeed = Value
       end
   end,
})

-- FLY (DÜZELTİLMİŞ)
local flying = false
local bv

MainTab:CreateButton({
   Name = "Fly Aç/Kapat",
   Callback = function()
       flying = not flying
       local char = getCharacter()
       local root = char:WaitForChild("HumanoidRootPart")

       if flying then
           bv = Instance.new("BodyVelocity")
           bv.MaxForce = Vector3.new(1e5,1e5,1e5)
           bv.Velocity = Vector3.zero
           bv.Parent = root

           task.spawn(function()
               while flying and bv do
                   bv.Velocity = workspace.CurrentCamera.CFrame.LookVector * 80
                   task.wait()
               end
           end)
       else
           if bv then
               bv:Destroy()
               bv = nil
           end
       end
   end,
})

-- PREMIUM (SADECE LOCAL GÖRSEL)
MainTab:CreateButton({
   Name = "Fake Premium",
   Callback = function()
       player:SetAttribute("Premium", true)
       Rayfield:Notify({
           Title = "Bilgi",
           Content = "Bu sadece local efekt!",
           Duration = 5
       })
   end,
})

-- MUSIC
MainTab:CreateInput({
   Name = "Müzik ID",
   PlaceholderText = "ID gir",
   RemoveTextAfterFocusLost = false,
   Callback = function(Text)
       local rs = game:GetService("ReplicatedStorage")
       if rs:FindFirstChild("RemoteEvents") then
           local event = rs.RemoteEvents:FindFirstChild("MusicEvent")
           if event then
               event:FireServer("PlaySong", Text)
           end
       end
   end,
})

Rayfield:Notify({
   Title = "Hazır",
   Content = "Script çalışıyor!",
   Duration = 5
})
