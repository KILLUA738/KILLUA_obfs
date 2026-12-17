-- ============================================
-- KILLUA V2 v3.1
-- Key System (KILLUA_V2HUB) + Drawing ESP + Aimlock
-- Aba VISUALS corrigida
-- ============================================

print("[KV2] === INICIANDO v3.1 ===")

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local LocalPlayer = Players.LocalPlayer
if not LocalPlayer then warn("[KV2] LocalPlayer nil"); return end
local Camera = workspace.CurrentCamera
if not Camera then warn("[KV2] Camera nil"); return end

local VALID_KEY = "KILLUA_V2HUB"

local Config = {
    Aimlock = false,
    ESP_Box = false, ESP_Line = false, ESP_Health = false, ESP_Name = false,
    FOV = 220, AimPart = "Head",
    AimlockSpeed = 0.30, WallCheck = false, TeamCheck = false,
}

-- ============ TEMA ============
local T = {
    bg           = Color3.fromRGB(8, 6, 10),
    bgPanel      = Color3.fromRGB(22, 16, 20),
    bgHeaderA    = Color3.fromRGB(10, 6, 10),
    bgHeaderB    = Color3.fromRGB(65, 10, 10),
    bgItem       = Color3.fromRGB(26, 20, 26),
    accent       = Color3.fromRGB(230, 40, 40),
    accentBright = Color3.fromRGB(255, 90, 90),
    accentDim    = Color3.fromRGB(110, 18, 18),
    text         = Color3.fromRGB(248, 248, 252),
    textDim      = Color3.fromRGB(150, 140, 150),
    textSection  = Color3.fromRGB(255, 90, 90),
    toggleOff    = Color3.fromRGB(42, 34, 42),
    knobOff      = Color3.fromRGB(140, 130, 140),
    border       = Color3.fromRGB(180, 30, 30),
    borderSoft   = Color3.fromRGB(90, 22, 22),
    green        = Color3.fromRGB(60, 220, 120),
}

-- ============ LIMPEZA ============
local ENV = (getgenv and getgenv()) or _G
if ENV._KV2_Conns then
    for _, c in pairs(ENV._KV2_Conns) do pcall(function() c:Disconnect() end) end
end
if ENV._KV2_Drawings then
    for _, d in pairs(ENV._KV2_Drawings) do
        if type(d) == "table" then
            for _, o in pairs(d) do
                if o and o.Remove then pcall(function() o:Remove() end) end
            end
        end
    end
end
ENV._KV2_Conns = {}
ENV._KV2_Drawings = {}

pcall(function()
    if game.CoreGui then
        local old = game.CoreGui:FindFirstChild("KILLUA_V2_UI")
        if old then old:Destroy() end
    end
end)
pcall(function()
    local pg = LocalPlayer:FindFirstChild("PlayerGui")
    if pg then
        local old = pg:FindFirstChild("KILLUA_V2_UI")
        if old then old:Destroy() end
    end
end)

-- ============ SCREENGUI ============
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "KILLUA_V2_UI"
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

local parented, parentName = false, "none"
if gethui then
    pcall(function()
        ScreenGui.Parent = gethui()
        if ScreenGui.Parent then parented = true; parentName = "gethui" end
    end)
end
if not parented then
    pcall(function()
        ScreenGui.Parent = game:GetService("CoreGui")
        if ScreenGui.Parent then parented = true; parentName = "CoreGui" end
    end)
end
if not parented then
    pcall(function()
        ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui", 3)
        if ScreenGui.Parent then parented = true; parentName = "PlayerGui" end
    end)
end
if not parented then warn("[KV2] ERRO: nao consegui parentear"); return end
print("[KV2] UI parented -> " .. parentName)

-- ============ HELPERS UI ============
local function corner(o, r)
    local c = Instance.new("UICorner"); c.CornerRadius = r or UDim.new(1, 0); c.Parent = o
end
local function stroke(o, c, t)
    local s = Instance.new("UIStroke"); s.Color = c or T.border; s.Thickness = t or 2; s.Parent = o
end
local function makeDraggable(gui, area)
    local dragging, dragStart, startPos
    area.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1
           or i.UserInputType == Enum.UserInputType.Touch then
            dragging = true; dragStart = i.Position; startPos = gui.Position
            local conn
            conn = i.Changed:Connect(function()
                if i.UserInputState == Enum.UserInputState.End then
                    dragging = false; conn:Disconnect()
                end
            end)
        end
    end)
    area.InputChanged:Connect(function(i)
        if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement
           or i.UserInputType == Enum.UserInputType.Touch) then
            local d = i.Position - dragStart
            gui.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X,
                                     startPos.Y.Scale, startPos.Y.Offset + d.Y)
        end
    end)
end

-- ============ VIEWPORT ============
local vpSize = Camera.ViewportSize
local WIN_W = math.min(560, math.max(320, vpSize.X - 40))
local WIN_H = math.min(360, math.max(280, vpSize.Y - 120))

-- ============ FOV CIRCLE ============
local FovFrame = Instance.new("Frame")
FovFrame.AnchorPoint = Vector2.new(0.5, 0.5)
FovFrame.Position = UDim2.new(0.5, 0, 0.5, 0)
FovFrame.BackgroundTransparency = 1
FovFrame.BorderSizePixel = 0
FovFrame.Visible = false
FovFrame.Active = false
FovFrame.Parent = ScreenGui
FovFrame.ZIndex = 2
corner(FovFrame)
local fovStroke = Instance.new("UIStroke")
fovStroke.Color = T.accentBright
fovStroke.Thickness = 2
fovStroke.Transparency = 0.3
fovStroke.Parent = FovFrame

-- ============ KEY SYSTEM ============
local KEY_W = math.min(400, math.max(280, vpSize.X - 40))
local KEY_H = 220

local KeyFrame = Instance.new("Frame")
KeyFrame.Name = "KeyFrame"
KeyFrame.Size = UDim2.new(0, KEY_W, 0, KEY_H)
KeyFrame.Position = UDim2.new(0.5, -KEY_W / 2, 0.5, -KEY_H / 2 - 60)
KeyFrame.BackgroundColor3 = T.bg
KeyFrame.BorderSizePixel = 0
KeyFrame.Active = true
KeyFrame.Parent = ScreenGui
KeyFrame.ZIndex = 30
corner(KeyFrame, UDim.new(0, 16))
stroke(KeyFrame, T.accent, 2)

local keyHeader = Instance.new("Frame")
keyHeader.Size = UDim2.new(1, 0, 0, 52)
keyHeader.BackgroundColor3 = T.bgHeaderA
keyHeader.BorderSizePixel = 0
keyHeader.Parent = KeyFrame
keyHeader.ZIndex = 31
corner(keyHeader, UDim.new(0, 16))

local keyHeaderFix = Instance.new("Frame")
keyHeaderFix.Size = UDim2.new(1, 0, 0, 14)
keyHeaderFix.Position = UDim2.new(0, 0, 1, -14)
keyHeaderFix.BackgroundColor3 = T.bgHeaderA
keyHeaderFix.BorderSizePixel = 0
keyHeaderFix.Parent = keyHeader
keyHeaderFix.ZIndex = 31

local keyGrad = Instance.new("UIGradient")
keyGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, T.bgHeaderA),
    ColorSequenceKeypoint.new(0.5, Color3.fromRGB(30, 8, 8)),
    ColorSequenceKeypoint.new(1, T.bgHeaderB),
})
keyGrad.Rotation = 20
keyGrad.Parent = keyHeader

local keyLogo = Instance.new("Frame")
keyLogo.Size = UDim2.new(0, 28, 0, 28)
keyLogo.Position = UDim2.new(0, 14, 0.5, -14)
keyLogo.BackgroundColor3 = T.accent
keyLogo.BorderSizePixel = 0
keyLogo.Parent = keyHeader
keyLogo.ZIndex = 32
corner(keyLogo, UDim.new(0, 7))
stroke(keyLogo, T.accentBright, 1)

local keyLogoLbl = Instance.new("TextLabel")
keyLogoLbl.Size = UDim2.new(1, 0, 1, 0)
keyLogoLbl.BackgroundTransparency = 1
keyLogoLbl.Text = "K"
keyLogoLbl.TextColor3 = T.text
keyLogoLbl.TextSize = 16
keyLogoLbl.Font = Enum.Font.GothamBlack
keyLogoLbl.Parent = keyLogo
keyLogoLbl.ZIndex = 32

local keyTitle = Instance.new("TextLabel")
keyTitle.Size = UDim2.new(1, -70, 0, 22)
keyTitle.Position = UDim2.new(0, 50, 0, 6)
keyTitle.BackgroundTransparency = 1
keyTitle.Text = "KILLUA V2 — KEY"
keyTitle.TextColor3 = T.text
keyTitle.TextSize = 15
keyTitle.Font = Enum.Font.GothamBlack
keyTitle.TextXAlignment = Enum.TextXAlignment.Left
keyTitle.Parent = keyHeader
keyTitle.ZIndex = 32

local keySub = Instance.new("TextLabel")
keySub.Size = UDim2.new(1, -70, 0, 12)
keySub.Position = UDim2.new(0, 50, 0, 28)
keySub.BackgroundTransparency = 1
keySub.Text = "Insira a key para liberar o hub"
keySub.TextColor3 = T.textDim
keySub.TextSize = 10
keySub.Font = Enum.Font.Gotham
keySub.TextXAlignment = Enum.TextXAlignment.Left
keySub.Parent = keyHeader
keySub.ZIndex = 32

local keyUnderline = Instance.new("Frame")
keyUnderline.Size = UDim2.new(1, 0, 0, 2)
keyUnderline.Position = UDim2.new(0, 0, 1, -2)
keyUnderline.BackgroundColor3 = T.accent
keyUnderline.BorderSizePixel = 0
keyUnderline.Parent = keyHeader
keyUnderline.ZIndex = 32

local keyBox = Instance.new("TextBox")
keyBox.Size = UDim2.new(1, -36, 0, 40)
keyBox.Position = UDim2.new(0, 18, 0, 68)
keyBox.BackgroundColor3 = T.bgItem
keyBox.BorderSizePixel = 0
keyBox.Text = ""
keyBox.PlaceholderText = "Digite a Key aqui..."
keyBox.PlaceholderColor3 = T.textDim
keyBox.TextColor3 = T.text
keyBox.TextSize = 14
keyBox.Font = Enum.Font.GothamMedium
keyBox.ClearTextOnFocus = false
keyBox.Parent = KeyFrame
keyBox.ZIndex = 32
corner(keyBox, UDim.new(0, 10))
stroke(keyBox, T.borderSoft, 1)

local keyStatus = Instance.new("TextLabel")
keyStatus.Size = UDim2.new(1, -36, 0, 18)
keyStatus.Position = UDim2.new(0, 18, 0, 112)
keyStatus.BackgroundTransparency = 1
keyStatus.Text = "Aguardando key..."
keyStatus.TextColor3 = T.textDim
keyStatus.TextSize = 12
keyStatus.Font = Enum.Font.Gotham
keyStatus.TextXAlignment = Enum.TextXAlignment.Left
keyStatus.Parent = KeyFrame
keyStatus.ZIndex = 32

local keyBtn = Instance.new("TextButton")
keyBtn.Size = UDim2.new(1, -36, 0, 38)
keyBtn.Position = UDim2.new(0, 18, 0, 142)
keyBtn.BackgroundColor3 = T.accent
keyBtn.BorderSizePixel = 0
keyBtn.Text = "VERIFICAR KEY"
keyBtn.TextColor3 = T.text
keyBtn.TextSize = 14
keyBtn.Font = Enum.Font.GothamBold
keyBtn.AutoButtonColor = false
keyBtn.Parent = KeyFrame
keyBtn.ZIndex = 32
corner(keyBtn, UDim.new(0, 10))
stroke(keyBtn, T.accentBright, 1)

-- ============ BOTÃO FLUTUANTE ============
local ToggleBtn = Instance.new("TextButton")
ToggleBtn.Size = UDim2.new(0, 52, 0, 52)
ToggleBtn.Position = UDim2.new(0, 20, 0.5, -26)
ToggleBtn.BackgroundColor3 = T.bgPanel
ToggleBtn.BorderSizePixel = 0
ToggleBtn.Text = "K"
ToggleBtn.TextColor3 = T.text
ToggleBtn.TextSize = 24
ToggleBtn.Font = Enum.Font.GothamBlack
ToggleBtn.AutoButtonColor = false
ToggleBtn.Visible = false
ToggleBtn.Parent = ScreenGui
ToggleBtn.ZIndex = 20
corner(ToggleBtn); stroke(ToggleBtn, T.accent, 2)
makeDraggable(ToggleBtn, ToggleBtn)

-- ============ JANELA PRINCIPAL ============
local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, WIN_W, 0, WIN_H)
MainFrame.Position = UDim2.new(0.5, -WIN_W / 2, 0.5, -WIN_H / 2)
MainFrame.BackgroundColor3 = T.bg
MainFrame.BorderSizePixel = 0
MainFrame.Visible = false
MainFrame.ClipsDescendants = true
MainFrame.Parent = ScreenGui
MainFrame.ZIndex = 10
corner(MainFrame, UDim.new(0, 14))
stroke(MainFrame, T.accent, 2)

local HEADER_H = 50
local Header = Instance.new("Frame")
Header.Size = UDim2.new(1, 0, 0, HEADER_H)
Header.BackgroundColor3 = T.bgHeaderA
Header.BorderSizePixel = 0
Header.Parent = MainFrame
Header.ZIndex = 11
corner(Header, UDim.new(0, 14))

local headerFix = Instance.new("Frame")
headerFix.Size = UDim2.new(1, 0, 0, 14)
headerFix.Position = UDim2.new(0, 0, 1, -14)
headerFix.BackgroundColor3 = T.bgHeaderA
headerFix.BorderSizePixel = 0
headerFix.Parent = Header
headerFix.ZIndex = 11

local grad = Instance.new("UIGradient")
grad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, T.bgHeaderA),
    ColorSequenceKeypoint.new(0.55, Color3.fromRGB(28, 8, 8)),
    ColorSequenceKeypoint.new(1, T.bgHeaderB),
})
grad.Rotation = 15
grad.Parent = Header

local logoBadge = Instance.new("Frame")
logoBadge.Size = UDim2.new(0, 28, 0, 28)
logoBadge.Position = UDim2.new(0, 14, 0.5, -14)
logoBadge.BackgroundColor3 = T.accent
logoBadge.BorderSizePixel = 0
logoBadge.Parent = Header
logoBadge.ZIndex = 12
corner(logoBadge, UDim.new(0, 7))
stroke(logoBadge, T.accentBright, 1)

local logoLbl = Instance.new("TextLabel")
logoLbl.Size = UDim2.new(1, 0, 1, 0)
logoLbl.BackgroundTransparency = 1
logoLbl.Text = "K"
logoLbl.TextColor3 = T.text
logoLbl.TextSize = 16
logoLbl.Font = Enum.Font.GothamBlack
logoLbl.Parent = logoBadge
logoLbl.ZIndex = 12

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(0, 180, 0, 20)
Title.Position = UDim2.new(0, 50, 0, 5)
Title.BackgroundTransparency = 1
Title.Text = "KILLUA V2"
Title.TextColor3 = T.text
Title.TextSize = 17
Title.Font = Enum.Font.GothamBlack
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = Header
Title.ZIndex = 12
stroke(Title, T.accent, 1)

local SubTitle = Instance.new("TextLabel")
SubTitle.Size = UDim2.new(0, 180, 0, 12)
SubTitle.Position = UDim2.new(0, 50, 0, 27)
SubTitle.BackgroundTransparency = 1
SubTitle.Text = "Prison Life • v3.1"
SubTitle.TextColor3 = T.textDim
SubTitle.TextSize = 10
SubTitle.Font = Enum.Font.Gotham
SubTitle.TextXAlignment = Enum.TextXAlignment.Left
SubTitle.Parent = Header
SubTitle.ZIndex = 12

makeDraggable(MainFrame, Header)

local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 26, 0, 26)
CloseBtn.Position = UDim2.new(1, -36, 0.5, -13)
CloseBtn.BackgroundColor3 = T.accent
CloseBtn.BorderSizePixel = 0
CloseBtn.Text = "×"
CloseBtn.TextColor3 = T.text
CloseBtn.TextSize = 18
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.AutoButtonColor = false
CloseBtn.Parent = Header
CloseBtn.ZIndex = 12
corner(CloseBtn, UDim.new(0, 8))
stroke(CloseBtn, T.accentBright, 1)

-- ============ TAB BAR (SEM UIListLayout! posições manuais) ============
local TABBAR_H = 40
local TabBar = Instance.new("Frame")
TabBar.Size = UDim2.new(1, 0, 0, TABBAR_H)
TabBar.Position = UDim2.new(0, 0, 0, HEADER_H)
TabBar.BackgroundColor3 = Color3.fromRGB(14, 10, 14)
TabBar.BorderSizePixel = 0
TabBar.Parent = MainFrame
TabBar.ZIndex = 11

local tabSep = Instance.new("Frame")
tabSep.Size = UDim2.new(1, 0, 0, 1)
tabSep.Position = UDim2.new(0, 0, 1, -1)
tabSep.BackgroundColor3 = T.border
tabSep.BackgroundTransparency = 0.5
tabSep.BorderSizePixel = 0
tabSep.Parent = TabBar
tabSep.ZIndex = 14

-- ============ CONTEÚDO ============
local ContentArea = Instance.new("Frame")
ContentArea.Size = UDim2.new(1, 0, 1, -(HEADER_H + TABBAR_H))
ContentArea.Position = UDim2.new(0, 0, 0, HEADER_H + TABBAR_H)
ContentArea.BackgroundTransparency = 1
ContentArea.BorderSizePixel = 0
ContentArea.Parent = MainFrame
ContentArea.ZIndex = 11

local Pages = {}
local function createPage(name)
    local page = Instance.new("ScrollingFrame")
    page.Name = name
    page.Size = UDim2.new(1, -12, 1, -8)
    page.Position = UDim2.new(0, 6, 0, 4)
    page.BackgroundTransparency = 1
    page.BorderSizePixel = 0
    page.ScrollBarThickness = 3
    page.ScrollBarImageColor3 = T.accent
    page.CanvasSize = UDim2.new(0, 0, 0, 0)
    page.Visible = false
    page.Active = true
    page.Parent = ContentArea
    page.ZIndex = 12

    local ll = Instance.new("UIListLayout")
    ll.Padding = UDim.new(0, 6)
    ll.SortOrder = Enum.SortOrder.LayoutOrder
    ll.Parent = page

    local pad = Instance.new("UIPadding")
    pad.PaddingRight = UDim.new(0, 6)
    pad.PaddingBottom = UDim.new(0, 6)
    pad.Parent = page

    ll:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
        page.CanvasSize = UDim2.new(0, 0, 0, ll.AbsoluteContentSize.Y + 12)
    end)
    Pages[name] = page
    return page
end

-- ============ COMPONENTES ============
local function createSection(page, text)
    local f = Instance.new("Frame")
    f.Size = UDim2.new(1, 0, 0, 22)
    f.BackgroundTransparency = 1
    f.Parent = page
    f.ZIndex = 12

    local bar = Instance.new("Frame")
    bar.Size = UDim2.new(0, 3, 0, 14)
    bar.Position = UDim2.new(0, 0, 0.5, -7)
    bar.BackgroundColor3 = T.accent
    bar.BorderSizePixel = 0
    bar.Parent = f
    bar.ZIndex = 12
    corner(bar, UDim.new(1, 0))

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, -12, 1, 0)
    lbl.Position = UDim2.new(0, 12, 0, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = text
    lbl.TextColor3 = T.textSection
    lbl.TextSize = 11
    lbl.Font = Enum.Font.GothamBold
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = f
    lbl.ZIndex = 12
end

local function createToggle(page, name, def, cb)
    local f = Instance.new("Frame")
    f.Size = UDim2.new(1, 0, 0, 40)
    f.BackgroundColor3 = T.bgItem
    f.BorderSizePixel = 0
    f.Parent = page
    f.ZIndex = 12
    corner(f, UDim.new(0, 8))
    stroke(f, T.borderSoft, 1)

    local l = Instance.new("TextLabel")
    l.Size = UDim2.new(1, -70, 1, 0)
    l.Position = UDim2.new(0, 12, 0, 0)
    l.BackgroundTransparency = 1
    l.Text = name
    l.TextColor3 = T.text
    l.TextSize = 13
    l.Font = Enum.Font.Gotham
    l.TextXAlignment = Enum.TextXAlignment.Left
    l.Parent = f
    l.ZIndex = 13

    local b = Instance.new("TextButton")
    b.Size = UDim2.new(0, 46, 0, 22)
    b.Position = UDim2.new(1, -56, 0.5, -11)
    b.BackgroundColor3 = T.toggleOff
    b.BorderSizePixel = 0
    b.Text = ""
    b.AutoButtonColor = false
    b.Parent = f
    b.ZIndex = 13
    corner(b); stroke(b, T.borderSoft, 1)

    local ind = Instance.new("Frame")
    ind.Size = UDim2.new(0, 18, 0, 18)
    ind.Position = UDim2.new(0, 2, 0.5, -9)
    ind.BackgroundColor3 = T.knobOff
    ind.BorderSizePixel = 0
    ind.Parent = b
    ind.ZIndex = 14
    corner(ind)

    local st = def or false
    if st then
        b.BackgroundColor3 = T.accent
        ind.Position = UDim2.new(1, -20, 0.5, -9)
        ind.BackgroundColor3 = T.text
    end

    b.MouseButton1Click:Connect(function()
        st = not st
        if st then
            TweenService:Create(b, TweenInfo.new(0.2), {BackgroundColor3 = T.accent}):Play()
            TweenService:Create(ind, TweenInfo.new(0.2), {
                Position = UDim2.new(1, -20, 0.5, -9),
                BackgroundColor3 = T.text,
            }):Play()
        else
            TweenService:Create(b, TweenInfo.new(0.2), {BackgroundColor3 = T.toggleOff}):Play()
            TweenService:Create(ind, TweenInfo.new(0.2), {
                Position = UDim2.new(0, 2, 0.5, -9),
                BackgroundColor3 = T.knobOff,
            }):Play()
        end
        if cb then cb(st) end
    end)
end

local function createSlider(page, name, min, max, def, cb)
    local f = Instance.new("Frame")
    f.Size = UDim2.new(1, 0, 0, 52)
    f.BackgroundColor3 = T.bgItem
    f.BorderSizePixel = 0
    f.Parent = page
    f.ZIndex = 12
    corner(f, UDim.new(0, 8))
    stroke(f, T.borderSoft, 1)

    local l = Instance.new("TextLabel")
    l.Size = UDim2.new(1, -60, 0, 20)
    l.Position = UDim2.new(0, 12, 0, 5)
    l.BackgroundTransparency = 1
    l.Text = name
    l.TextColor3 = T.text
    l.TextSize = 13
    l.Font = Enum.Font.Gotham
    l.TextXAlignment = Enum.TextXAlignment.Left
    l.Parent = f
    l.ZIndex = 13

    local valLbl = Instance.new("TextLabel")
    valLbl.Size = UDim2.new(0, 44, 0, 20)
    valLbl.Position = UDim2.new(1, -56, 0, 5)
    valLbl.BackgroundTransparency = 1
    valLbl.Text = tostring(def)
    valLbl.TextColor3 = T.accentBright
    valLbl.TextSize = 13
    valLbl.Font = Enum.Font.GothamBold
    valLbl.TextXAlignment = Enum.TextXAlignment.Right
    valLbl.Parent = f
    valLbl.ZIndex = 13

    local bar = Instance.new("Frame")
    bar.Size = UDim2.new(1, -24, 0, 5)
    bar.Position = UDim2.new(0, 12, 0, 34)
    bar.BackgroundColor3 = T.toggleOff
    bar.BorderSizePixel = 0
    bar.Parent = f
    bar.ZIndex = 13
    corner(bar)

    local fill = Instance.new("Frame")
    fill.Size = UDim2.new((def - min) / (max - min), 0, 1, 0)
    fill.BackgroundColor3 = T.accent
    fill.BorderSizePixel = 0
    fill.Parent = bar
    fill.ZIndex = 14
    corner(fill)

    local knob = Instance.new("Frame")
    knob.Size = UDim2.new(0, 14, 0, 14)
    knob.AnchorPoint = Vector2.new(0.5, 0.5)
    knob.Position = UDim2.new((def - min) / (max - min), 0, 0.5, 0)
    knob.BackgroundColor3 = T.accentBright
    knob.BorderSizePixel = 0
    knob.Parent = bar
    knob.ZIndex = 15
    corner(knob); stroke(knob, T.text, 1.5)

    local dragging = false
    local function upd(x)
        local rel = math.clamp((x - bar.AbsolutePosition.X) / math.max(bar.AbsoluteSize.X, 1), 0, 1)
        local v = math.floor(min + (max - min) * rel)
        fill.Size = UDim2.new(rel, 0, 1, 0)
        knob.Position = UDim2.new(rel, 0, 0.5, 0)
        valLbl.Text = tostring(v)
        if cb then cb(v) end
    end
    bar.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1
           or i.UserInputType == Enum.UserInputType.Touch then
            dragging = true; upd(i.Position.X)
        end
    end)
    UserInputService.InputChanged:Connect(function(i)
        if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement
           or i.UserInputType == Enum.UserInputType.Touch) then
            upd(i.Position.X)
        end
    end)
    UserInputService.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1
           or i.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
end

-- ============ ABAS (posições manuais — SEM conflito) ============
local tabs = {}
local activeTab = nil

local function switchTab(name)
    if activeTab == name then return end
    for tabName, data in pairs(tabs) do
        local isActive = (tabName == name)
        if Pages[tabName] then Pages[tabName].Visible = isActive end
        TweenService:Create(data.btn, TweenInfo.new(0.18), {
            BackgroundColor3 = isActive and T.accent or Color3.fromRGB(24, 18, 24),
        }):Play()
        data.lbl.TextColor3 = isActive and T.text or T.textDim
        data.ind.Visible = isActive
    end
    activeTab = name
    print("[KV2] Aba -> " .. name)
end

local function createTabButton(name, icon, label, xScale, xOffset)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0.5, -12, 1, -8)
    btn.Position = UDim2.new(xScale, xOffset, 0, 4)
    btn.BackgroundColor3 = Color3.fromRGB(24, 18, 24)
    btn.BorderSizePixel = 0
    btn.Text = ""
    btn.AutoButtonColor = false
    btn.Parent = TabBar
    btn.ZIndex = 12
    corner(btn, UDim.new(0, 6))

    local ind = Instance.new("Frame")
    ind.Size = UDim2.new(0, 24, 0, 2)
    ind.Position = UDim2.new(0.5, -12, 1, -2)
    ind.AnchorPoint = Vector2.new(0, 1)
    ind.BackgroundColor3 = T.text
    ind.BorderSizePixel = 0
    ind.Visible = false
    ind.Parent = btn
    ind.ZIndex = 14
    corner(ind)

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, 0, 1, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = icon .. "  " .. label
    lbl.TextColor3 = T.textDim
    lbl.TextSize = 12
    lbl.Font = Enum.Font.GothamBold
    lbl.Parent = btn
    lbl.ZIndex = 13

    tabs[name] = { btn = btn, lbl = lbl, ind = ind }
    btn.MouseButton1Click:Connect(function() switchTab(name) end)
end

createPage("aimlock")
createPage("visuals")

-- AIMLOCK: 0 → 0.5 | VISUALS: 0.5 → 1
createTabButton("aimlock", "◎", "AIMLOCK", 0, 6)
createTabButton("visuals", "◉", "VISUALS", 0.5, 6)

createSection(Pages.aimlock, "AIM ASSIST")
createToggle(Pages.aimlock, "Aimlock", false, function(v) Config.Aimlock = v end)
createSlider(Pages.aimlock, "Aimlock Speed", 10, 100, 30, function(v) Config.AimlockSpeed = v / 100 end)
createSlider(Pages.aimlock, "FOV (centro)", 50, 600, 220, function(v) Config.FOV = v end)
createSection(Pages.aimlock, "FILTROS")
createToggle(Pages.aimlock, "Wall Check", false, function(v) Config.WallCheck = v end)
createToggle(Pages.aimlock, "Team Check", false, function(v) Config.TeamCheck = v end)

createSection(Pages.visuals, "ESP  (Polícia azul • Criminal vermelho • Inmate laranja)")
createToggle(Pages.visuals, "ESP Caixa", false, function(v) Config.ESP_Box = v end)
createToggle(Pages.visuals, "ESP Linha", false, function(v) Config.ESP_Line = v end)
createToggle(Pages.visuals, "ESP Vida", false, function(v) Config.ESP_Health = v end)
createToggle(Pages.visuals, "ESP Nome + Time", false, function(v) Config.ESP_Name = v end)

switchTab("aimlock")

-- ============ ABRIR/FECHAR ============
local isOpen = false
local function setOpen(v)
    isOpen = v
    MainFrame.Visible = v
    if ToggleBtn.Visible then
        TweenService:Create(ToggleBtn, TweenInfo.new(0.2), {
            BackgroundColor3 = v and T.accent or T.bgPanel,
        }):Play()
    end
end
ToggleBtn.MouseButton1Click:Connect(function() setOpen(not isOpen) end)
CloseBtn.MouseButton1Click:Connect(function() setOpen(false) end)

-- ============ KEY VALIDATION ============
local verified = ENV._KV2_Verified == true

local function verifyKey()
    local typed = (keyBox.Text or ""):upper():gsub("%s+", "")
    if typed == VALID_KEY then
        verified = true
        ENV._KV2_Verified = true
        keyStatus.Text = "Key correta! Liberando hub..."
        keyStatus.TextColor3 = T.green
        keyBtn.BackgroundColor3 = T.green
        task.wait(0.35)
        KeyFrame:Destroy()
        ToggleBtn.Visible = true
        setOpen(true)
        print("[KV2] Key validada")
    else
        keyStatus.Text = "Key incorreta! Tente novamente."
        keyStatus.TextColor3 = T.accentBright
        keyBox.Text = ""
        local orig = KeyFrame.Position
        for i = 1, 6 do
            local off = (i % 2 == 0) and 10 or -10
            TweenService:Create(KeyFrame, TweenInfo.new(0.05), {
                Position = orig + UDim2.new(0, off, 0, 0)
            }):Play()
            task.wait(0.05)
        end
        KeyFrame.Position = orig
    end
end

keyBtn.MouseButton1Click:Connect(verifyKey)
keyBox.FocusLost:Connect(function(enterPressed)
    if enterPressed then verifyKey() end
end)

if verified then
    KeyFrame:Destroy()
    ToggleBtn.Visible = true
else
    ToggleBtn.Visible = false
end

-- ============ IS UI OPEN ============
local function isUIOpen()
    if MainFrame.Visible then return true end
    if KeyFrame and KeyFrame.Parent and KeyFrame.Visible then return true end
    return false
end

-- ============ GAME HELPERS ============
local function getHum(c)
    if not c then return nil end
    local h = c:FindFirstChildOfClass("Humanoid")
    return (h and h.Health > 0) and h or nil
end
local function getAimPart(c)
    if not c then return nil end
    return c:FindFirstChild(Config.AimPart)
        or c:FindFirstChild("Head")
        or c:FindFirstChild("HumanoidRootPart")
end
local function hasLOS(part)
    local origin = Camera.CFrame.Position
    local dir = part.Position - origin
    local p = RaycastParams.new()
    p.FilterDescendantsInstances = {LocalPlayer.Character, Camera}
    p.FilterType = Enum.RaycastFilterType.Exclude
    local r = workspace:Raycast(origin, dir, p)
    if not r then return true end
    return r.Instance:IsDescendantOf(part.Parent)
end
local function isSameTeam(player)
    if player == LocalPlayer then return true end
    if LocalPlayer.Team and player.Team then
        return LocalPlayer.Team == player.Team
    end
    if LocalPlayer.TeamColor and player.TeamColor then
        return LocalPlayer.TeamColor == player.TeamColor
    end
    if not LocalPlayer.Team and not player.Team then return true end
    return false
end

local TEAM_COLORS = {
    Guards = Color3.fromRGB(60, 140, 255),
    Police = Color3.fromRGB(60, 140, 255),
    Criminals = Color3.fromRGB(255, 60, 60),
    Criminal = Color3.fromRGB(255, 60, 60),
    Inmates = Color3.fromRGB(255, 165, 0),
    Inmate = Color3.fromRGB(255, 165, 0),
    Prisoners = Color3.fromRGB(255, 165, 0),
    Neutral = Color3.fromRGB(200, 200, 200),
}
local function getTeamColor(player)
    local team = player.Team
    if team then
        local n = team.Name
        if TEAM_COLORS[n] then return TEAM_COLORS[n] end
        for key, col in pairs(TEAM_COLORS) do
            if n:lower():find(key:lower(), 1, true) then return col end
        end
        if team.TeamColor then return team.TeamColor.Color end
    end
    if player.TeamColor then return player.TeamColor.Color end
    return Color3.fromRGB(200, 200, 200)
end

local function getClosest()
    local center = Camera.ViewportSize / 2
    local closest, minD = nil, Config.FOV
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character then
            local hum = getHum(p.Character)
            if hum then
                local skip = false
                if Config.TeamCheck and isSameTeam(p) then skip = true end
                if not skip then
                    local part = getAimPart(p.Character)
                    if part then
                        local sp, on = Camera:WorldToViewportPoint(part.Position)
                        if on and sp.Z > 0 then
                            local d = (Vector2.new(sp.X, sp.Y) - center).Magnitude
                            if d < minD and (not Config.WallCheck or hasLOS(part)) then
                                minD = d; closest = p
                            end
                        end
                    end
                end
            end
        end
    end
    return closest
end

-- ============ AIMLOCK ============
table.insert(ENV._KV2_Conns, RunService.RenderStepped:Connect(function()
    if not verified then return end
    if isUIOpen() then return end
    if not Config.Aimlock then return end
    local t = getClosest()
    if t and t.Character then
        local part = getAimPart(t.Character)
        if part then
            local cur = Camera.CFrame
            local want = CFrame.new(cur.Position, part.Position)
            Camera.CFrame = cur:Lerp(want, Config.AimlockSpeed)
        end
    end
end))

-- ============ FOV UPDATE ============
table.insert(ENV._KV2_Conns, RunService.RenderStepped:Connect(function()
    FovFrame.Visible = verified and Config.Aimlock and not isUIOpen()
    if FovFrame.Visible then
        FovFrame.Size = UDim2.new(0, Config.FOV * 2, 0, Config.FOV * 2)
    end
end))

-- ============ DRAWING API ============
local function findDrawing()
    local ok, d = pcall(function() return Drawing end)
    if ok and d then return d end
    if getgenv then
        ok, d = pcall(function() return getgenv().Drawing end)
        if ok and d then return d end
    end
    if syn then
        ok, d = pcall(function() return syn.Drawing end)
        if ok and d then return d end
    end
    return nil
end
local DrawingLib = findDrawing()
local drawingOK = false
if DrawingLib then
    drawingOK = pcall(function()
        local t = DrawingLib.new("Line"); t:Remove()
    end)
end
print("[KV2] Drawing: " .. tostring(drawingOK))

local espCache = {}
ENV._KV2_Drawings = espCache

local function getESP(p)
    if espCache[p] then return espCache[p] end
    if not DrawingLib then return nil end
    local d = {
        box = DrawingLib.new("Square"),
        line = DrawingLib.new("Line"),
        hbBg = DrawingLib.new("Square"),
        hbFill = DrawingLib.new("Square"),
        name = DrawingLib.new("Text"),
    }
    d.box.Thickness = 1.5; d.box.Filled = false; d.box.Visible = false
    d.line.Thickness = 1.5; d.line.Visible = false
    d.hbBg.Color = Color3.fromRGB(20, 20, 30); d.hbBg.Filled = true; d.hbBg.Visible = false
    d.hbFill.Filled = true; d.hbFill.Visible = false
    d.name.Color = Color3.fromRGB(255, 255, 255)
    d.name.Size = 13; d.name.Center = true; d.name.Outline = true
    d.name.Visible = false
    espCache[p] = d
    return d
end

local function hideESP(p)
    local d = espCache[p]
    if d then
        pcall(function()
            d.box.Visible = false; d.line.Visible = false
            d.hbBg.Visible = false; d.hbFill.Visible = false; d.name.Visible = false
        end)
    end
end

local function hideAllESP()
    for p, _ in pairs(espCache) do hideESP(p) end
end

if drawingOK then
    table.insert(ENV._KV2_Conns, RunService.RenderStepped:Connect(function()
        if not verified or isUIOpen() then
            hideAllESP()
            return
        end
        local anyOn = Config.ESP_Box or Config.ESP_Line or Config.ESP_Health or Config.ESP_Name
        if not anyOn then
            hideAllESP()
            return
        end
        local vp = Camera.ViewportSize
        for _, p in ipairs(Players:GetPlayers()) do
            if p ~= LocalPlayer then
                local char = p.Character
                local hum = getHum(char)
                local hrp = char and char:FindFirstChild("HumanoidRootPart")
                if hum and hrp then
                    local head = char:FindFirstChild("Head")
                    local topWorld = (head and head.Position) or (hrp.Position + Vector3.new(0, 2, 0))
                    local botWorld = hrp.Position - Vector3.new(0, 3, 0)
                    local spTop, on1 = Camera:WorldToViewportPoint(topWorld)
                    local spBot, on2 = Camera:WorldToViewportPoint(botWorld)
                    local valid = on1 and on2 and spTop.Z > 0 and spBot.Z > 0
                    local height = valid and math.abs(spBot.Y - spTop.Y) or 0
                    if valid and height >= 8 then
                        local d = getESP(p)
                        if d then
                            local teamColor = getTeamColor(p)
                            local width = height * 0.55
                            local x = spTop.X - width / 2
                            local y = spTop.Y
                            if Config.ESP_Box then
                                d.box.Color = teamColor
                                d.box.Position = Vector2.new(x, y)
                                d.box.Size = Vector2.new(width, height)
                                d.box.Visible = true
                            else d.box.Visible = false end
                            if Config.ESP_Line then
                                d.line.Color = teamColor
                                d.line.From = Vector2.new(vp.X / 2, vp.Y)
                                d.line.To = Vector2.new(spTop.X, y + height)
                                d.line.Visible = true
                            else d.line.Visible = false end
                            if Config.ESP_Health then
                                local ratio = math.clamp(hum.Health / hum.MaxHealth, 0, 1)
                                local bw = 4
                                local bx = x - bw - 4
                                d.hbBg.Position = Vector2.new(bx, y)
                                d.hbBg.Size = Vector2.new(bw, height)
                                d.hbBg.Visible = true
                                d.hbFill.Position = Vector2.new(bx, y + height * (1 - ratio))
                                d.hbFill.Size = Vector2.new(bw, height * ratio)
                                d.hbFill.Color = teamColor
                                d.hbFill.Visible = true
                            else
                                d.hbBg.Visible = false; d.hbFill.Visible = false
                            end
                            if Config.ESP_Name then
                                local teamName = p.Team and p.Team.Name or "?"
                                d.name.Text = p.Name .. " [" .. teamName .. "]"
                                d.name.Color = teamColor
                                d.name.Position = Vector2.new(spTop.X, y - 16)
                                d.name.Visible = true
                            else d.name.Visible = false end
                        end
                    else hideESP(p) end
                else hideESP(p) end
            end
        end
    end))
end

Players.PlayerRemoving:Connect(function(p)
    if espCache[p] then
        for _, o in pairs(espCache[p]) do pcall(function() o:Remove() end) end
        espCache[p] = nil
    end
end)

print("[KV2] === OK v3.1 === Parent=" .. parentName .. " | Drawing=" .. tostring(drawingOK))
