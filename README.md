
--[[
    SKYNET GUI V1.2
    Roblox Studio - LocalScript
    Tema: RED / BLACK
]]

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "SKYNET_GUI_V12"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local function create(class, props, parent)
    local obj = Instance.new(class)
    for k, v in pairs(props) do
        obj[k] = v
    end
    obj.Parent = parent
    return obj
end

local function corner(obj, radius)
    create("UICorner", {
        CornerRadius = UDim.new(0, radius)
    }, obj)
end

-- Janela principal
local main = create("Frame", {
    Name = "Main",
    Size = UDim2.fromOffset(430, 290),
    Position = UDim2.new(0.5, -215, 0.5, -145),
    BackgroundColor3 = Color3.fromRGB(18, 18, 18),
    BorderSizePixel = 0,
    Active = true
}, gui)
corner(main, 12)

-- Cabeçalho
local header = create("Frame", {
    Size = UDim2.new(1, 0, 0, 43),
    BackgroundColor3 = Color3.fromRGB(145, 0, 0),
    BorderSizePixel = 0
}, main)
corner(header, 12)

create("TextLabel", {
    Size = UDim2.new(1, -55, 1, 0),
    Position = UDim2.fromOffset(12, 0),
    BackgroundTransparency = 1,
    Text = "SKYNET GUI | V1.2",
    TextColor3 = Color3.new(1, 1, 1),
    Font = Enum.Font.GothamBold,
    TextSize = 17,
    TextXAlignment = Enum.TextXAlignment.Left
}, header)

local close = create("TextButton", {
    Size = UDim2.fromOffset(35, 30),
    Position = UDim2.new(1, -40, 0, 6),
    Text = "X",
    TextColor3 = Color3.new(1, 1, 1),
    BackgroundColor3 = Color3.fromRGB(90, 0, 0),
    Font = Enum.Font.GothamBold,
    TextSize = 16
}, header)
corner(close, 7)

-- Abas
local tabs = create("Frame", {
    Size = UDim2.new(0, 105, 1, -55),
    Position = UDim2.fromOffset(8, 50),
    BackgroundColor3 = Color3.fromRGB(27, 27, 27)
}, main)
corner(tabs, 8)

local content = create("Frame", {
    Size = UDim2.new(1, -130, 1, -60),
    Position = UDim2.fromOffset(120, 52),
    BackgroundTransparency = 1
}, main)

local function makeTab(name, y)
    local b = create("TextButton", {
        Size = UDim2.new(1, -10, 0, 38),
        Position = UDim2.fromOffset(5, y),
        BackgroundColor3 = Color3.fromRGB(105, 0, 0),
        Text = name,
        TextColor3 = Color3.new(1, 1, 1),
        Font = Enum.Font.GothamBold,
        TextSize = 14
    }, tabs)
    corner(b, 7)
    return b
end

local homeTab = makeTab("HOME", 10)
local playerTab = makeTab("PLAYER", 55)

local home = create("Frame", {
    Size = UDim2.fromScale(1, 1),
    BackgroundTransparency = 1
}, content)

local playerPage = create("Frame", {
    Size = UDim2.fromScale(1, 1),
    BackgroundTransparency = 1,
    Visible = false
}, content)

-- HOME
local avatar = create("ImageLabel", {
    Size = UDim2.fromOffset(105, 105),
    Position = UDim2.fromOffset(12, 15),
    BackgroundColor3 = Color3.fromRGB(40, 40, 40),
    BorderSizePixel = 0
}, home)
corner(avatar, 12)

local thumb = Players:GetUserThumbnailAsync(
    player.UserId,
    Enum.ThumbnailType.AvatarBust,
    Enum.ThumbnailSize.Size150x150
)
avatar.Image = thumb

create("TextLabel", {
    Size = UDim2.new(1, -130, 0, 35),
    Position = UDim2.fromOffset(125, 25),
    BackgroundTransparency = 1,
    Text = player.DisplayName,
    TextColor3 = Color3.new(1, 1, 1),
    Font = Enum.Font.GothamBold,
    TextSize = 18,
    TextXAlignment = Enum.TextXAlignment.Left
}, home)

create("TextLabel", {
    Size = UDim2.new(1, -130, 0, 35),
    Position = UDim2.fromOffset(125, 60),
    BackgroundTransparency = 1,
    Text = "@" .. player.Name,
    TextColor3 = Color3.fromRGB(200, 80, 80),
    Font = Enum.Font.Gotham,
    TextSize = 14,
    TextXAlignment = Enum.TextXAlignment.Left
}, home)

create("TextLabel", {
    Size = UDim2.new(1, -15, 0, 30),
    Position = UDim2.fromOffset(10, 145),
    BackgroundTransparency = 1,
    Text = "Bem-vindo ao SKYNET GUI V1.2!",
    TextColor3 = Color3.new(1, 1, 1),
    Font = Enum.Font.GothamBold,
    TextSize = 14
}, home)

-- PLAYER / WALKSPEED
create("TextLabel", {
    Size = UDim2.new(1, 0, 0, 35),
    BackgroundTransparency = 1,
    Text = "WALKSPEED",
    TextColor3 = Color3.fromRGB(255, 70, 70),
    Font = Enum.Font.GothamBold,
    TextSize = 20
}, playerPage)

local speedBox = create("TextBox", {
    Size = UDim2.new(1, -20, 0, 40),
    Position = UDim2.fromOffset(10, 45),
    BackgroundColor3 = Color3.fromRGB(35, 35, 35),
    Text = "16",
    PlaceholderText = "Digite a velocidade",
    TextColor3 = Color3.new(1, 1, 1),
    Font = Enum.Font.Gotham,
    TextSize = 16,
    ClearTextOnFocus = false
}, playerPage)
corner(speedBox, 7)

local enabled = false

local toggle = create("TextButton", {
    Size = UDim2.new(0.48, -10, 0, 40),
    Position = UDim2.fromOffset(10, 100),
    BackgroundColor3 = Color3.fromRGB(80, 0, 0),
    Text = "OFF",
    TextColor3 = Color3.new(1, 1, 1),
    Font = Enum.Font.GothamBold,
    TextSize = 15
}, playerPage)
corner(toggle, 7)

local apply = create("TextButton", {
    Size = UDim2.new(0.52, -10, 0, 40),
    Position = UDim2.new(0.48, 5, 0, 100),
    BackgroundColor3 = Color3.fromRGB(160, 0, 0),
    Text = "APLICAR",
    TextColor3 = Color3.new(1, 1, 1),
    Font = Enum.Font.GothamBold,
    TextSize = 15
}, playerPage)
corner(apply, 7)

local function getHumanoid()
    local char = player.Character
    return char and char:FindFirstChildOfClass("Humanoid")
end

local function applySpeed()
    local number = tonumber(speedBox.Text)

    if not number or number < 0 then
        speedBox.Text = "16"
        number = 16
    end

    if enabled then
        local hum = getHumanoid()
        if hum then
            hum.WalkSpeed = number
        end
    end
end

toggle.MouseButton1Click:Connect(function()
    enabled = not enabled

    toggle.Text = enabled and "ON" or "OFF"
    toggle.BackgroundColor3 = enabled
        and Color3.fromRGB(0, 110, 35)
        or Color3.fromRGB(80, 0, 0)

    if enabled then
        applySpeed()
    else
        local hum = getHumanoid()
        if hum then
            hum.WalkSpeed = 16
        end
    end
end)

apply.MouseButton1Click:Connect(applySpeed)

player.CharacterAdded:Connect(function(char)
    local hum = char:WaitForChild("Humanoid")
    if enabled then
        hum.WalkSpeed = tonumber(speedBox.Text) or 16
    end
end)

-- ABAS
homeTab.MouseButton1Click:Connect(function()
    home.Visible = true
    playerPage.Visible = false
end)

playerTab.MouseButton1Click:Connect(function()
    home.Visible = false
    playerPage.Visible = true
end)

-- ARRASTAR A GUI INTEIRA
-- Só inicia em áreas vazias, sem bloquear botões.

local dragging = false
local dragStart
local startPosition
local activeInput

local function isControl(target)
    return target:IsA("GuiButton")
        or target:IsA("TextBox")
end

local function isInsideMain(target)
    return target == main or target:IsDescendantOf(main)
end

UIS.InputBegan:Connect(function(input, processed)
    if input.UserInputType ~= Enum.UserInputType.MouseButton1
    and input.UserInputType ~= Enum.UserInputType.Touch then
        return
    end

    local pos = input.Position
    local objects = player.PlayerGui:GetGuiObjectsAtPosition(
        pos.X, pos.Y
    )

    for _, obj in ipairs(objects) do
        if isInsideMain(obj) then
            if not isControl(obj) then
                dragging = true
                activeInput = input
                dragStart = pos
                startPosition = main.Position
            end
            return
        end
    end
end)

UIS.InputChanged:Connect(function(input)
    if not dragging then return end

    if input.UserInputType == Enum.UserInputType.MouseMovement
    or input.UserInputType == Enum.UserInputType.Touch then

        local delta = input.Position - dragStart

        main.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input == activeInput or
    input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
        activeInput = nil
    end
end)

-- FECHAR
close.MouseButton1Click:Connect(function()
    main.Visible = false
end)

-- BOTÃO FLUTUANTE
local floating = create("TextButton", {
    Name = "OpenClose",
    Size = UDim2.fromOffset(55, 55),
    Position = UDim2.new(0, 20, 0.5, 0),
    BackgroundColor3 = Color3.fromRGB(150, 0, 0),
    Text = "SKY",
    TextColor3 = Color3.new(1, 1, 1),
    Font = Enum.Font.GothamBold,
    TextSize = 15
}, gui)
corner(floating, 50)

-- Arrastar botão sem ativar clique
local floatDragging = false
local floatMoved = false
local floatStart
local floatPosition

floating.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        floatDragging = true
        floatMoved = false
        floatStart = input.Position
        floatPosition = floating.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if not floatDragging then return end

    if input.UserInputType == Enum.UserInputType.MouseMovement
    or input.UserInputType == Enum.UserInputType.Touch then
        local delta = input.Position - floatStart

        if delta.Magnitude > 7 then
            floatMoved = true
        end

        if floatMoved then
            floating.Position = UDim2.new(
                floatPosition.X.Scale,
                floatPosition.X.Offset + delta.X,
                floatPosition.Y.Scale,
                floatPosition.Y.Offset + delta.Y
            )
        end
    end
end)

UIS.InputEnded:Connect(function(input)
    if floatDragging and (
        input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        floatDragging = false

        if not floatMoved then
            main.Visible = not main.Visible
        end
    end
end)
