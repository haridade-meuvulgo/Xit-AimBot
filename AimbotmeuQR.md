--[[
Aimbot Script: botão "Ativar Aimbot" sem borda, quadrado do slider levemente mais para baixo.
Painel só arrasta pelo cabeçalho "Qr HUB".
]]

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local localPlayer = Players.LocalPlayer
local camera = workspace.CurrentCamera

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "QrHub"
screenGui.Parent = localPlayer:WaitForChild("PlayerGui")

local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Parent = screenGui
mainFrame.Size = UDim2.new(0, 248, 0, 220)
mainFrame.Position = UDim2.new(0.5, -124, 0.2, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(0, 191, 255)
mainFrame.BorderSizePixel = 0
mainFrame.Active = true

-- Cabeçalho lilás (área de drag)
local header = Instance.new("Frame", mainFrame)
header.Size = UDim2.new(1, 0, 0, 32)
header.Position = UDim2.new(0,0,0,0)
header.BackgroundColor3 = Color3.fromRGB(129,156,255)
header.BorderSizePixel = 0
header.Active = true

local title = Instance.new("TextLabel", header)
title.Text = "Qr HUB"
title.Size = UDim2.new(1, 0, 1, 0)
title.BackgroundTransparency = 1
title.TextColor3 = Color3.fromRGB(255,255,255)
title.Font = Enum.Font.SourceSansBold
title.TextScaled = true
title.TextStrokeTransparency = 0.6
title.TextYAlignment = Enum.TextYAlignment.Center

-- Arrastar só pelo cabeçalho
local dragging, dragStart, startPos
header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = mainFrame.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)
header.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStart
        mainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

-- Botão AIMBOT grande e centralizado, mais para baixo, sem borda
local aimbotButton = Instance.new("TextButton", mainFrame)
aimbotButton.Text = "Ativar Aimbot"
aimbotButton.Size = UDim2.new(0.92, 0, 0, 38)
aimbotButton.Position = UDim2.new(0.04, 0, 0, 70)
aimbotButton.BackgroundColor3 = Color3.fromRGB(0, 166, 255)
aimbotButton.BorderSizePixel = 0          -- <<< SEM BORDA
aimbotButton.AutoButtonColor = true
aimbotButton.TextColor3 = Color3.fromRGB(255,255,255)
aimbotButton.Font = Enum.Font.SourceSansBold
aimbotButton.TextScaled = true
aimbotButton.TextStrokeTransparency = 0.1

local aimbotEnabled = false

-- Círculo do aimbot (Drawing API)
local circleRadius = 120
local circle = Drawing.new("Circle")
circle.Visible = false
circle.Transparency = 1
circle.Color = Color3.fromRGB(0, 168, 255)
circle.Thickness = 2
circle.NumSides = 50
circle.Filled = false
circle.Radius = circleRadius
circle.Position = Vector2.new(camera.ViewportSize.X/2, camera.ViewportSize.Y/2)

aimbotButton.MouseButton1Click:Connect(function()
    aimbotEnabled = not aimbotEnabled
    aimbotButton.Text = aimbotEnabled and "Desativar Aimbot" or "Ativar Aimbot"
    circle.Visible = aimbotEnabled
end)

-- SLIDER - mais para baixo no painel
local sliderFrame = Instance.new("Frame", mainFrame)
sliderFrame.Size = UDim2.new(0.92, 0, 0, 20)
sliderFrame.Position = UDim2.new(0.04, 0, 0, 145)
sliderFrame.BackgroundTransparency = 1

local sliderBar = Instance.new("Frame", sliderFrame)
sliderBar.Size = UDim2.new(1, 0, 0, 8)
sliderBar.Position = UDim2.new(0, 0, 0.5, -4)
sliderBar.BackgroundColor3 = Color3.fromRGB(129,156,255)
sliderBar.BorderSizePixel = 0

local knobWidth = 26
local knobHeight = 22
local knobVerticalOffset = 10 -- levemente mais para baixo

local sliderKnob = Instance.new("Frame", sliderFrame)
sliderKnob.Size = UDim2.new(0, knobWidth, 0, knobHeight)
sliderKnob.Position = UDim2.new(0.5, -knobWidth/2, 0.5, -knobHeight/2 + knobVerticalOffset)
sliderKnob.BackgroundColor3 = Color3.fromRGB(134, 210, 255)
sliderKnob.BackgroundTransparency = 0.25
sliderKnob.BorderSizePixel = 0
sliderKnob.AnchorPoint = Vector2.new(0,0.5)
sliderKnob.Active = true

local sliderDragging = false

-- Slider Range
local minRadius, maxRadius = 60, 220

-- Função para atualizar círculo conforme slider
local function setSlider(posX)
    posX = math.clamp(posX, 0, sliderFrame.AbsoluteSize.X - knobWidth)
    sliderKnob.Position = UDim2.new(0, posX, 0.5, -knobHeight/2 + knobVerticalOffset)
    local percent = posX / (sliderFrame.AbsoluteSize.X - knobWidth)
    circleRadius = math.floor(minRadius + (maxRadius-minRadius)*percent)
    circle.Radius = circleRadius
end

sliderKnob.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        sliderDragging = true
    end
end)

sliderKnob.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        sliderDragging = false
    end
end)

sliderFrame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        sliderDragging = true
        local rel = input.Position.X - sliderFrame.AbsolutePosition.X
        setSlider(rel)
    end
end)

sliderFrame.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        sliderDragging = false
    end
end)

RunService.RenderStepped:Connect(function()
    if sliderDragging then
        local mouse = UserInputService:GetMouseLocation()
        local rel = mouse.X - sliderFrame.AbsolutePosition.X
        setSlider(rel)
    end
    circle.Position = Vector2.new(camera.ViewportSize.X/2, camera.ViewportSize.Y/2)
    circle.Visible = aimbotEnabled
end)

-- Aimbot Logic
local function getClosestToCircle()
    local closestPlayer = nil
    local closestDist = circleRadius
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= localPlayer and player.Character and player.Character:FindFirstChild("Head") then
            local head = player.Character.Head
            local headPos, onScreen = camera:WorldToViewportPoint(head.Position)
            if onScreen then
                local dist = (Vector2.new(headPos.X, headPos.Y) - circle.Position).Magnitude
                if dist <= circleRadius and dist < closestDist then
                    closestDist = dist
                    closestPlayer = player
                end
            end
        end
    end
    return closestPlayer
end

UserInputService.InputBegan:Connect(function(input, processed)
    if processed or input.UserInputType ~= Enum.UserInputType.MouseButton1 then return end
    if aimbotEnabled and not sliderDragging then
        local target = getClosestToCircle()
        if target and target.Character and target.Character:FindFirstChild("Head") then
            local head = target.Character.Head
            camera.CFrame = CFrame.new(camera.CFrame.Position, head.Position)
            -- Chame o método de tiro do seu jogo aqui, se necessário
        end
    end
end)

localPlayer.OnTeleport:Connect(function()
    circle:Remove()
end)
