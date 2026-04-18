--[[
    Script: Dark Aura BR 🇧🇷 - Painel de Visualização
    Autor: Desenvolvedor
    Versão: 3.0 (SEM RAYFIELD)
    KEY CORRETA: 5609
    ⚠️ SÓ CARREGA SE A KEY FOR 5609!
--]]

-- Serviços necessários
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- ============================================
-- 1. SISTEMA DE AUTENTICAÇÃO
-- ============================================

local IsAuthenticated = false
local CORRECT_KEY = "5609"

-- Variáveis de configuração
local Settings = {
    FOVSize = 120,
    ShowFOV = true,
    PlayerHighlight = false,
    DirectionLines = false
}

-- Variáveis do sistema
local FOVCircle = nil
local Highlights = {}
local DirectionLinesObj = {}
local MainGUI = nil
local AuthGUI = nil

-- ============================================
-- 2. FUNÇÕES DE INTERFACE (SEM RAYFIELD)
-- ============================================

-- Função para criar um botão estilizado
local function CreateStyledButton(parent, text, position, size, callback)
    local button = Instance.new("TextButton")
    button.Name = "Button"
    button.Text = text
    button.Size = size or UDim2.new(0, 200, 0, 40)
    button.Position = position or UDim2.new(0.5, -100, 0, 0)
    button.BackgroundColor3 = Color3.fromRGB(138, 43, 226)
    button.TextColor3 = Color3.fromRGB(255, 255, 255)
    button.TextSize = 16
    button.Font = Enum.Font.GothamBold
    button.BorderSizePixel = 0
    button.Parent = parent
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = button
    
    local function onHover()
        TweenService:Create(button, TweenInfo.new(0.3), {BackgroundColor3 = Color3.fromRGB(168, 73, 256)}):Play()
    end
    
    local function onLeave()
        TweenService:Create(button, TweenInfo.new(0.3), {BackgroundColor3 = Color3.fromRGB(138, 43, 226)}):Play()
    end
    
    button.MouseEnter:Connect(onHover)
    button.MouseLeave:Connect(onLeave)
    button.MouseButton1Click:Connect(callback)
    
    return button
end

-- Função para criar um campo de texto
local function CreateTextBox(parent, placeholder, position, size)
    local textBox = Instance.new("TextBox")
    textBox.Size = size or UDim2.new(0, 250, 0, 40)
    textBox.Position = position or UDim2.new(0.5, -125, 0, 0)
    textBox.PlaceholderText = placeholder
    textBox.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    textBox.TextColor3 = Color3.fromRGB(255, 255, 255)
    textBox.TextSize = 16
    textBox.Font = Enum.Font.Gotham
    textBox.ClearTextOnFocus = false
    textBox.Parent = parent
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = textBox
    
    local stroke = Instance.new("UIStroke")
    stroke.Thickness = 1
    stroke.Color = Color3.fromRGB(138, 43, 226)
    stroke.Parent = textBox
    
    return textBox
end

-- Função para criar um toggle
local function CreateToggle(parent, text, position, default, callback)
    local toggleFrame = Instance.new("Frame")
    toggleFrame.Size = UDim2.new(0, 250, 0, 40)
    toggleFrame.Position = position
    toggleFrame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    toggleFrame.BackgroundTransparency = 0.5
    toggleFrame.Parent = parent
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = toggleFrame
    
    local label = Instance.new("TextLabel")
    label.Text = text
    label.Size = UDim2.new(0.7, 0, 1, 0)
    label.Position = UDim2.new(0, 10, 0, 0)
    label.BackgroundTransparency = 1
    label.TextColor3 = Color3.fromRGB(255, 255, 255)
    label.TextSize = 14
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Font = Enum.Font.Gotham
    label.Parent = toggleFrame
    
    local toggleButton = Instance.new("TextButton")
    toggleButton.Size = UDim2.new(0, 60, 0, 30)
    toggleButton.Position = UDim2.new(0.85, -30, 0.5, -15)
    toggleButton.BackgroundColor3 = default and Color3.fromRGB(138, 43, 226) or Color3.fromRGB(80, 80, 80)
    toggleButton.Text = default and "ON" or "OFF"
    toggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    toggleButton.TextSize = 12
    toggleButton.Font = Enum.Font.GothamBold
    toggleButton.BorderSizePixel = 0
    toggleButton.Parent = toggleFrame
    
    local toggleCorner = Instance.new("UICorner")
    toggleCorner.CornerRadius = UDim.new(0, 15)
    toggleCorner.Parent = toggleButton
    
    local toggled = default
    
    toggleButton.MouseButton1Click:Connect(function()
        toggled = not toggled
        toggleButton.BackgroundColor3 = toggled and Color3.fromRGB(138, 43, 226) or Color3.fromRGB(80, 80, 80)
        toggleButton.Text = toggled and "ON" or "OFF"
        callback(toggled)
    end)
    
    return toggleFrame
end

-- Função para criar um slider
local function CreateSlider(parent, name, min, max, default, position, callback)
    local sliderFrame = Instance.new("Frame")
    sliderFrame.Size = UDim2.new(0, 250, 0, 70)
    sliderFrame.Position = position
    sliderFrame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    sliderFrame.BackgroundTransparency = 0.5
    sliderFrame.Parent = parent
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = sliderFrame
    
    local label = Instance.new("TextLabel")
    label.Text = name .. ": " .. default
    label.Size = UDim2.new(1, -20, 0, 30)
    label.Position = UDim2.new(0, 10, 0, 5)
    label.BackgroundTransparency = 1
    label.TextColor3 = Color3.fromRGB(255, 255, 255)
    label.TextSize = 14
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Font = Enum.Font.Gotham
    label.Parent = sliderFrame
    
    local slider = Instance.new("Frame")
    slider.Size = UDim2.new(0.9, 0, 0, 4)
    slider.Position = UDim2.new(0.05, 0, 0.65, 0)
    slider.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
    slider.BorderSizePixel = 0
    slider.Parent = sliderFrame
    
    local fill = Instance.new("Frame")
    fill.Size = UDim2.new((default - min) / (max - min), 0, 1, 0)
    fill.BackgroundColor3 = Color3.fromRGB(138, 43, 226)
    fill.BorderSizePixel = 0
    fill.Parent = slider
    
    local knob = Instance.new("Frame")
    knob.Size = UDim2.new(0, 15, 0, 15)
    knob.Position = UDim2.new((default - min) / (max - min), -7.5, 0.5, -7.5)
    knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    knob.BorderSizePixel = 0
    knob.Parent = sliderFrame
    
    local knobCorner = Instance.new("UICorner")
    knobCorner.CornerRadius = UDim.new(1, 0)
    knobCorner.Parent = knob
    
    local value = default
    local dragging = false
    
    local function updateSlider(input)
        local pos = math.clamp((input.Position.X - slider.AbsolutePosition.X) / slider.AbsoluteSize.X, 0, 1)
        value = math.floor(min + (max - min) * pos)
        fill.Size = UDim2.new(pos, 0, 1, 0)
        knob.Position = UDim2.new(pos, -7.5, 0.5, -7.5)
        label.Text = name .. ": " .. value
        callback(value)
    end
    
    knob.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true
            updateSlider(input)
        end
    end)
    
    knob.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = false
        end
    end)
    
    sliderFrame.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            updateSlider(input)
        end
    end)
    
    UserInputService.InputChanged:Connect(function(input)
        if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
            updateSlider(input)
        end
    end)
    
    return sliderFrame
end

-- ============================================
-- 3. JANELA DE AUTENTICAÇÃO
-- ============================================

local function CreateAuthWindow()
    -- Criar ScreenGui
    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = "DarkAuraAuth"
    screenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
    
    -- Fundo escuro
    local background = Instance.new("Frame")
    background.Size = UDim2.new(1, 0, 1, 0)
    background.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    background.BackgroundTransparency = 0.7
    background.Parent = screenGui
    
    -- Janela principal
    local window = Instance.new("Frame")
    window.Size = UDim2.new(0, 400, 0, 350)
    window.Position = UDim2.new(0.5, -200, 0.5, -175)
    window.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
    window.BorderSizePixel = 0
    window.Parent = screenGui
    
    local windowCorner = Instance.new("UICorner")
    windowCorner.CornerRadius = UDim.new(0, 15)
    windowCorner.Parent = window
    
    -- Título
    local title = Instance.new("TextLabel")
    title.Text = "Dark Aura BR 🇧🇷"
    title.Size = UDim2.new(1, 0, 0, 50)
    title.Position = UDim2.new(0, 0, 0, 10)
    title.BackgroundTransparency = 1
    title.TextColor3 = Color3.fromRGB(138, 43, 226)
    title.TextSize = 24
    title.Font = Enum.Font.GothamBold
    title.Parent = window
    
    -- Subtítulo
    local subtitle = Instance.new("TextLabel")
    subtitle.Text = "Sistema de Autenticação"
    subtitle.Size = UDim2.new(1, 0, 0, 30)
    subtitle.Position = UDim2.new(0, 0, 0, 50)
    subtitle.BackgroundTransparency = 1
    subtitle.TextColor3 = Color3.fromRGB(150, 150, 150)
    subtitle.TextSize = 14
    subtitle.Font = Enum.Font.Gotham
    subtitle.Parent = window
    
    -- Campo de Key
    local keyLabel = Instance.new("TextLabel")
    keyLabel.Text = "Digite sua Key:"
    keyLabel.Size = UDim2.new(0.9, 0, 0, 30)
    keyLabel.Position = UDim2.new(0.05, 0, 0, 100)
    keyLabel.BackgroundTransparency = 1
    keyLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    keyLabel.TextSize = 14
    keyLabel.TextXAlignment = Enum.TextXAlignment.Left
    keyLabel.Font = Enum.Font.Gotham
    keyLabel.Parent = window
    
    local keyInput = CreateTextBox(window, "Digite a key aqui...", UDim2.new(0.05, 0, 0, 135), UDim2.new(0.9, 0, 0, 45))
    
    -- Botão confirmar
    local confirmButton = CreateStyledButton(window, "🔓 CONFIRMAR ACESSO", UDim2.new(0.5, -100, 0, 210), UDim2.new(0, 200, 0, 45), function()
        local enteredKey = keyInput.Text
        
        if enteredKey == CORRECT_KEY then
            -- Autenticação bem-sucedida
            IsAuthenticated = true
            
            -- Notificação de sucesso
            local successNotif = Instance.new("TextLabel")
            successNotif.Text = "✅ ACESSO LIBERADO! Carregando sistema..."
            successNotif.Size = UDim2.new(0, 300, 0, 40)
            successNotif.Position = UDim2.new(0.5, -150, 0, -50)
            successNotif.BackgroundColor3 = Color3.fromRGB(0, 100, 0)
            successNotif.TextColor3 = Color3.fromRGB(255, 255, 255)
            successNotif.TextSize = 14
            successNotif.Font = Enum.Font.Gotham
            successNotif.Parent = window
            
            local notifCorner = Instance.new("UICorner")
            notifCorner.CornerRadius = UDim.new(0, 8)
            notifCorner.Parent = successNotif
            
            task.wait(1.5)
            screenGui:Destroy()
            LoadMainInterface()
        else
            -- Key inválida
            local errorNotif = Instance.new("TextLabel")
            errorNotif.Text = "❌ KEY INVÁLIDA! Key correta: 5609"
            errorNotif.Size = UDim2.new(0, 350, 0, 40)
            errorNotif.Position = UDim2.new(0.5, -175, 0, -50)
            errorNotif.BackgroundColor3 = Color3.fromRGB(100, 0, 0)
            errorNotif.TextColor3 = Color3.fromRGB(255, 255, 255)
            errorNotif.TextSize = 14
            errorNotif.Font = Enum.Font.Gotham
            errorNotif.Parent = window
            
            local notifCorner = Instance.new("UICorner")
            notifCorner.CornerRadius = UDim.new(0, 8)
            notifCorner.Parent = errorNotif
            
            task.wait(2)
            errorNotif:Destroy()
            keyInput.Text = ""
        end
    end)
    
    -- Info da key
    local infoLabel = Instance.new("TextLabel")
    infoLabel.Text = "🔑 Key correta: 5609"
    infoLabel.Size = UDim2.new(0.9, 0, 0, 30)
    infoLabel.Position = UDim2.new(0.05, 0, 0, 280)
    infoLabel.BackgroundTransparency = 1
    infoLabel.TextColor3 = Color3.fromRGB(100, 100, 100)
    infoLabel.TextSize = 12
    infoLabel.Font = Enum.Font.Gotham
    infoLabel.Parent = window
    
    return screenGui
end

-- ============================================
-- 4. FUNÇÕES DO SISTEMA DE VISUALIZAÇÃO
-- ============================================

local function IsValidPlayer(Player)
    if not Player then return false end
    if Player == LocalPlayer then return false end
    
    local Character = Player.Character
    if not Character then return false end
    
    local Humanoid = Character:FindFirstChild("Humanoid")
    if not Humanoid or Humanoid.Health <= 0 then return false end
    
    return true
end

-- FOV Circle
local function CreateFOVCircle()
    local PlayerGui = LocalPlayer:FindFirstChild("PlayerGui")
    if not PlayerGui then
        PlayerGui = Instance.new("ScreenGui")
        PlayerGui.Name = "PlayerGui"
        PlayerGui.Parent = LocalPlayer
    end
    
    local OldCircle = PlayerGui:FindFirstChild("FOVCircleGUI")
    if OldCircle then
        OldCircle:Destroy()
    end
    
    if not Settings.ShowFOV then return nil end
    
    local ScreenGui = Instance.new("ScreenGui")
    ScreenGui.Name = "FOVCircleGUI"
    ScreenGui.ResetOnSpawn = false
    ScreenGui.Parent = PlayerGui
    
    local CircleFrame = Instance.new("Frame")
    CircleFrame.Name = "FOVCircle"
    CircleFrame.AnchorPoint = Vector2.new(0.5, 0.5)
    CircleFrame.BackgroundTransparency = 1
    CircleFrame.BorderSizePixel = 0
    CircleFrame.Size = UDim2.new(0, Settings.FOVSize * 2, 0, Settings.FOVSize * 2)
    CircleFrame.Position = UDim2.new(0.5, 0, 0.5, 0)
    CircleFrame.Parent = ScreenGui
    
    local UIStroke = Instance.new("UIStroke")
    UIStroke.Thickness = 3
    UIStroke.Color = Color3.fromRGB(138, 43, 226)
    UIStroke.Transparency = 0.3
    UIStroke.Parent = CircleFrame
    
    local UICorner = Instance.new("UICorner")
    UICorner.CornerRadius = UDim.new(1, 0)
    UICorner.Parent = CircleFrame
    
    return CircleFrame
end

local function UpdateFOVCircle()
    if FOVCircle then
        FOVCircle.Size = UDim2.new(0, Settings.FOVSize * 2, 0, Settings.FOVSize * 2)
    end
end

-- Sistema de Highlight
local function UpdateHighlights()
    if not Settings.PlayerHighlight then
        for _, highlight in pairs(Highlights) do
            if highlight then highlight:Destroy() end
        end
        Highlights = {}
        return
    end
    
    for _, Player in ipairs(Players:GetPlayers()) do
        if IsValidPlayer(Player) and Player.Character then
            if not Highlights[Player.Name] then
                local highlight = Instance.new("Highlight")
                highlight.FillColor = Color3.fromRGB(138, 43, 226)
                highlight.FillTransparency = 0.5
                highlight.OutlineColor = Color3.fromRGB(255, 0, 255)
                highlight.OutlineTransparency = 0.3
                highlight.Parent = Player.Character
                Highlights[Player.Name] = highlight
            end
        elseif Highlights[Player.Name] then
            Highlights[Player.Name]:Destroy()
            Highlights[Player.Name] = nil
        end
    end
end

-- Sistema de Linhas
local function UpdateDirectionLines()
    if not Settings.DirectionLines then
        for _, line in pairs(DirectionLinesObj) do
            if line then line:Destroy() end
        end
        DirectionLinesObj = {}
        return
    end
    
    local LocalChar = LocalPlayer.Character
    if not LocalChar then return end
    
    local LocalRoot = LocalChar:FindFirstChild("HumanoidRootPart")
    if not LocalRoot then return end
    
    for _, Player in ipairs(Players:GetPlayers()) do
        if IsValidPlayer(Player) and Player.Character then
            local TargetRoot = Player.Character:FindFirstChild("HumanoidRootPart")
            if TargetRoot then
                if not DirectionLinesObj[Player.Name] then
                    local line = Instance.new("LineHandleAdornment")
                    line.Adornee = LocalRoot
                    line.PointA = Vector3.new(0, 1, 0)
                    line.Color3 = Color3.fromRGB(0, 255, 255)
                    line.Thickness = 2
                    line.Transparency = 0.5
                    line.AlwaysOnTop = true
                    line.Parent = LocalChar
                    DirectionLinesObj[Player.Name] = line
                end
                
                local line = DirectionLinesObj[Player.Name]
                if line then
                    line.PointB = TargetRoot.Position - LocalRoot.Position
                end
            end
        elseif DirectionLinesObj[Player.Name] then
            DirectionLinesObj[Player.Name]:Destroy()
            DirectionLinesObj[Player.Name] = nil
        end
    end
end

-- ============================================
-- 5. INTERFACE PRINCIPAL
-- ============================================

local function LoadMainInterface()
    -- Criar GUI principal
    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = "DarkAuraMain"
    screenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
    
    -- Janela principal
    local window = Instance.new("Frame")
    window.Size = UDim2.new(0, 350, 0, 500)
    window.Position = UDim2.new(0.5, -175, 0.5, -250)
    window.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
    window.BorderSizePixel = 0
    window.Parent = screenGui
    
    local windowCorner = Instance.new("UICorner")
    windowCorner.CornerRadius = UDim.new(0, 15)
    windowCorner.Parent = window
    
    -- Título da janela
    local titleBar = Instance.new("Frame")
    titleBar.Size = UDim2.new(1, 0, 0, 50)
    titleBar.BackgroundColor3 = Color3.fromRGB(138, 43, 226)
    titleBar.Parent = window
    
    local titleCorner = Instance.new("UICorner")
    titleCorner.CornerRadius = UDim.new(0, 15)
    titleCorner.Parent = titleBar
    
    local titleText = Instance.new("TextLabel")
    titleText.Text = "Dark Aura BR 🇧🇷"
    titleText.Size = UDim2.new(1, -50, 1, 0)
    titleText.Position = UDim2.new(0, 15, 0, 0)
    titleText.BackgroundTransparency = 1
    titleText.TextColor3 = Color3.fromRGB(255, 255, 255)
    titleText.TextSize = 18
    titleText.TextXAlignment = Enum.TextXAlignment.Left
    titleText.Font = Enum.Font.GothamBold
    titleText.Parent = titleBar
    
    -- Botão fechar
    local closeButton = Instance.new("TextButton")
    closeButton.Text = "✕"
    closeButton.Size = UDim2.new(0, 30, 0, 30)
    closeButton.Position = UDim2.new(1, -40, 0, 10)
    closeButton.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
    closeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    closeButton.TextSize = 18
    closeButton.Font = Enum.Font.GothamBold
    closeButton.BorderSizePixel = 0
    closeButton.Parent = titleBar
    
    local closeCorner = Instance.new("UICorner")
    closeCorner.CornerRadius = UDim.new(0, 8)
    closeCorner.Parent = closeButton
    
    closeButton.MouseButton1Click:Connect(function()
        screenGui:Destroy()
    end)
    
    -- Botão minimizar
    local minButton = Instance.new("TextButton")
    minButton.Text = "−"
    minButton.Size = UDim2.new(0, 30, 0, 30)
    minButton.Position = UDim2.new(1, -80, 0, 10)
    minButton.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
    minButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    minButton.TextSize = 2
