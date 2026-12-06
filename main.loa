local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer

-- واجهة المستخدم
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "VantaPanel"
ScreenGui.ResetOnSpawn = false
pcall(function()
    if syn and syn.protect_gui then syn.protect_gui(ScreenGui) end
    ScreenGui.Parent = game:GetService("CoreGui")
end)
if not ScreenGui.Parent then
    ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

-- زر الصورة (يفتح ويغلق)
local ToggleBtn = Instance.new("ImageButton")
ToggleBtn.Size = UDim2.new(0, 60, 0, 60)
ToggleBtn.Position = UDim2.new(0, 20, 0.5, -30)
ToggleBtn.BackgroundTransparency = 1
ToggleBtn.Image = "rbxassetid://7733745973" -- تقدر تغير الصورة
ToggleBtn.Parent = ScreenGui

-- الإطار الرئيسي (أسطوري)
local Main = Instance.new("Frame")
Main.Size = UDim2.new(0, 340, 0, 520)
Main.Position = UDim2.new(0.5, -170, 0.5, -260)
Main.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
Main.BorderSizePixel = 0
Main.Visible = false
Main.Parent = ScreenGui

local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0, 16)
UICorner.Parent = Main

local UIStroke = Instance.new("UIStroke")
UIStroke.Color = Color3.fromRGB(100, 150, 255)
UIStroke.Thickness = 2
UIStroke.Transparency = 0.2
UIStroke.Parent = Main

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 50)
Title.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
Title.Text = "VANTA ELITE"
Title.TextColor3 = Color3.fromRGB(150, 200, 255)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 22
Title.Parent = Main
local TitleCorner = Instance.new("UICorner")
TitleCorner.CornerRadius = UDim.new(0, 16)
TitleCorner.Parent = Title

local Close = Instance.new("TextButton")
Close.Size = UDim2.new(0, 35, 0, 35)
Close.Position = UDim2.new(1, -45, 0, 8)
Close.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
Close.Text = "X"
Close.TextColor3 = Color3.new(1,1,1)
Close.Font = Enum.Font.GothamBold
Close.TextSize = 16
Close.Parent = Main
local CloseCorner = Instance.new("UICorner")
CloseCorner.CornerRadius = UDim.new(0, 10)
CloseCorner.Parent = Close

local Scroll = Instance.new("ScrollingFrame")
Scroll.Size = UDim2.new(1, -20, 1, -70)
Scroll.Position = UDim2.new(0, 10, 0, 60)
Scroll.BackgroundTransparency = 1
Scroll.ScrollBarThickness = 4
Scroll.CanvasSize = UDim2.new(0, 0, 0, 0)
Scroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
Scroll.Parent = Main
local ListLayout = Instance.new("UIListLayout")
ListLayout.Padding = UDim.new(0, 8)
ListLayout.Parent = Scroll

-- أزرار
local function makeButton(text, color)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -8, 0, 45)
    btn.BackgroundColor3 = color or Color3.fromRGB(35, 35, 50)
    btn.Text = text
    btn.TextColor3 = Color3.fromRGB(240, 240, 255)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 15
    btn.Parent = Scroll
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 10)
    c.Parent = btn
    return btn
end

ToggleBtn.MouseButton1Click:Connect(function()
    Main.Visible = not Main.Visible
end)
Close.MouseButton1Click:Connect(function()
    Main.Visible = false
end)

local function getChar()
    return LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
end
local function getHRP()
    return getChar():WaitForChild("HumanoidRootPart")
end
local function getHumanoid()
    return getChar():WaitForChild("Humanoid")
end

-- ==================== الطيران ====================
local flyEnabled, flyConn, bodyVel, bodyGyro
local function startFly()
    if flyEnabled then return end
    flyEnabled = true
    local hrp = getHRP()
    bodyVel = Instance.new("BodyVelocity")
    bodyVel.MaxForce = Vector3.new(1e5,1e5,1e5)
    bodyVel.Velocity = Vector3.zero
    bodyVel.Parent = hrp
    bodyGyro = Instance.new("BodyGyro")
    bodyGyro.MaxTorque = Vector3.new(1e5,1e5,1e5)
    bodyGyro.CFrame = hrp.CFrame
    bodyGyro.Parent = hrp
    flyConn = RunService.RenderStepped:Connect(function()
        local cam = workspace.CurrentCamera
        local move = Vector3.zero
        if UserInputService:IsKeyDown(Enum.KeyCode.W) then move += cam.CFrame.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.S) then move -= cam.CFrame.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.A) then move -= cam.CFrame.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.D) then move += cam.CFrame.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then move += Vector3.new(0,1,0) end
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then move -= Vector3.new(0,1,0) end
        bodyVel.Velocity = move * 50
        bodyGyro.CFrame = cam.CFrame
    end)
end
local function stopFly()
    flyEnabled = false
    if flyConn then flyConn:Disconnect() end
    if bodyVel then bodyVel:Destroy() end
    if bodyGyro then bodyGyro:Destroy() end
end
makeButton("الطيران: إيقاف", Color3.fromRGB(70,70,90)).MouseButton1Click:Connect(function(btn)
    if flyEnabled then stopFly() btn.Text="الطيران: إيقاف" btn.BackgroundColor3=Color3.fromRGB(70,70,90)
    else startFly() btn.Text="الطيران: تشغيل" btn.BackgroundColor3=Color3.fromRGB(50,150,90) end
end)

-- ==================== السرعة (1-150) ====================
local speedValue = 16
local sFrame = Instance.new("Frame")
sFrame.Size = UDim2.new(1,-8,0,60)
sFrame.BackgroundTransparency = 1
sFrame.Parent = Scroll
local sLabel = Instance.new("TextLabel")
sLabel.Size = UDim2.new(1,0,0,20)
sLabel.BackgroundTransparency = 1
sLabel.Text = "السرعة: 16"
sLabel.TextColor3 = Color3.fromRGB(200,200,210)
sLabel.Font = Enum.Font.GothamBold
sLabel.TextSize = 14
sLabel.TextXAlignment = Enum.TextXAlignment.Right
sLabel.Parent = sFrame
local sBar = Instance.new("Frame")
sBar.Size = UDim2.new(1,0,0,10)
sBar.Position = UDim2.new(0,0,0,28)
sBar.BackgroundColor3 = Color3.fromRGB(40,40,50)
sBar.Parent = sFrame
local sBC = Instance.new("UICorner")
sBC.CornerRadius = UDim.new(0,5)
sBC.Parent = sBar
local sFill = Instance.new("Frame")
sFill.Size = UDim2.new(0.1,0,1,0)
sFill.BackgroundColor3 = Color3.fromRGB(80,160,255)
sFill.Parent = sBar
local sFC = Instance.new("UICorner")
sFC.CornerRadius = UDim.new(0,5)
sFC.Parent = sFill
local sDrag = Instance.new("TextButton")
sDrag.Size = UDim2.new(1,0,1,0)
sDrag.BackgroundTransparency = 1
sDrag.Text = ""
sDrag.Parent = sBar
local sDragging = false
local function updSpeed(input)
    local rel = math.clamp((input.Position.X - sBar.AbsolutePosition.X) / sBar.AbsoluteSize.X, 0, 1)
    speedValue = math.floor(1 + 149*rel + 0.5)
    sFill.Size = UDim2.new(rel,0,1,0)
    sLabel.Text = "السرعة: " .. speedValue
    local hum = getHumanoid()
    if hum then hum.WalkSpeed = speedValue end
end
sDrag.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 then sDragging = true updSpeed(i) end
end)
UserInputService.InputChanged:Connect(function(i)
    if sDragging and i.UserInputType == Enum.UserInputType.MouseMovement then updSpeed(i) end
end)
UserInputService.InputEnded:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 then sDragging = false end
end)

-- ==================== القفز اللانهائي ====================
local infJump, infJumpConn
makeButton("القفز اللانهائي: إيقاف", Color3.fromRGB(70,70,90)).MouseButton1Click:Connect(function(btn)
    if not infJump then
        infJump = true
        btn.Text="القفز اللانهائي: تشغيل"
        btn.BackgroundColor3=Color3.fromRGB(50,150,90)
        infJumpConn = UserInputService.JumpRequest:Connect(function()
            local hum = getHumanoid()
            if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
        end)
    else
        infJump = false
        btn.Text="القفز اللانهائي: إيقاف"
        btn.BackgroundColor3=Color3.fromRGB(70,70,90)
        if infJumpConn then infJumpConn:Disconnect() end
    end
end)

-- ==================== اختراق الجدران (Noclip) ====================
local noclip, noclipConn
makeButton("اختراق الجدران: إيقاف", Color3.fromRGB(70,70,90)).MouseButton1Click:Connect(function(btn)
    noclip = not noclip
    if noclip then
        btn.Text="اختراق الجدران: تشغيل"
        btn.BackgroundColor3=Color3.fromRGB(50,150,90)
        noclipConn = RunService.Stepped:Connect(function()
            local c = LocalPlayer.Character
            if c then
                for _,p in ipairs(c:GetDescendants()) do
                    if p:IsA("BasePart") and p.CanCollide then p.CanCollide = false end
                end
            end
        end)
    else
        btn.Text="اختراق الجدران: إيقاف"
        btn.BackgroundColor3=Color3.fromRGB(70,70,90)
        if noclipConn then noclipConn:Disconnect() end
    end
end)

-- ==================== الاختفاء ====================
local invisible
makeButton("الاختفاء: إيقاف", Color3.fromRGB(70,70,90)).MouseButton1Click:Connect(function(btn)
    invisible = not invisible
    local c = LocalPlayer.Character
    if not c then return end
    for _,p in ipairs(c:GetDescendants()) do
        if p:IsA("BasePart") then p.Transparency = invisible and 1 or 0
        elseif p:IsA("Decal") then p.Transparency = invisible and 1 or 0 end
    end
    btn.Text = invisible and "الاختفاء: تشغيل" or "الاختفاء: إيقاف"
    btn.BackgroundColor3 = invisible and Color3.fromRGB(50,150,90) or Color3.fromRGB(70,70,90)
end)

-- ==================== ESP ====================
local espEnabled = false
local espHighlights = {}
local espBillboards = {}

local function createESP(player)
    if player == LocalPlayer then return end
    local char = player.Character
    if not char then return end

    local hl = Instance.new("Highlight")
    hl.FillColor = Color3.fromRGB(255, 60, 60)
    hl.FillTransparency = 0.6
    hl.OutlineColor = Color3.fromRGB(255, 200, 200)
    hl.OutlineTransparency = 0
    hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    hl.Adornee = char
    hl.Parent = char
    espHighlights[player] = hl

    local hrp = char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Head")
    if hrp then
        local bb = Instance.new("BillboardGui")
        bb.Name = "VantaESP"
        bb.Size = UDim2.new(0, 200, 0, 50)
        bb.StudsOffset = Vector3.new(0, 3, 0)
        bb.AlwaysOnTop = true
        bb.Adornee = hrp
        bb.Parent = hrp
        local nameLbl = Instance.new("TextLabel")
        nameLbl.Size = UDim2.new(1, 0, 0.5, 0)
        nameLbl.BackgroundTransparency = 1
        nameLbl.Text = player.Name
        nameLbl.TextColor3 = Color3.fromRGB(255, 230, 230)
        nameLbl.TextStrokeTransparency = 0.3
        nameLbl.Font = Enum.Font.GothamBold
        nameLbl.TextSize = 14
        nameLbl.Parent = bb
        local distLbl = Instance.new("TextLabel")
        distLbl.Size = UDim2.new(1, 0, 0.5, 0)
        distLbl.Position = UDim2.new(0, 0, 0.5, 0)
        distLbl.BackgroundTransparency = 1
        distLbl.Text = "0m"
        distLbl.TextColor3 = Color3.fromRGB(200, 220, 255)
        distLbl.TextStrokeTransparency = 0.3
        distLbl.Font = Enum.Font.Gotham
        distLbl.TextSize = 12
        distLbl.Parent = bb
        espBillboards[player] = {gui = bb, dist = distLbl, name = nameLbl}
    end
end

local function removeESP(player)
    if espHighlights[player] then
        espHighlights[player]:Destroy()
        espHighlights[player] = nil
    end
    if espBillboards[player] then
        if espBillboards[player].gui then espBillboards[player].gui:Destroy() end
        espBillboards[player] = nil
    end
end

local espConn
local function startESP()
    if espEnabled then return end
    espEnabled = true
    for _,plr in ipairs(Players:GetPlayers()) do createESP(plr) end
    Players.PlayerAdded:Connect(function(p)
        p.CharacterAdded:Connect(function()
            task.wait(1)
            if espEnabled then createESP(p) end
        end)
    end)
    Players.PlayerRemoving:Connect(function(p) removeESP(p) end)

    espConn = RunService.RenderStepped:Connect(function()
        if not espEnabled then return end
        local myChar = LocalPlayer.Character
        local myHRP = myChar and myChar:FindFirstChild("HumanoidRootPart")
        if not myHRP then return end
        for plr, data in pairs(espBillboards) do
            local char = plr.Character
            if char then
                local hrp = char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Head")
                if hrp then
                    if data.gui.Adornee ~= hrp then
                        data.gui.Adornee = hrp
                    end
                    local dist = (hrp.Position - myHRP.Position).Magnitude
                    data.dist.Text = math.floor(dist) .. "m"
                end
                if not espHighlights[plr] or espHighlights[plr].Adornee ~= char then
                    if espHighlights[plr] then espHighlights[plr]:Destroy() end
                    local hl = Instance.new("Highlight")
                    hl.FillColor = Color3.fromRGB(255, 60, 60)
                    hl.FillTransparency = 0.6
                    hl.OutlineColor = Color3.fromRGB(255, 200, 200)
                    hl.OutlineTransparency = 0
                    hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                    hl.Adornee = char
                    hl.Parent = char
                    espHighlights[plr] = hl
                end
            end
        end
    end)
end

local function stopESP()
    espEnabled = false
    if espConn then espConn:Disconnect() end
    for plr in pairs(espHighlights) do removeESP(plr) end
    for plr in pairs(espBillboards) do removeESP(plr) end
end

makeButton("ESP: إيقاف", Color3.fromRGB(70,70,90)).MouseButton1Click:Connect(function(btn)
    if espEnabled then
        stopESP()
        btn.Text = "ESP: إيقاف"
        btn.BackgroundColor3 = Color3.fromRGB(70,70,90)
    else
        startESP()
        btn.Text = "ESP: تشغيل"
        btn.BackgroundColor3 = Color3.fromRGB(50,150,90)
    end
end)

-- سحب القائمة
local dragging, dragStart, startPos
Title.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = i.Position
        startPos = Main.Position
    end
end)
UserInputService.InputChanged:Connect(function(i)
    if dragging and i.UserInputType == Enum.UserInputType.MouseMovement then
        local d = i.Position - dragStart
        Main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
    end
end)
UserInputService.InputEnded:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end
end)
