local Players = game:GetService("Players")
local TeleportService = game:GetService("TeleportService")
local LocalPlayer = Players.LocalPlayer

-- Dán link Raw GitHub/Pastebin của script này vào đây nếu muốn tự chạy lại sau khi Rejoin
local SCRIPT_URL = ""
local queueTp = (syn and syn.queue_on_teleport) or queue_on_teleport or (fluxus and fluxus.queue_on_teleport)

if game.CoreGui:FindFirstChild("AutoRejoinSameServer") then
    game.CoreGui.AutoRejoinSameServer:Destroy()
end

-- Giao diện 1 nút nhỏ gọn
local gui = Instance.new("ScreenGui", game.CoreGui)
gui.Name = "AutoRejoinSameServer"
gui.ResetOnSpawn = false

local btn = Instance.new("TextButton", gui)
btn.Size = UDim2.new(0, 210, 0, 38)
btn.Position = UDim2.new(0.5, -105, 0.1, 0)
btn.BackgroundColor3 = Color3.fromRGB(35, 48, 42)
btn.Text = "Auto Rejoin Khi Chết: BẬT"
btn.TextColor3 = Color3.fromRGB(100, 255, 130)
btn.TextSize = 12
btn.Font = Enum.Font.GothamBold
btn.Active = true
btn.Draggable = true
Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 8)

local isActive = true
local isRejoining = false

btn.MouseButton1Click:Connect(function()
    isActive = not isActive
    btn.Text = isActive and "Auto Rejoin Khi Chết: BẬT" or "Auto Rejoin Khi Chết: TẮT"
    btn.TextColor3 = isActive and Color3.fromRGB(100, 255, 130) or Color3.fromRGB(255, 100, 100)
end)

-- Hàm kết nối lại đúng phòng hiện tại
local function triggerRejoin()
    if not isActive or isRejoining then return end
    isRejoining = true
    btn.Text = "Đang vào lại đúng server..."
    
    if queueTp and SCRIPT_URL ~= "" then
        pcall(function()
            queueTp('loadstring(game:HttpGet("' .. SCRIPT_URL .. '"))()')
        end)
    end
    
    task.wait(0.3)
    TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, LocalPlayer)
end

-- Theo dõi nhân vật hiện tại và nhân vật mỗi lần hồi sinh
local function watchCharacter(char)
    if not char then return end
    local hum = char:WaitForChild("Humanoid", 10)
    if hum then
        hum.Died:Connect(triggerRejoin)
        hum.HealthChanged:Connect(function(hp)
            if hp <= 0 then triggerRejoin() end
        end)
    end
end

if LocalPlayer.Character then watchCharacter(LocalPlayer.Character) end
LocalPlayer.CharacterAdded:Connect(watchCharacter)

