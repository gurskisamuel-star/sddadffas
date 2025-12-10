local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui")
local RunService = game:GetService("RunService")

-- GUI principal
local gui = Instance.new("ScreenGui")
gui.Name = "ShooterDeltaGUI"
gui.Parent = CoreGui

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 340, 0, 170)
frame.Position = UDim2.new(0.5, -170, 0.2, 0)
frame.BackgroundColor3 = Color3.fromRGB(40, 44, 70)
frame.BorderSizePixel = 0
frame.Active = true
frame.Draggable = true
frame.Parent = gui

local corner = Instance.new("UICorner") corner.CornerRadius = UDim.new(0, 13) corner.Parent = frame

-- Barra superior
local top = Instance.new("Frame")
top.Size = UDim2.new(1, 0, 0, 35)
top.BackgroundColor3 = Color3.fromRGB(30, 34, 60)
top.BorderSizePixel = 0
top.Parent = frame

local topCorner = Instance.new("UICorner") topCorner.CornerRadius = UDim.new(0, 13) topCorner.Parent = top

-- Título
local title = Instance.new("TextLabel")
title.Text = "ShooterDelta | Humanoides Vermelhos"
title.Font = Enum.Font.GothamBold
title.TextSize = 18
title.TextColor3 = Color3.fromRGB(188,0,0)
title.BackgroundTransparency = 1
title.Size = UDim2.new(1, -45, 1, 0)
title.Position = UDim2.new(0, 12, 0,
