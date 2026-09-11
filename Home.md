
-- Serviços
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

-- Remover painéis anteriores se já estiverem abertos
if CoreGui:FindFirstChild("CustomESPPanel") then
    CoreGui.CustomESPPanel:Destroy()
end

if CoreGui:FindFirstChild("LoadingScreenGUI") then
    CoreGui.LoadingScreenGUI:Destroy()
end

-- ==================== FUNÇÃO DO LOGO H4X (CAVEIRA) ====================
local function CreateH4XLogo(parent, size, pos)
    local LogoFrame = Instance.new("Frame")
    LogoFrame.Size = size
    LogoFrame.Position = pos
    LogoFrame.BackgroundColor3 = Color3.fromRGB(240, 240, 240)
    LogoFrame.Parent = parent
    Instance.new("UICorner", LogoFrame).CornerRadius = UDim.new(0, 6)
    
    local Stroke = Instance.new("UIStroke")
    Stroke.Color = Color3.fromRGB(240, 25, 25)
    Stroke.Thickness = 2
    Stroke.Parent = LogoFrame
    
    -- Olhos Azuis da Caveira
    local Eye1 = Instance.new("Frame")
    Eye1.Size = UDim2.new(0, 9, 0, 9)
    Eye1.Position = UDim2.new(0.22, 0, 0.3, 0)
    Eye1.BackgroundColor3 = Color3.fromRGB(0, 150, 255)
    Eye1.Parent = LogoFrame
    Instance.new("UICorner", Eye1).CornerRadius = UDim.new(1, 0)
    
    local Eye2 = Instance.new("Frame")
    Eye2.Size = UDim2.new(0, 9, 0, 9)
    Eye2.Position = UDim2.new(0.58, 0, 0.3, 0)
    Eye2.BackgroundColor3 = Color3.fromRGB(0, 150, 255)
    Eye2.Parent = LogoFrame
    Instance.new("UICorner", Eye2).CornerRadius = UDim.new(1, 0)
    
    -- Texto H4X Vermelho
    local Txt = Instance.new("TextLabel")
    Txt.Size = UDim2.new(1, 0, 0, 16)
    Txt.Position = UDim2.new(0, 0, 0.62, 0)
    Txt.BackgroundTransparency = 1
    Txt.Text = "H4X"
    Txt.TextColor3 = Color3.fromRGB(240, 25, 25)
    Txt.Font = Enum.Font.GothamBold
    Txt.TextSize = 11
    Txt.Parent = LogoFrame
    
    return LogoFrame
end

-- ==================== TELA DE CARREGAMENTO COM LOGO ====================
local LoadGui = Instance.new("ScreenGui")
LoadGui.Name = "LoadingScreenGUI"
LoadGui.Parent = CoreGui
LoadGui.ResetOnSpawn = false

local LoadFrame = Instance.new("Frame")
LoadFrame.Size = UDim2.new(0, 340, 0, 185)
LoadFrame.Position = UDim2.new(0.5, -170, 0.5, -92)
LoadFrame.BackgroundColor3 = Color3.fromRGB(12, 12, 12)
LoadFrame.BorderSizePixel = 0
LoadFrame.Parent = LoadGui

Instance.new("UICorner", LoadFrame).CornerRadius = UDim.new(0, 10)

local LoadBorder = Instance.new("UIStroke")
LoadBorder.Color = Color3.fromRGB(220, 25, 25)
LoadBorder.Thickness = 1.5
LoadBorder.Parent = LoadFrame

CreateH4XLogo(LoadFrame, UDim2.new(0, 42, 0, 42), UDim2.new(0.5, -21, 0, 12))

local LoadTitle = Instance.new("TextLabel")
LoadTitle.Size = UDim2.new(1, 0, 0, 30)
LoadTitle.Position = UDim2.new(0, 0, 0, 58)
LoadTitle.BackgroundTransparency = 1
LoadTitle.Text = "PAINEL H4X EXCLUSIVO"
LoadTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
LoadTitle.Font = Enum.Font.GothamBold
LoadTitle.TextSize = 16
LoadTitle.Parent = LoadFrame

local LoadCreator = Instance.new("TextLabel")
LoadCreator.Size = UDim2.new(1, 0, 0, 20)
LoadCreator.Position = UDim2.new(0, 0, 0, 88)
LoadCreator.BackgroundTransparency = 1
LoadCreator.Text = "Desenvolvido por Alison"
LoadCreator.TextColor3 = Color3.fromRGB(230, 35, 35)
LoadCreator.Font = Enum.Font.GothamSemibold
LoadCreator.TextSize = 13
LoadCreator.Parent = LoadFrame

local BarBackground = Instance.new("Frame")
BarBackground.Size = UDim2.new(0, 280, 0, 12)
BarBackground.Position = UDim2.new(0.5, -140, 0, 128)
BarBackground.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
BarBackground.BorderSizePixel = 0
BarBackground.Parent = LoadFrame
Instance.new("UICorner", BarBackground).CornerRadius = UDim.new(1, 0)

local BarFill = Instance.new("Frame")
BarFill.Size = UDim2.new(0, 0, 1, 0)
BarFill.BackgroundColor3 = Color3.fromRGB(240, 30, 30)
BarFill.BorderSizePixel = 0
BarFill.Parent = BarBackground
Instance.new("UICorner", BarFill).CornerRadius = UDim.new(1, 0)

task.spawn(function()
    for i = 1, 100 do
        BarFill.Size = UDim2.new(i / 100, 0, 1, 0)
        task.wait(0.015)
    end
    LoadGui:Destroy()
end)

task.wait(1.8)

-- ==================== CONFIGURAÇÕES DO PAINEL ====================
local ColorList = {
    {Name = "Vermelho", Color = Color3.fromRGB(255, 0, 0)},
    {Name = "Verde", Color = Color3.fromRGB(0, 255, 0)},
    {Name = "Azul", Color = Color3.fromRGB(0, 120, 255)},
    {Name = "Amarelo", Color = Color3.fromRGB(255, 255, 0)},
    {Name = "Branco", Color = Color3.fromRGB(255, 255, 255)},
    {Name = "Roxo", Color = Color3.fromRGB(180, 0, 255)},
    {Name = "Ciano", Color = Color3.fromRGB(0, 255, 255)}
}

local Config = {
    Box = false,
    Line = false,
    Skeleton = false,
    BoxColorIndex = 1,
    LineColorIndex = 5,
    SkeletonColorIndex = 2,
    AimbotRage = false,
    AimbotLegit = false,
    AimbotSilent = false,
    Aunlock = false,
}

-- Criar GUI Principal
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "CustomESPPanel"
ScreenGui.Parent = CoreGui
ScreenGui.ResetOnSpawn = false

local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 520, 0, 350)
MainFrame.Position = UDim2.new(0.5, -260, 0.5, -175)
MainFrame.BackgroundColor3 = Color3.fromRGB(13, 13, 13)
MainFrame.BorderSizePixel = 0
MainFrame.Parent = ScreenGui

Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 8)

local MainBorder = Instance.new("UIStroke")
MainBorder.Color = Color3.fromRGB(40, 40, 40)
MainBorder.Thickness = 1.5
MainBorder.Parent = MainFrame

-- Barra Superior
local TopBar = Instance.new("Frame")
TopBar.Size = UDim2.new(1, 0, 0, 38)
TopBar.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
TopBar.BorderSizePixel = 0
TopBar.Parent = MainFrame

Instance.new("UICorner", TopBar).CornerRadius = UDim.new(0, 8)
CreateH4XLogo(TopBar, UDim2.new(0, 28, 0, 28), UDim2.new(0, 8, 0.5, -14))

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -75, 1, 0)
Title.Position = UDim2.new(0, 42, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "PAINEL H4X | ALISON"
Title.TextColor3 = Color3.fromRGB(255, 45, 45)
Title.TextSize = 14
Title.Font = Enum.Font.GothamBold
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = TopBar

local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 32, 0, 26)
CloseBtn.Position = UDim2.new(1, -38, 0, 6)
CloseBtn.BackgroundColor3 = Color3.fromRGB(210, 30, 30)
CloseBtn.Text = "X"
CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 13
CloseBtn.Parent = TopBar
Instance.new("UICorner", CloseBtn).CornerRadius = UDim.new(0, 5)

-- Botão Flutuante com a Caveira H4X
local FloatingBtn = Instance.new("TextButton")
FloatingBtn.Size = UDim2.new(0, 62, 0, 62)
FloatingBtn.Position = UDim2.new(0, 20, 0.5, -31)
FloatingBtn.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
FloatingBtn.Text = ""
FloatingBtn.Visible = false
FloatingBtn.Parent = ScreenGui
Instance.new("UICorner", FloatingBtn).CornerRadius = UDim.new(1, 0)

local FloatBorder = Instance.new("UIStroke")
FloatBorder.Color = Color3.fromRGB(220, 30, 30)
FloatBorder.Thickness = 2
FloatBorder.Parent = FloatingBtn

CreateH4XLogo(FloatingBtn, UDim2.new(0, 36, 0, 36), UDim2.new(0.5, -18, 0.5, -18))

CloseBtn.MouseButton1Click:Connect(function()
    MainFrame.Visible = false
    FloatingBtn.Visible = true
end)

-- Movimentação do Botão Flutuante
local fDragging, fDragStart, fStartPos, fHasMoved = false, Vector2.new(), UDim2.new(), false

FloatingBtn.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        fDragging = true
        fHasMoved = false
        fDragStart = input.Position
        fStartPos = FloatingBtn.Position
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if fDragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - fDragStart
        if delta.Magnitude > 6 then fHasMoved = true end
        FloatingBtn.Position = UDim2.new(fStartPos.X.Scale, fStartPos.X.Offset + delta.X, fStartPos.Y.Scale, fStartPos.Y.Offset + delta.Y)
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        fDragging = false
    end
end)

FloatingBtn.MouseButton1Click:Connect(function()
    if not fHasMoved then
        MainFrame.Visible = true
        FloatingBtn.Visible = false
    end
end)

-- Arrastar Janela Principal
local dragging, dragInput, dragStart, startPos
TopBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = MainFrame.Position
    end
end)
TopBar.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)
UserInputService.InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local delta = input.Position - dragStart
        MainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)
UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

-- ==================== ABAS DO PAINEL ====================
local TabESPBtn = Instance.new("TextButton")
TabESPBtn.Size = UDim2.new(0, 115, 0, 32)
TabESPBtn.Position = UDim2.new(0, 15, 0, 50)
TabESPBtn.BackgroundColor3 = Color3.fromRGB(210, 30, 30)
TabESPBtn.Text = "ESP Visual"
TabESPBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
TabESPBtn.Font = Enum.Font.GothamSemibold
TabESPBtn.TextSize = 12
TabESPBtn.Parent = MainFrame
Instance.new("UICorner", TabESPBtn).CornerRadius = UDim.new(0, 5)

local TabAimbotBtn = Instance.new("TextButton")
TabAimbotBtn.Size = UDim2.new(0, 115, 0, 32)
TabAimbotBtn.Position = UDim2.new(0, 138, 0, 50)
TabAimbotBtn.BackgroundColor3 = Color3.fromRGB(22, 22, 22)
TabAimbotBtn.Text = "Aimbot"
TabAimbotBtn.TextColor3 = Color3.fromRGB(160, 160, 160)
TabAimbotBtn.Font = Enum.Font.GothamSemibold
TabAimbotBtn.TextSize = 12
TabAimbotBtn.Parent = MainFrame
Instance.new("UICorner", TabAimbotBtn).CornerRadius = UDim.new(0, 5)

local TabInfoBtn = Instance.new("TextButton")
TabInfoBtn.Size = UDim2.new(0, 115, 0, 32)
TabInfoBtn.Position = UDim2.new(0, 261, 0, 50)
TabInfoBtn.BackgroundColor3 = Color3.fromRGB(22, 22, 22)
TabInfoBtn.Text = "Informações"
TabInfoBtn.TextColor3 = Color3.fromRGB(160, 160, 160)
TabInfoBtn.Font = Enum.Font.GothamSemibold
TabInfoBtn.TextSize = 12
TabInfoBtn.Parent = MainFrame
Instance.new("UICorner", TabInfoBtn).CornerRadius = UDim.new(0, 5)

-- Containers
local ESPContainer = Instance.new("ScrollingFrame")
ESPContainer.Size = UDim2.new(1, -30, 1, -100)
ESPContainer.Position = UDim2.new(0, 15, 0, 95)
ESPContainer.BackgroundTransparency = 1
ESPContainer.CanvasSize = UDim2.new(0, 0, 0, 330)
ESPContainer.ScrollBarThickness = 4
ESPContainer.Parent = MainFrame

local AimbotContainer = Instance.new("ScrollingFrame")
AimbotContainer.Size = UDim2.new(1, -30, 1, -100)
AimbotContainer.Position = UDim2.new(0, 15, 0, 95)
AimbotContainer.BackgroundTransparency = 1
AimbotContainer.CanvasSize = UDim2.new(0, 0, 0, 270)
AimbotContainer.ScrollBarThickness = 4
AimbotContainer.Visible = false
AimbotContainer.Parent = MainFrame

local InfoContainer = Instance.new("ScrollingFrame")
InfoContainer.Size = UDim2.new(1, -30, 1, -100)
InfoContainer.Position = UDim2.new(0, 15, 0, 95)
InfoContainer.BackgroundTransparency = 1
InfoContainer.CanvasSize = UDim2.new(0, 0, 0, 320)
InfoContainer.ScrollBarThickness = 4
InfoContainer.Visible = false
InfoContainer.Parent = MainFrame

-- Troca de Abas
TabESPBtn.MouseButton1Click:Connect(function()
    ESPContainer.Visible = true
    AimbotContainer.Visible = false
    InfoContainer.Visible = false
    TabESPBtn.BackgroundColor3 = Color3.fromRGB(210, 30, 30)
    TabESPBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    TabAimbotBtn.BackgroundColor3 = Color3.fromRGB(22, 22, 22)
    TabAimbotBtn.TextColor3 = Color3.fromRGB(160, 160, 160)
    TabInfoBtn.BackgroundColor3 = Color3.fromRGB(22, 22, 22)
    TabInfoBtn.TextColor3 = Color3.fromRGB(160, 160, 160)
end)

TabAimbotBtn.MouseButton1Click:Connect(function()
    ESPContainer.Visible = false
    AimbotContainer.Visible = true
    InfoContainer.Visible = false
    TabAimbotBtn.BackgroundColor3 = Color3.fromRGB(210, 30, 30)
    TabAimbotBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    TabESPBtn.BackgroundColor3 = Color3.fromRGB(22, 22, 22)
    TabESPBtn.TextColor3 = Color3.fromRGB(160, 160, 160)
    TabInfoBtn.BackgroundColor3 = Color3.fromRGB(22, 22, 22)
    TabInfoBtn.TextColor3 = Color3.fromRGB(160, 160, 160)
end)

TabInfoBtn.MouseButton1Click:Connect(function()
    ESPContainer.Visible = false
    AimbotContainer.Visible = false
    InfoContainer.Visible = true
    TabInfoBtn.BackgroundColor3 = Color3.fromRGB(210, 30, 30)
    TabInfoBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    TabESPBtn.BackgroundColor3 = Color3.fromRGB(22, 22, 22)
    TabESPBtn.TextColor3 = Color3.fromRGB(160, 160, 160)
    TabAimbotBtn.BackgroundColor3 = Color3.fromRGB(22, 22, 22)
    TabAimbotBtn.TextColor3 = Color3.fromRGB(160, 160, 160)
end)

-- Criar Toggles
local function CreateToggle(parent, name, yPos, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 0, 34)
    btn.Position = UDim2.new(0, 0, 0, yPos)
    btn.BackgroundColor3 = Color3.fromRGB(22, 22, 22)
    btn.Text = "  " .. name .. ": [ OFF ]"
    btn.TextColor3 = Color3.fromRGB(180, 180, 180)
    btn.Font = Enum.Font.Gotham
    btn.TextSize = 13
    btn.TextXAlignment = Enum.TextXAlignment.Left
    btn.Parent = parent
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 5)

    local state = false
    btn.MouseButton1Click:Connect(function()
        state = not state
        if state then
            btn.Text = "  " .. name .. ": [ ON ]"
            btn.TextColor3 = Color3.fromRGB(255, 60, 60)
            btn.BackgroundColor3 = Color3.fromRGB(48, 15, 15)
        else
            btn.Text = "  " .. name .. ": [ OFF ]"
            btn.TextColor3 = Color3.fromRGB(180, 180, 180)
            btn.BackgroundColor3 = Color3.fromRGB(22, 22, 22)
        end
        callback(state)
    end)
end

-- Seletor de Cores ESP
local function CreateColorPicker(parent, name, yPos, colorKey, defaultIndex)
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0.6, 0, 0, 34)
    label.Position = UDim2.new(0, 0, 0, yPos)
    label.BackgroundTransparency = 1
    label.Text = "  " .. name
    label.TextColor3 = Color3.fromRGB(200, 200, 200)
    label.Font = Enum.Font.Gotham
    label.TextSize = 12
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = parent

    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0.38, 0, 0, 32)
    btn.Position = UDim2.new(0.62, 0, 0, yPos + 1)
    btn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    btn.Text = ColorList[defaultIndex].Name
    btn.TextColor3 = ColorList[defaultIndex].Color
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 12
    btn.Parent = parent
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 5)

    local currentIndex = defaultIndex
    btn.MouseButton1Click:Connect(function()
        currentIndex = currentIndex + 1
        if currentIndex > #ColorList then currentIndex = 1 end
        Config[colorKey] = currentIndex
        btn.Text = ColorList[currentIndex].Name
        btn.TextColor3 = ColorList[currentIndex].Color
    end)
end

-- Montando Aba ESP Visual
CreateToggle(ESPContainer, "ESP Caixa (Box)", 0, function(v) Config.Box = v end)
CreateColorPicker(ESPContainer, "Cor da Caixa", 42, "BoxColorIndex", 1)

CreateToggle(ESPContainer, "ESP Linha (Tracers)", 90, function(v) Config.Line = v end)
CreateColorPicker(ESPContainer, "Cor da Linha", 132, "LineColorIndex", 5)

CreateToggle(ESPContainer, "ESP Esqueleto (Skeleton)", 180, function(v) Config.Skeleton = v end)
CreateColorPicker(ESPContainer, "Cor do Esqueleto", 222, "SkeletonColorIndex", 2)

-- Montando Aba Aimbot (Com a função Aunlock exata)
CreateToggle(AimbotContainer, "Aimbot Rage (Cabeça)", 0, function(v) 
    Config.AimbotRage = v 
    if v then Config.AimbotLegit = false Config.AimbotSilent = false Config.Aunlock = false end 
end)
CreateToggle(AimbotContainer, "Aimbot Legit (Pescoço)", 45, function(v) 
    Config.AimbotLegit = v 
    if v then Config.AimbotRage = false Config.AimbotSilent = false Config.Aunlock = false end 
end)
CreateToggle(AimbotContainer, "Aimbot Silent (Disparo Livre)", 90, function(v) 
    Config.AimbotSilent = v 
    if v then Config.AimbotRage = false Config.AimbotLegit = false Config.Aunlock = false end 
end)
CreateToggle(AimbotContainer, "Aunlock (Grude Infinito)", 135, function(v) 
    Config.Aunlock = v 
    if v then Config.AimbotRage = false Config.AimbotLegit = false Config.AimbotSilent = false end 
end)

-- ==================== MONTANDO ABA INFORMAÇÕES ====================
local InfoBox = Instance.new("Frame")
InfoBox.Size = UDim2.new(1, 0, 0, 300)
InfoBox.Position = UDim2.new(0, 0, 0, 0)
InfoBox.BackgroundColor3 = Color3.fromRGB(18, 18, 18)
InfoBox.Parent = InfoContainer
Instance.new("UICorner", InfoBox).CornerRadius = UDim.new(0, 6)

local InfoText = Instance.new("TextLabel")
InfoText.Size = UDim2.new(1, -20, 1, -20)
InfoText.Position = UDim2.new(0, 10, 0, 10)
InfoText.BackgroundTransparency = 1
InfoText.Text = "═══════════════════════════\n" ..
                "🔥 PAINEL H4X - SUPREMO 🔥\n" ..
                "═══════════════════════════\n\n" ..
                "👑 Criador / Desenvolvedor: Alison\n" ..
                "💎 Versão: 3.5 (Atualizada)\n\n" ..
                "📌 Funções Disponíveis:\n" ..
                " • ESP Visual: Box, Linhas e Esqueleto Personalizáveis.\n" ..
                " • Aimbot: Rage, Legit, Silent e Aunlock (Grude Infinito).\n" ..
                " • Customização: Cores completas para cada recurso.\n" ..
                " • Sistema: Logo exclusiva de Caveira H4X (Carregamento e Menu Flutuante).\n\n" ..
                "⚡ Status: 100% Funcional e Ant-Lag."
InfoText.TextColor3 = Color3.fromRGB(210, 210, 210)
InfoText.Font = Enum.Font.Gotham
InfoText.TextSize = 12
InfoText.TextXAlignment = Enum.TextXAlignment.Left
InfoText.TextYAlignment = Enum.TextYAlignment.Top
InfoText.TextWrapped = true
InfoText.Parent = InfoBox

-- ==================== LÓGICA ESP & AIMBOT (AUNLOCK) ====================
local EspCache = {}

local function CreateDrawing(type, props)
    local d = Drawing.new(type)
    for k, v in pairs(props) do d[k] = v end
    return d
end

local function RemoveEsp(player)
    if EspCache[player] then
        for _, d in pairs(EspCache[player]) do d:Remove() end
        EspCache[player] = nil
    end
end

local function HideDrawings(d)
    d.Box.Visible = false
    d.Line.Visible = false
    d.HeadToTorso.Visible = false
    d.TorsoToLeftArm.Visible = false
    d.TorsoToRightArm.Visible = false
    d.TorsoToLeftLeg.Visible = false
    d.TorsoToRightLeg.Visible = false
end

local function SetupEsp(player)
    if player == LocalPlayer then return end
    RemoveEsp(player)
    
    EspCache[player] = {
        Box = CreateDrawing("Square", {Visible = false, Thickness = 1.5, Filled = false}),
        Line = CreateDrawing("Line", {Visible = false, Thickness = 1.5}),
        HeadToTorso = CreateDrawing("Line", {Visible = false, Thickness = 1.5}),
        TorsoToLeftArm = CreateDrawing("Line", {Visible = false, Thickness = 1.5}),
        TorsoToRightArm = CreateDrawing("Line", {Visible = false, Thickness = 1.5}),
        TorsoToLeftLeg = CreateDrawing("Line", {Visible = false, Thickness = 1.5}),
        TorsoToRightLeg = CreateDrawing("Line", {Visible = false, Thickness = 1.5}),
    }

    player.CharacterAdded:Connect(function()
        task.wait(0.5)
        if EspCache[player] then HideDrawings(EspCache[player]) end
    end)
end

for _, p in ipairs(Players:GetPlayers()) do SetupEsp(p) end
Players.PlayerAdded:Connect(SetupEsp)
Players.PlayerRemoving:Connect(RemoveEsp)

local function GetClosestTarget()
    local closestPlayer = nil
    local shortestDist = math.huge
    local localRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")

    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("Humanoid") and p.Character.Humanoid.Health > 0 then
            local root = p.Character:FindFirstChild("HumanoidRootPart")
            if root and localRoot then
                local dist3D = (root.Position - localRoot.Position).Magnitude
                if dist3D < shortestDist then
                    shortestDist = dist3D
                    closestPlayer = p.Character
                end
            end
        end
    end
    return closestPlayer
end

local lockedAunlockTarget = nil

pcall(function()
    local oldRaycast
    oldRaycast = hookfunction(workspace.Raycast, function(orig, origin, direction, params)
        if Config.AimbotSilent then
            local target = GetClosestTarget()
            if target and target:FindFirstChild("Head") then
                local head = target.Head
                local newDir = (head.Position - origin).Unit * direction.Magnitude
                return oldRaycast(workspace, origin, newDir, params)
            end
        end
        return oldRaycast(workspace, origin, direction, params)
    end)
end)

RunService.RenderStepped:Connect(function()
    -- Função Aunlock (Grude Infinito na Cabeça)
    if Config.Aunlock then
        if not lockedAunlockTarget or not lockedAunlockTarget.Character or not lockedAunlockTarget.Character:FindFirstChild("Humanoid") or lockedAunlockTarget.Character.Humanoid.Health <= 0 then
            lockedAunlockTarget = nil
            local closestP = nil
            local shortestD = math.huge
            local localRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
            for _, p in ipairs(Players:GetPlayers()) do
                if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("Humanoid") and p.Character.Humanoid.Health > 0 then
                    local root = p.Character:FindFirstChild("HumanoidRootPart")
                    if root and localRoot then
                        local d = (root.Position - localRoot.Position).Magnitude
                        if d < shortestD then
                            shortestD = d
                            closestP = p
                        end
                    end
                end
            end
            lockedAunlockTarget = closestP
        end

        if lockedAunlockTarget and lockedAunlockTarget.Character and lockedAunlockTarget.Character:FindFirstChild("Head") then
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, lockedAunlockTarget.Character.Head.Position)
        end
    else
        lockedAunlockTarget = nil
    end

    -- Aimbot Normal (Rage / Legit)
    if Config.AimbotRage or Config.AimbotLegit then
        local target = GetClosestTarget()
        if target then
            local targetPartName = Config.AimbotRage and "Head" or "UpperTorso"
            local part = target:FindFirstChild(targetPartName) or target:FindFirstChild("Torso")
            if part then
                Camera.CFrame = CFrame.new(Camera.CFrame.Position, part.Position)
            end
        end
    end

    -- Cores e Render ESP
    local boxColor = ColorList[Config.BoxColorIndex].Color
    local lineColor = ColorList[Config.LineColorIndex].Color
    local skelColor = ColorList[Config.SkeletonColorIndex].Color

    for player, drawings in pairs(EspCache) do
        local char = player.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        local head = char and char:FindFirstChild("Head")

        if char and root and hum and head and hum.Health > 0 then
            local pos, onScreen = Camera:WorldToViewportPoint(root.Position)

            if onScreen then
                if Config.Box then
                    local headPos = Camera:WorldToViewportPoint(head.Position + Vector3.new(0, 0.5, 0))
                    local legPos = Camera:WorldToViewportPoint(root.Position - Vector3.new(0, 3, 0))
                    local height = math.abs(headPos.Y - legPos.Y)
                    local width = height / 2

                    drawings.Box.Size = Vector2.new(width, height)
                    drawings.Box.Position = Vector2.new(pos.X - width / 2, pos.Y - height / 2)
                    drawings.Box.Color = boxColor
                    drawings.Box.Visible = true
                else
                    drawings.Box.Visible = false
                end

                if Config.Line then
                    drawings.Line.From = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y)
                    drawings.Line.To = Vector2.new(pos.X, pos.Y)
                    drawings.Line.Color = lineColor
                    drawings.Line.Visible = true
                else
                    drawings.Line.Visible = false
                end

                if Config.Skeleton then
                    local torso = char:FindFirstChild("UpperTorso") or char:FindFirstChild("Torso")
                    local lArm = char:FindFirstChild("LeftUpperArm") or char:FindFirstChild("Left Arm")
                    local rArm = char:FindFirstChild("RightUpperArm") or char:FindFirstChild("Right Arm")
                    local lLeg = char:FindFirstChild("LeftUpperLeg") or char:FindFirstChild("Left Leg")
                    local rLeg = char:FindFirstChild("RightUpperLeg") or char:FindFirstChild("Right Leg")

                    if torso and lArm and rArm and lLeg and rLeg then
                        local hV = Camera:WorldToViewportPoint(head.Position)
                        local tV = Camera:WorldToViewportPoint(torso.Position)
                        local laV = Camera:WorldToViewportPoint(lArm.Position)
                        local raV = Camera:WorldToViewportPoint(rArm.Position)
                        local llV = Camera:WorldToViewportPoint(lLeg.Position)
                        local rlV = Camera:WorldToViewportPoint(rLeg.Position)

                        local function updateLine(l, f, t)
                            l.From = Vector2.new(f.X, f.Y)
                            l.To = Vector2.new(t.X, t.Y)
                            l.Color = skelColor
                            l.Visible = true
                        end

                        updateLine(drawings.HeadToTorso, hV, tV)
                        updateLine(drawings.TorsoToLeftArm, tV, laV)
                        updateLine(drawings.TorsoToRightArm, tV, raV)
                        updateLine(drawings.TorsoToLeftLeg, tV, llV)
                        updateLine(drawings.TorsoToRightLeg, tV, rlV)
                    else
                        HideDrawings(drawings)
                    end
                else
                    drawings.HeadToTorso.Visible = false
                    drawings.TorsoToLeftArm.Visible = false
                    drawings.TorsoToRightArm.Visible = false
                    drawings.TorsoToLeftLeg.Visible = false
                    drawings.TorsoToRightLeg.Visible = false
                end
            else
                HideDrawings(drawings)
            end
        else
            HideDrawings(drawings)
        end
    end
end)
