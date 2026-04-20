local plr = game.Players.LocalPlayer
local char = plr.Character or plr.CharacterAdded:Wait()
local hum = char:WaitForChild("Humanoid")
local root = char:WaitForChild("HumanoidRootPart")

-- 1. HIZLI KOŞMA
hum.WalkSpeed = 100

-- 2. YÜKSEK ZIPLAMA
hum.JumpPower = 100

-- 3. BASİT UÇMA (E tuşu ile açılır/kapanır)
local flying = false
local speed = 50
local bv = Instance.new("BodyVelocity")
local bg = Instance.new("BodyGyro")

game:GetService("UserInputService").InputBegan:Connect(function(input, gpe)
    if gpe then return end
    if input.KeyCode == Enum.KeyCode.E then
        flying = not flying
        if flying then
            bv.Parent = root
            bg.Parent = root
            bv.MaxForce = Vector3.new(9e9, 9e9, 9e9)
            bg.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
            while flying do
                bv.Velocity = game.Workspace.CurrentCamera.CFrame.LookVector * speed
                bg.CFrame = game.Workspace.CurrentCamera.CFrame
                task.wait()
            end
        else
            bv.Parent = nil
            bg.Parent = nil
        end
    end
end)

-- 4. FAKE PREMIUM (Görsel Simge/Kilit Açma Denemesi)
pcall(function()
    if plr:FindFirstChild("Backpack") then
        local pass = Instance.new("BoolValue", plr)
        pass.Name = "Premium"
        pass.Value = true
    end
end)

-- 5. TROLL (Etraftaki objeleri titretme/itme - Local)
for _, v in pairs(game.Workspace:GetChildren()) do
    if v:IsA("BasePart") and not v.Anchored then
        v.Velocity = Vector3.new(0, 50, 0)
    end
end

print("Script Aktif: Hız aktif, Uçma için 'E' basın.")
