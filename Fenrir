-- ============================================================
--  Fenrir - Obsidian UI (doihiベース カスタム版)
--  Home / Defence / Target / Server(+Ultimate Packet Lag v3) / Player / Keybinds
-- ============================================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TeleportService = game:GetService("TeleportService")
local MarketplaceService = game:GetService("MarketplaceService")
local HttpService = game:GetService("HttpService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local SoundService = game:GetService("SoundService")
local UserInputService = game:GetService("UserInputService")
local StarterGui = game:GetService("StarterGui")
local ContextActionService = game:GetService("ContextActionService")
local localPlayer = Players.LocalPlayer

local function GetPacketPingMs()
    local ok, val = pcall(function()
        return game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue()
    end)
    if ok and type(val) == "number" and val == val then return math.floor(val) end
    return 0
end

local TAB_WHITE = Color3.fromRGB(255, 255, 255)
local WINDOW_ICON_ID = 13801716261

local GameName = game.Name
pcall(function()
    local info = MarketplaceService:GetProductInfo(game.PlaceId)
    if info and info.Name then GameName = info.Name end
end)

local startTime = tick()

task.spawn(function()
    pcall(function()
        local sound = Instance.new("Sound")
        sound.SoundId = "rbxassetid://110474453863563"
        sound.Volume = 1
        sound.Parent = SoundService
        sound:Play()
        sound.Ended:Connect(function() sound:Destroy() end)
        task.delay(10, function() if sound and sound.Parent then sound:Destroy() end end)
    end)
end)

local repo = "https://raw.githubusercontent.com/doihi/obsidian/refs/heads/main/Library.luau"
local okLoad, loadResult = pcall(function() return loadstring(game:HttpGet(repo))() end)
if not okLoad or not loadResult then
    warn("[UI] Library load failed: " .. tostring(loadResult))
    return
end
local Library = loadResult

pcall(function()
    local ok, mod = pcall(function()
        return (loadstring(game:HttpGet("https://raw.githubusercontent.com/mstudio45/lucide-roblox-direct/refs/heads/main/source.lua")) :: () -> any)()
    end)
    if ok and mod and Library.SetIconModule then Library:SetIconModule(mod) end
end)

pcall(function()
    Library.Scheme.AccentColor = Color3.fromRGB(255, 255, 255)
    Library:UpdateColorsUsingRegistry()
end)

local okWin, winResult = pcall(function()
    return Library:CreateWindow({
        Title = "[ Fenrir ]",
        Icon = WINDOW_ICON_ID,
        Footer = "private",
        Center = true,
        AutoShow = true,
        Resizable = true,
        NotifySide = "Right",
        ShowCustomCursor = true,
        CornerRadius = 14,
        ToggleKeybind = Enum.KeyCode.RightShift,
        SearchbarSize = UDim2.fromOffset(180, 0),
    })
end)
if not okWin or not winResult then
    warn("[UI] CreateWindow failed: " .. tostring(winResult))
    return
end
local Window = winResult

pcall(function() Window:SetSidebarWidth(50) end)
pcall(function()
    Library.Scheme.AccentColor = Color3.fromRGB(255, 255, 255)
    Library:UpdateColorsUsingRegistry()
end)

local MainFrame = Library.ScreenGui and Library.ScreenGui:FindFirstChild("Main")

if MainFrame then
    local searchBox, rightWrapper, topBar
    for _, v in MainFrame:GetDescendants() do
        if v:IsA("TextBox") and v.PlaceholderText == "Search" then
            searchBox = v
            rightWrapper = v.Parent
        end
    end
    if rightWrapper then topBar = rightWrapper.Parent end
    if searchBox and rightWrapper and topBar then
        searchBox.Parent = topBar
        searchBox.Size = UDim2.fromOffset(180, 32)
        searchBox.Position = UDim2.new(1, -280, 0.5, 0)
        searchBox.AnchorPoint = Vector2.new(1, 0.5)
        task.spawn(function()
            for _ = 1, 15 do
                task.wait(0.1)
                for _, v in rightWrapper:GetDescendants() do
                    if v:IsA("ImageLabel") or v:IsA("ImageButton") then
                        if v.Image == "rbxassetid://6031280882" or v.Image == "rbxassetid://6035047409" then
                            v.Visible = false
                            if v.Parent and (v.Parent:IsA("ImageButton") or v.Parent:IsA("TextButton")) then
                                v.Parent.Visible = false
                            end
                        end
                    end
                end
            end
        end)
    end
end

task.spawn(function()
    task.wait(0.5)
    if not MainFrame then return end
    local newImage = "rbxassetid://" .. tostring(WINDOW_ICON_ID)
    local topBar = MainFrame:FindFirstChild("TopBar")
    if not topBar then return end
    local targets = {}
    for _, v in topBar:GetDescendants() do
        if v:IsA("ImageLabel") or v:IsA("ImageButton") then
            local sz = v.AbsoluteSize
            if sz.X >= 12 and sz.X <= 40 and sz.Y >= 12 and sz.Y <= 40 then
                table.insert(targets, v)
            end
        end
    end
    if #targets > 1 then
        table.sort(targets, function(a, b) return a.AbsolutePosition.X < b.AbsolutePosition.X end)
        targets = { targets[1] }
    end
    for _, v in ipairs(targets) do
        pcall(function()
            v.Image = newImage
            v.ImageColor3 = Color3.fromRGB(255, 255, 255)
            v.ImageTransparency = 0
            v.Visible = true
        end)
    end
    for _ = 1, 10 do
        task.wait(0.2)
        for _, v in ipairs(targets) do
            if v.Parent then
                pcall(function()
                    if v.Image ~= newImage then v.Image = newImage end
                    v.ImageColor3 = Color3.fromRGB(255, 255, 255)
                    v.Visible = true
                end)
            end
        end
    end
end)

local Tabs = {
    Home     = Window:AddTab("Home", "house"),
    Defence  = Window:AddTab("Defence", "shield"),
    Target   = Window:AddTab("Target", "target"),
    Server   = Window:AddTab("Server", "server"),
    Player   = Window:AddTab("Player", "user"),
    Keybinds = Window:AddTab("Keybinds", "keyboard"),
}

-- Home
local Greetings = Tabs.Home:AddLeftGroupbox("Greetings", "chess-queen")
local thumbnail = string.format("rbxthumb://type=AvatarBust&id=%d&w=180&h=180", localPlayer.UserId)
pcall(function()
    Greetings:AddImage("MyIcon", {
        Image = thumbnail, Height = 180,
        Color = Color3.new(1, 1, 1), Transparency = 0,
        BackgroundTransparency = 1, ScaleType = Enum.ScaleType.Fit,
    })
end)

local hour = tonumber(os.date("%H")) or 12
local greeting = "Night"
if hour >= 5 and hour < 12 then greeting = "Morning"
elseif hour >= 12 and hour < 17 then greeting = "Afternoon"
elseif hour >= 17 and hour < 21 then greeting = "Evening" end

Greetings:AddLabel(("%s, %s"):format(greeting, localPlayer.DisplayName))
Greetings:AddDivider()
Greetings:AddLabel("Welcome to Fenrir")
Greetings:AddLabel("Fenrir is ready when you are")

local Statistics = Tabs.Home:AddRightGroupbox("Statistics", "chart-no-axes-combined")
local CurrentTimeLabel = Statistics:AddLabel("Current time: 00:00")
Statistics:AddLabel("Current script version: v1.0")
local TogglesOnLabel   = Statistics:AddLabel("Toggles currently on: 0")
Statistics:AddDivider("Server Statistics")
Statistics:AddLabel("Game name: " .. GameName)
local SpentTimeLabel   = Statistics:AddLabel("Elapsed time: 0 seconds")

local LocalInfo = Tabs.Home:AddRightGroupbox("Local Info", "activity")
local StatsLabel = LocalInfo:AddLabel("FPS: 0 | Ping: 0ms")
LocalInfo:AddLabel(string.format("User: %s (ID: %s)", localPlayer.DisplayName, localPlayer.Name))

do
    local frames = 0
    local lastFPS = tick()
    RunService.Heartbeat:Connect(function()
        frames = frames + 1
        local now = tick()
        if now - lastFPS >= 1 then
            local fps = frames
            frames = 0
            lastFPS = now
            pcall(function()
                local ping = GetPacketPingMs()
                if StatsLabel and StatsLabel.SetText then
                    StatsLabel:SetText(string.format("FPS: %d | Ping: %dms", fps, ping))
                end
            end)
        end
    end)

    task.spawn(function()
        local lastTimeStr, lastElapsed, lastToggleCount
        while true do
            task.wait(1)
            local timeStr = os.date("%H:%M")
            if timeStr ~= lastTimeStr and CurrentTimeLabel then
                pcall(function() CurrentTimeLabel:SetText("Current time: " .. timeStr) end)
                lastTimeStr = timeStr
            end
            local elapsed = math.floor(tick() - startTime)
            if elapsed ~= lastElapsed and SpentTimeLabel then
                pcall(function() SpentTimeLabel:SetText("Elapsed time: " .. elapsed .. " seconds") end)
                lastElapsed = elapsed
            end
            local count = 0
            for _, t in pairs(Library.Toggles or {}) do
                if t and t.Value then count = count + 1 end
            end
            if count ~= lastToggleCount and TogglesOnLabel then
                pcall(function() TogglesOnLabel:SetText("Toggles currently on: " .. count) end)
                lastToggleCount = count
            end
        end
    end)
end

do
    if MainFrame then
        local topBarFrame = MainFrame:FindFirstChild("TopBar") or MainFrame
        local titleHolder = Instance.new("Frame")
        titleHolder.Name = "CustomTitleHolder"
        titleHolder.BackgroundTransparency = 1
        titleHolder.Size = UDim2.new(0, 150, 0, 30)
        titleHolder.Position = UDim2.new(0, 55, 0, 4)
        titleHolder.Parent = topBarFrame
        titleHolder.ZIndex = 5

        local titleLayout = Instance.new("UIListLayout")
        titleLayout.FillDirection = Enum.FillDirection.Vertical
        titleLayout.VerticalAlignment = Enum.VerticalAlignment.Center
        titleLayout.HorizontalAlignment = Enum.HorizontalAlignment.Left
        titleLayout.Padding = UDim.new(0, 1)
        titleLayout.Parent = titleHolder

        local titleMain = Instance.new("TextLabel")
        titleMain.Text = "Home"
        titleMain.BackgroundTransparency = 1
        titleMain.Size = UDim2.new(1, 0, 0, 14)
        titleMain.TextSize = 14
        titleMain.Font = Enum.Font.Roboto
        titleMain.TextColor3 = Color3.fromRGB(255, 255, 255)
        titleMain.TextXAlignment = Enum.TextXAlignment.Left
        titleMain.ZIndex = 6
        titleMain.Parent = titleHolder

        local titleSub = Instance.new("TextLabel")
        titleSub.Text = "Overview & Stats"
        titleSub.BackgroundTransparency = 1
        titleSub.Size = UDim2.new(1, 0, 0, 12)
        titleSub.TextSize = 11
        titleSub.TextColor3 = Color3.fromRGB(150, 150, 150)
        titleSub.Font = Enum.Font.Roboto
        titleSub.TextXAlignment = Enum.TextXAlignment.Left
        titleSub.ZIndex = 6
        titleSub.Parent = titleHolder

        local function isSidebarTab(v)
            if not v:IsA("TextButton") then return false end
            local node = v.Parent
            for _ = 1, 8 do
                if not node then break end
                local n = node.Name
                if n == "Sidebar" or n == "TabList" or n == "TabFrame"
                   or n == "TabContainer" or n == "Tabs" or n == "LeftSidebar" then
                    return true
                end
                node = node.Parent
            end
            local abs = v.AbsolutePosition
            local absSize = v.AbsoluteSize
            if abs.X < 60 and absSize.X < 60 and absSize.Y < 60 then return true end
            return false
        end

        local function whitenIconOnly(tab)
            for _, child in tab:GetDescendants() do
                if child:IsA("ImageLabel") or child:IsA("ImageButton") then
                    child.Visible = true
                    child.ImageColor3 = TAB_WHITE
                    child.ImageTransparency = 0
                end
            end
        end

        local sidebarTabs = {}
        local function processTab(v)
            if not isSidebarTab(v) then return end
            if v:GetAttribute("Processed") then return end
            v:SetAttribute("Processed", true)
            table.insert(sidebarTabs, v)
            local originalText = ""
            for _, child in v:GetDescendants() do
                if child:IsA("TextLabel") and child.Text ~= "" then
                    originalText = child.Text
                    break
                end
            end
            if originalText == "" and v.Text ~= "" then originalText = v.Text end
            if originalText ~= "" then
                v.MouseButton1Click:Connect(function()
                    titleMain.Text = originalText
                    task.wait()
                    whitenIconOnly(v)
                end)
            end
            whitenIconOnly(v)
            for _, child in v:GetDescendants() do
                if child:IsA("UIListLayout") then
                    child.HorizontalAlignment = Enum.HorizontalAlignment.Center
                end
            end
        end

        local function refreshAllIcons()
            for _, v in ipairs(sidebarTabs) do
                if v and v.Parent then whitenIconOnly(v) end
            end
        end

        local function adjustSidebar()
            for _, v in MainFrame:GetDescendants() do
                if v.Name == "Sidebar" or v.Name == "TabList" or v.Name == "Tabs" then
                    for _, child in v:GetChildren() do
                        if child:IsA("UIPadding") then
                            child.PaddingLeft  = UDim.new(0, 4)
                            child.PaddingRight = UDim.new(0, 12)
                        end
                        if child:IsA("UIListLayout") then
                            child.Padding = UDim.new(0, 6)
                        end
                    end
                end
                if v.Name == "DividerLine" then
                    v.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
                    v.BackgroundTransparency = 0.5
                end
            end
        end

        local pendingProcess = false
        local function scheduleProcess()
            if pendingProcess then return end
            pendingProcess = true
            task.delay(0.3, function()
                pendingProcess = false
                for _, v in MainFrame:GetDescendants() do processTab(v) end
                adjustSidebar()
                refreshAllIcons()
            end)
        end

        task.spawn(function()
            task.wait(0.5)
            for _, v in MainFrame:GetDescendants() do processTab(v) end
            adjustSidebar()
            refreshAllIcons()
        end)
        MainFrame.DescendantAdded:Connect(function() scheduleProcess() end)
        task.spawn(function()
            while true do
                task.wait(0.5)
                pcall(refreshAllIcons)
            end
        end)
    end
end

task.spawn(function()
    task.wait(3)
    if not MainFrame then return end
    local tabs = {}
    for _, v in MainFrame:GetDescendants() do
        if v:IsA("TextButton") and v:GetAttribute("Processed") then
            table.insert(tabs, v)
        end
    end
    if #tabs == 0 then return end
    table.sort(tabs, function(a, b)
        return (a.Position.Y.Scale + a.Position.Y.Offset / 1000) < (b.Position.Y.Scale + b.Position.Y.Offset / 1000)
    end)
    local homeBtn = tabs[1]
    if not homeBtn then return end
    local visibleIcon = nil
    for _, v in homeBtn:GetDescendants() do
        if (v:IsA("ImageLabel") or v:IsA("ImageButton")) and v.Image ~= "" then
            visibleIcon = v
            break
        end
    end
    if visibleIcon then
        visibleIcon.Visible = true
        visibleIcon.ImageTransparency = 0
        visibleIcon.ImageColor3 = TAB_WHITE
        visibleIcon.Size = UDim2.fromOffset(22, 22)
        visibleIcon.AnchorPoint = Vector2.new(0.5, 0.5)
        visibleIcon.Position = UDim2.fromScale(0.5, 0.5)
        visibleIcon.ZIndex = 2
    end
end)

do
    if MainFrame then
        local mainCorner = MainFrame:FindFirstChildOfClass("UICorner")
        if not mainCorner then
            mainCorner = Instance.new("UICorner")
            mainCorner.Parent = MainFrame
        end
        mainCorner.CornerRadius = UDim.new(0, 14)
    end
end

local MenuGroup = Tabs.Home:AddRightGroupbox("Menu", "wrench")
MenuGroup:AddLabel("Menu bind"):AddKeyPicker("MenuKeybind", {
    Default = "C", NoUI = true, Text = "Menu keybind"
})
Library.ToggleKeybind = Library.Options.MenuKeybind

-- Target
Config = Config or {}
Config.SelectedPlayers = Config.SelectedPlayers or {}
Config.PlayerList = Config.PlayerList or {}

local TargetGroup = Tabs.Target:AddLeftGroupbox("Select Target", "target")

local function GetPlayers(excludeLocalPlayer)
    local list = Players:GetPlayers()
    if excludeLocalPlayer then
        local idx = table.find(list, localPlayer)
        if idx then table.remove(list, idx) end
    end
    table.sort(list, function(a, b) return a.Name:lower() < b.Name:lower() end)
    return list
end

local function FormatPlayer(value)
    local player = value
    if type(value) == "string" then player = Players:FindFirstChild(value) end
    if not player then return tostring(value) end
    return string.format("%s (@%s)", player.DisplayName, player.Name)
end

local function OnTargetChanged(value)
    table.clear(Config.SelectedPlayers)
    table.clear(Config.PlayerList)
    if type(value) == "table" then
        for k, v in pairs(value) do
            local player = k
            if type(k) == "string" then
                local username = string.match(k, "%((.-)%)")
                if username then player = Players:FindFirstChild(username) end
            end
            if v and player and typeof(player) == "Instance" and player.Parent then
                Config.SelectedPlayers[player] = true
                table.insert(Config.PlayerList, player.Name)
            end
        end
    elseif value and typeof(value) == "Instance" and value.Parent then
        Config.SelectedPlayers[value] = true
        table.insert(Config.PlayerList, value.Name)
    elseif type(value) == "string" then
        local username = string.match(value, "%((.-)%)")
        local player = username and Players:FindFirstChild(username)
        if player then
            Config.SelectedPlayers[player] = true
            table.insert(Config.PlayerList, player.Name)
        end
    end
end

local dropdownConfig = {
    Text = "Targets",
    SpecialType = "Player",
    ExcludeLocalPlayer = true,
    Multi = true, AllowNull = true, Searchable = true,
    FormatListValue = FormatPlayer, FormatDisplayValue = FormatPlayer,
    EnablePlayerImages = true, Callback = OnTargetChanged,
}

local ok, targetDropdown = pcall(function()
    return TargetGroup:AddDropdown("TargetSelect", dropdownConfig)
end)
if not ok or not targetDropdown then
    targetDropdown = TargetGroup:AddDropdown("TargetSelect", {
        Text = "Select Target", Values = GetPlayers(true),
        Multi = true, AllowNull = true, Searchable = true,
        FormatListValue = FormatPlayer, FormatDisplayValue = FormatPlayer,
        Callback = OnTargetChanged,
    })
end

local function RefreshPlayerList()
    if not targetDropdown or not targetDropdown.SetValues then return end
    pcall(function() targetDropdown:SetValues(GetPlayers(true)) end)
end

Players.PlayerAdded:Connect(function() task.wait(0.5); RefreshPlayerList() end)
Players.PlayerRemoving:Connect(function(player)
    Config.SelectedPlayers[player] = nil
    task.wait(0.5)
    RefreshPlayerList()
end)
task.spawn(function()
    while true do task.wait(3); pcall(RefreshPlayerList) end
end)
task.defer(RefreshPlayerList)

TargetGroup:AddLabel("Add via Mouse"):AddKeyPicker("TargetMouseAdd", {
    Text = "Add via Mouse", Mode = "Press", NoUI = true,
    Callback = function()
        local mouse = localPlayer:GetMouse()
        local target = mouse.Target
        if not target or not target.Parent then return end
        local player = Players:FindFirstChild(target.Parent.Name)
        if player and player ~= localPlayer then
            Config.SelectedPlayers[player] = true
            local newValue = {}
            for p in pairs(Config.SelectedPlayers) do newValue[p] = true end
            if targetDropdown and targetDropdown.SetValue then
                pcall(function() targetDropdown:SetValue(newValue) end)
            end
        end
    end,
})

local SelectedCountLabel = TargetGroup:AddLabel("Selected: 0")
task.spawn(function()
    while true do
        task.wait(0.5)
        local count = 0
        for k, v in pairs(Config.SelectedPlayers) do
            if k and k.Parent and v then count = count + 1 end
        end
        pcall(function()
            if SelectedCountLabel and SelectedCountLabel.SetText then
                SelectedCountLabel:SetText("Selected: " .. count)
            end
        end)
    end
end)

-- Defence
local Defence = { _conns = {}, _unloaded = false }
local defenceState = {
    AntiGrab = false, Gucci = false, AntiBlobman = false,
    AntiBlobKill = false, AntiKill = false, AntiKillBlob = false,
    AntiKillDesync = false, AntiExplosion = false, AntiBurn = false,
    AntiVoid = false, AntiPCLDBreak = false, AntiRagdollKill = false,
    AntiSticky = false, AntiSnowball = false, AntiBanana = false,
    AntiPaint = false, AntiLag = false, AutoAntiLag = true,
    AntiInvis = false, AntiInputLag = false, LoopTP = false,
    CounterAttack = false, AutoReset = true, AutoLeave = true,
    DestroyVoid = true, WaterWalk = false, DeleteBarriers = false,
    FastEscape = false,
}
local defenceCfg = {
    AGType = "Normal", GucciType = "CreatureBlobman",
    CounterMethod = "Kill", AntiInputType = "FoodHamburger",
    AntiLagSens = 3, InputLgDelay = 0.05,
    AILTransparency = 1, FasterEscape = 3,
}

local AntiKillSys = {
    enabled = false, blobman = nil, antiActive = false, antiTask = nil,
    sitCount = 0, sitConnection = nil, originalPosition = nil,
    heartbeatConnection = nil, isProcessing = false, isDead = false,
    respawnConnection = nil, ragdolledConnection = nil,
    isRestarting = false, isRagdolledTrue = false, hasPartOwner = false,
}
local AntiRagdollSys = { Running = false, WorkspaceConn = nil, DeepCleanConn = nil }
local PCLDBreakSys = { Running = false }
local DesyncSys = {
    Enabled = false, Running = true, Busy = false, Root = nil,
    NextToggle = 0, RateGuardAt = 0, OriginalRate = nil, Epoch = 0,
    HeartbeatConn = nil,
}
local antiBlobmanKillActive = false
local antiBlobmanKillTask = nil
local AntiKillStompSys = { active = false, task = nil, fastConns = {} }
local antiInputV2 = { hbConn = nil, respawnConn = nil }

local okDef, errDef = pcall(function()
    local function DChar(p)
        p = p or localPlayer
        local c = p.Character
        if not c then return end
        local r = c:FindFirstChild("realHrp") or c:FindFirstChild("HumanoidRootPart")
        local h = c:FindFirstChildOfClass("Humanoid")
        return c, r, h
    end
    local function IsRagdoll(h)
        if not h then return false end
        if h.PlatformStand then return true end
        local s = h:GetState()
        return s == Enum.HumanoidStateType.Ragdoll or s == Enum.HumanoidStateType.Physics
            or s == Enum.HumanoidStateType.PlatformStanding or s == Enum.HumanoidStateType.FallingDown
    end
    local function RecoverRagdoll(h)
        if not h then return end
        if IsRagdoll(h) then
            pcall(function() h:ChangeState(Enum.HumanoidStateType.GettingUp) end)
            pcall(function() h.PlatformStand = false end)
        end
    end
    local function NoClip(char, collide)
        for _, part in ipairs(char:GetChildren()) do
            if part:IsA("BasePart") then
                local want = collide and (part.Name == "Torso" or part.Name == "Head")
                if want then
                    if part.CanCollide ~= true then part.CanCollide = true end
                elseif not collide then
                    if part.CanCollide ~= false then part.CanCollide = false end
                    local rag = part:FindFirstChild("RagdollLimbPart")
                    if rag and rag.CanCollide then rag.CanCollide = false end
                end
            end
        end
    end
    local function getRemote(parent, name)
        if not parent then return nil end
        local obj = parent:FindFirstChild(name)
        if obj then return obj end
        local ok, res = pcall(function() return parent:WaitForChild(name, 0.5) end)
        if ok then return res end
        return nil
    end

    local GrabEvents  = getRemote(ReplicatedStorage, "GrabEvents")
    local CharEvents  = getRemote(ReplicatedStorage, "CharacterEvents")
    local MenuToys    = getRemote(ReplicatedStorage, "MenuToys")
    local Remotes = {
        Struggle = getRemote(CharEvents, "Struggle"),
        RagdollRemote = getRemote(CharEvents, "RagdollRemote"),
        StickyPartEvent = getRemote(GrabEvents, "StickyPartEvent"),
        SpawnToy = getRemote(MenuToys, "SpawnToyRemoteFunction"),
        DestroyToy = getRemote(MenuToys, "DestroyToy"),
    }

    local AK = AntiKillSys
    local function AK_getHumanoid()
        local char = localPlayer.Character
        if char then return char:FindFirstChildOfClass("Humanoid") end
    end
    local function AK_getRoot()
        local char = localPlayer.Character
        if char then return char:FindFirstChild("HumanoidRootPart") end
    end
    local function AK_getHead()
        local char = localPlayer.Character
        if char then return char:FindFirstChild("Head") end
    end
    local function AK_getFolder()
        return workspace:FindFirstChild(localPlayer.Name .. "SpawnedInToys")
    end
    local function AK_countBlobman()
        local folder = AK_getFolder()
        if not folder then return 0 end
        local count = 0
        for _, child in pairs(folder:GetChildren()) do
            if child.Name == "CreatureBlobman" then count = count + 1 end
        end
        return count
    end
    local function AK_findExistingBlobman()
        local folder = AK_getFolder()
        if not folder then return nil end
        for _, child in pairs(folder:GetChildren()) do
            if child.Name == "CreatureBlobman" then return child end
        end
        return nil
    end
    local function AK_spawnBlobman()
        local spawnPos = Vector3.new(0, 1000000, 0)
        local menuToys = ReplicatedStorage:FindFirstChild("MenuToys")
        if not menuToys then return nil end
        local spawnRemote = menuToys:FindFirstChild("SpawnToyRemoteFunction")
        if not spawnRemote then return nil end
        local spawned = nil
        local folder = AK_getFolder()
        if not folder then return nil end
        local conn
        conn = folder.ChildAdded:Connect(function(child)
            if child.Name == "CreatureBlobman" then spawned = child; conn:Disconnect() end
        end)
        task.spawn(function()
            pcall(function() spawnRemote:InvokeServer("CreatureBlobman", CFrame.new(spawnPos), Vector3.zero) end)
        end)
        local start = tick()
        repeat task.wait(0.05) until spawned or (tick() - start) > 3
        if conn then pcall(function() conn:Disconnect() end) end
        return spawned
    end
    local function AK_destroyBlobman(blob)
        if not blob then return end
        local menuToys = ReplicatedStorage:FindFirstChild("MenuToys")
        if not menuToys then return end
        local destroyToy = menuToys:FindFirstChild("DestroyToy")
        if not destroyToy then return end
        pcall(function() destroyToy:FireServer(blob) end)
    end
    local function AK_destroyAll()
        local folder = AK_getFolder()
        if not folder then return end
        for _, child in pairs(folder:GetChildren()) do
            if child.Name == "CreatureBlobman" then AK_destroyBlobman(child) end
        end
    end
    local function AK_anchorAll(character)
        if not character then return end
        for _, obj in pairs(character:GetDescendants()) do
            if obj:IsA("BasePart") then obj.Anchored = true end
        end
    end
    local function AK_sitOnSeat(model)
        if not model then return false end
        local seat = model:FindFirstChild("VehicleSeat")
        if not seat then return false end
        local char = localPlayer.Character
        if not char then return false end
        local hum = char:FindFirstChild("Humanoid")
        if not hum then return false end
        pcall(function() seat:Sit(hum) end)
        AK.sitCount = AK.sitCount + 1
        if AK.sitCount >= 3 then
            if AK.sitConnection then AK.sitConnection:Disconnect(); AK.sitConnection = nil end
        end
        return true
    end
    local function AK_antiBlobmanLoop()
        while AK.antiActive and not Defence._unloaded do
            local char = localPlayer.Character
            if char then
                local hum = AK_getHumanoid()
                local hrp = AK_getRoot()
                if hum and hrp and hum.Health > 0 then
                    hum.Sit = true
                    pcall(function() hum:ChangeState(Enum.HumanoidStateType.Running) end)
                    local camera = workspace.CurrentCamera
                    if camera then
                        local lookVec = camera.CFrame.LookVector
                        hrp.CFrame = CFrame.new(hrp.Position, hrp.Position + Vector3.new(lookVec.X, 0, lookVec.Z))
                    end
                end
            end
            task.wait()
        end
    end
    local function AK_stopAll()
        AK.antiActive = false
        if AK.antiTask then pcall(function() task.cancel(AK.antiTask) end); AK.antiTask = nil end
        if AK.sitConnection then AK.sitConnection:Disconnect(); AK.sitConnection = nil end
        AK.isProcessing = false
    end
    local AK_processBlobman
    local AK_startBlobmanProcess
    AK_processBlobman = function(blob)
        if AK.isProcessing then return end
        AK.isProcessing = true
        if not blob then AK.isProcessing = false; return end
        local ld = blob:FindFirstChild("LeftDetector")
        local rd = blob:FindFirstChild("RightDetector")
        if ld then ld:Destroy() end
        if rd then rd:Destroy() end
        AK_anchorAll(blob)
        if blob:FindFirstChild("VehicleSeat") then AK_sitOnSeat(blob) end
        AK.sitConnection = blob.ChildAdded:Connect(function(child)
            if child.Name == "VehicleSeat" then AK_sitOnSeat(blob) end
        end)
        task.wait(0.2)
        if AK.sitConnection then AK.sitConnection:Disconnect(); AK.sitConnection = nil end
        AK.antiActive = true
        AK.antiTask = task.spawn(AK_antiBlobmanLoop)
        task.wait(0.2)
        local hrp2 = AK_getRoot()
        if hrp2 and AK.originalPosition then hrp2.CFrame = AK.originalPosition end
        AK.isProcessing = false
    end
    local function AK_restartFromSpawn()
        if AK.isRestarting then return end
        AK.isRestarting = true
        AK_stopAll()
        local hum = AK_getHumanoid()
        if hum then hum.Sit = false end
        AK_destroyAll()
        AK.isRestarting = false
        AK.isRagdolledTrue = false
        AK.hasPartOwner = false
        if AK.enabled and not AK.isDead then AK_startBlobmanProcess() end
    end
    local function AK_setupRagdolledListener()
        if AK.ragdolledConnection then AK.ragdolledConnection:Disconnect(); AK.ragdolledConnection = nil end
        local hum = AK_getHumanoid()
        if not hum then return end
        local ragdolledAttr = hum:FindFirstChild("Ragdolled")
        if not ragdolledAttr then return end
        AK.ragdolledConnection = ragdolledAttr:GetPropertyChangedSignal("Value"):Connect(function()
            if not AK.enabled or AK.isDead or AK.isRestarting then return end
            if ragdolledAttr.Value then
                AK.isRagdolledTrue = true
                AK_stopAll()
                AK_destroyAll()
                local hum2 = AK_getHumanoid()
                if hum2 then hum2.Sit = false end
            else
                if AK.isRagdolledTrue then AK.isRagdolledTrue = false; AK_restartFromSpawn() end
            end
        end)
    end
    AK_startBlobmanProcess = function()
        if not AK.enabled or AK.isDead or AK.isRestarting or AK.isRagdolledTrue or AK.hasPartOwner then return end
        AK_stopAll()
        local hrp = AK_getRoot()
        if hrp then AK.originalPosition = hrp.CFrame end
        AK_setupRagdolledListener()
        AK.blobman = AK_findExistingBlobman()
        if AK.blobman then AK_processBlobman(AK.blobman)
        else
            AK.blobman = AK_spawnBlobman()
            if AK.blobman then AK_processBlobman(AK.blobman) end
        end
    end
    local function AK_killPlayer()
        local hum = AK_getHumanoid()
        if hum then hum.Health = 0 end
    end
    local function AK_onRespawn()
        AK.isDead = false; AK.isRestarting = false; AK.isRagdolledTrue = false; AK.hasPartOwner = false
        task.wait(0.1)
        if AK.enabled then AK_startBlobmanProcess() end
    end
    local function AK_start()
        if AK.enabled then return end
        AK.enabled = true; AK.sitCount = 0; AK.antiActive = false; AK.isProcessing = false
        AK.isDead = false; AK.isRestarting = false; AK.isRagdolledTrue = false; AK.hasPartOwner = false
        if AK.respawnConnection then AK.respawnConnection:Disconnect(); AK.respawnConnection = nil end
        AK.respawnConnection = localPlayer.CharacterAdded:Connect(AK_onRespawn)
        AK.heartbeatConnection = RunService.Heartbeat:Connect(function()
            if not AK.enabled then
                if AK.heartbeatConnection then AK.heartbeatConnection:Disconnect(); AK.heartbeatConnection = nil end
                return
            end
            local hum = AK_getHumanoid()
            if hum and hum.Health <= 0 then AK.isDead = true; AK_stopAll(); return end
            if AK.isDead or AK.isRagdolledTrue then return end
            local head = AK_getHead()
            if head then
                local partOwner = head:FindFirstChild("PartOwner")
                if partOwner then
                    if not AK.hasPartOwner then
                        AK.hasPartOwner = true
                        AK_stopAll(); AK_destroyAll()
                        local hum2 = AK_getHumanoid()
                        if hum2 then hum2.Sit = false end
                    end
                else
                    if AK.hasPartOwner then AK.hasPartOwner = false; AK_restartFromSpawn() end
                end
            end
            if AK.hasPartOwner then return end
            local blobCount = AK_countBlobman()
            if blobCount == 0 then
                if AK.isRestarting then return end
                AK_stopAll()
                local hum2 = AK_getHumanoid()
                if hum2 then hum2.Sit = false end
                task.wait(0.05)
                if AK.enabled and not AK.isDead and not AK.isRagdolledTrue and not AK.hasPartOwner then AK_startBlobmanProcess() end
            elseif blobCount >= 2 then
                if AK.isRestarting then return end
                AK_stopAll(); AK_destroyAll()
                local hum2 = AK_getHumanoid()
                if hum2 then hum2.Sit = false end
                task.wait(0.05)
                if AK.enabled and not AK.isDead and not AK.isRagdolledTrue and not AK.hasPartOwner then AK_startBlobmanProcess() end
            end
        end)
        AK_startBlobmanProcess()
    end
    local function AK_stop()
        AK.enabled = false; AK.antiActive = false; AK.isDead = false
        AK.isRestarting = false; AK.isRagdolledTrue = false; AK.hasPartOwner = false
        if AK.heartbeatConnection then AK.heartbeatConnection:Disconnect(); AK.heartbeatConnection = nil end
        if AK.respawnConnection then AK.respawnConnection:Disconnect(); AK.respawnConnection = nil end
        if AK.ragdolledConnection then AK.ragdolledConnection:Disconnect(); AK.ragdolledConnection = nil end
        AK_stopAll(); AK_destroyAll(); AK_killPlayer()
        AK.blobman = nil; AK.sitCount = 0; AK.isProcessing = false
    end

    -- Anti PCLD Break
    local function StartPCLDBreak()
        if PCLDBreakSys.Running then return end
        PCLDBreakSys.Running = true
        task.spawn(function()
            while PCLDBreakSys.Running and not Defence._unloaded do
                if not defenceState.AntiPCLDBreak then task.wait(0.2); continue end
                local char = localPlayer.Character
                local hum = char and char:FindFirstChildOfClass("Humanoid")
                if hum then
                    local broken = hum:GetAttribute("BrokenPCLD")
                    if not broken or hum.Health <= 0 then
                        local result = nil
                        if hum.Health > 0 then
                            pcall(function()
                                StarterGui:SetCore("SendNotification", { Title = "PCLD Breaker", Text = "Starting PCLD Break...", Duration = 2 })
                            end)
                            task.spawn(function()
                                while not result and not Defence._unloaded do
                                    if hum.Parent then hum.Health = 0; pcall(function() hum:ChangeState(Enum.HumanoidStateType.Dead) end) end
                                    task.wait()
                                end
                            end)
                            result = localPlayer.CharacterAdded:Wait()
                        else
                            pcall(function()
                                StarterGui:SetCore("SendNotification", { Title = "PCLD Breaker", Text = "Detected death, breaking PCLD again...", Duration = 2 })
                            end)
                            result = char
                        end
                        if not result then continue end
                        local newHum = result:WaitForChild("Humanoid", 5)
                        if not newHum then continue end
                        local result2 = nil
                        task.spawn(function()
                            while not result2 and not Defence._unloaded do
                                if newHum.Parent then newHum.Health = 0; pcall(function() newHum:ChangeState(Enum.HumanoidStateType.Dead) end) end
                                task.wait()
                            end
                        end)
                        result2 = localPlayer.CharacterAdded:Wait()
                        local finalHum = result2 and result2:WaitForChild("Humanoid", 5)
                        if finalHum then
                            finalHum:SetAttribute("BrokenPCLD", true)
                            pcall(function()
                                StarterGui:SetCore("SendNotification", { Title = "PCLD Breaker", Text = "Done! PCLD broken.", Duration = 3 })
                            end)
                        end
                    end
                end
                task.wait(0.05)
            end
            PCLDBreakSys.Running = false
        end)
    end
    local function StopPCLDBreak() PCLDBreakSys.Running = false end

    -- Anti Ragdoll Kill
    local function IsSelfOwned(obj)
        local char = localPlayer.Character
        if char and obj:IsDescendantOf(char) then return true end
        local toyFolder = workspace:FindFirstChild(localPlayer.Name .. "SpawnedInToys")
        if toyFolder and obj:IsDescendantOf(toyFolder) then return true end
        return false
    end
    local function DeepClean()
        for _, descendant in ipairs(workspace:GetDescendants()) do
            local name = descendant.Name
            if name == "StickyPart" or name == "ToolPencil" then
                if not IsSelfOwned(descendant) then pcall(function() descendant:Destroy() end) end
            end
        end
        local char = localPlayer.Character
        if char then
            for _, obj in ipairs(char:GetDescendants()) do
                if obj:IsA("Weld") or obj:IsA("WeldConstraint") or obj:IsA("Motor6D") then
                    local p0, p1 = obj.Part0, obj.Part1
                    local isP0Self = p0 and p0:IsDescendantOf(char)
                    local isP1Self = p1 and p1:IsDescendantOf(char)
                    if (isP0Self and not isP1Self) or (not isP0Self and isP1Self) then
                        if obj.Name ~= "Neck" and obj.Name ~= "RootJoint" then pcall(function() obj:Destroy() end) end
                    end
                end
            end
        end
    end
    function StartAntiRagdollKill()
        if AntiRagdollSys.Running then return end
        AntiRagdollSys.Running = true
        pcall(DeepClean)
        if AntiRagdollSys.WorkspaceConn then AntiRagdollSys.WorkspaceConn:Disconnect() end
        AntiRagdollSys.WorkspaceConn = workspace.DescendantAdded:Connect(function(descendant)
            if not defenceState.AntiRagdollKill then return end
            local name = descendant.Name
            if name == "StickyPart" or name == "ToolPencil" then
                if not IsSelfOwned(descendant) then pcall(function() descendant:Destroy() end) end
            end
        end)
        if AntiRagdollSys.DeepCleanConn then AntiRagdollSys.DeepCleanConn:Disconnect() end
        AntiRagdollSys.DeepCleanConn = localPlayer.CharacterAdded:Connect(function()
            if not defenceState.AntiRagdollKill then return end
            task.wait(0.5)
            pcall(DeepClean)
        end)
        task.spawn(function()
            while AntiRagdollSys.Running and not Defence._unloaded do
                if defenceState.AntiRagdollKill then pcall(DeepClean) end
                task.wait()
            end
        end)
    end
    function StopAntiRagdollKill()
        AntiRagdollSys.Running = false
        if AntiRagdollSys.WorkspaceConn then AntiRagdollSys.WorkspaceConn:Disconnect(); AntiRagdollSys.WorkspaceConn = nil end
        if AntiRagdollSys.DeepCleanConn then AntiRagdollSys.DeepCleanConn:Disconnect(); AntiRagdollSys.DeepCleanConn = nil end
    end

    -- Anti Kill Desync
    local DesyncSupported =
        type(sethiddenproperty) == "function" and type(setfflag) == "function" and type(getfflag) == "function"
    local function D_GetChar()
        local char = localPlayer.Character
        if not char or not char.Parent then return end
        local root = char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("realHrp")
        local hum = char:FindFirstChildOfClass("Humanoid")
        if root and hum and hum.Health > 0 then return char, root, hum end
    end
    local function D_SetRate(rate)
        for _, v in ipairs({ tostring(rate), rate }) do
            pcall(setfflag, "S2PhysicsSenderRate", v)
            local ok, res = pcall(getfflag, "S2PhysicsSenderRate")
            if ok and tonumber(res) == rate then return true end
        end
        return false
    end
    local function D_ResetState()
        DesyncSys.Epoch += 1
        if DesyncSys.Root and DesyncSys.Root.Parent then pcall(sethiddenproperty, DesyncSys.Root, "PhysicsRepRootPart", nil) end
        DesyncSys.Root = nil; DesyncSys.Busy = false; DesyncSys.NextToggle = 0
    end
    local D_SetDesync
    local function D_ForceDisable() if DesyncSys.Enabled then D_SetDesync(false) end end
    local function D_UpdateDesync()
        if not DesyncSys.Running or not DesyncSys.Enabled then return end
        local now = os.clock()
        if DesyncSys.RateGuardAt <= now then
            DesyncSys.RateGuardAt = now + 1
            local ok, res = pcall(getfflag, "S2PhysicsSenderRate")
            if (not ok or tonumber(res) ~= 1000) and not D_SetRate(1000) then return D_ForceDisable() end
        end
        local char, root, hum = D_GetChar()
        if not (char and root and hum and hum.Health > 0) then
            if DesyncSys.Root then D_ResetState() end
            return
        end
        if root ~= DesyncSys.Root then D_ResetState(); DesyncSys.Root = root; DesyncSys.NextToggle = now + 0.05 end
        if DesyncSys.Busy then return end
        if now < DesyncSys.NextToggle then
            if not pcall(sethiddenproperty, DesyncSys.Root, "PhysicsRepRootPart", DesyncSys.Root) then return D_ForceDisable() end
            return
        end
        DesyncSys.Busy = true
        local snapRoot = DesyncSys.Root
        local snapEp = DesyncSys.Epoch
        if not pcall(sethiddenproperty, snapRoot, "PhysicsRepRootPart", nil) then DesyncSys.Busy = false; return D_ForceDisable() end
        task.wait(0.04)
        if snapEp ~= DesyncSys.Epoch or not DesyncSys.Running or not DesyncSys.Enabled or snapRoot ~= DesyncSys.Root then
            DesyncSys.Busy = false
            return
        end
        if not snapRoot.Parent or char ~= localPlayer.Character or hum.Health <= 0 then
            DesyncSys.Busy = false
            return D_ResetState()
        end
        if not pcall(sethiddenproperty, snapRoot, "PhysicsRepRootPart", snapRoot) then DesyncSys.Busy = false; return D_ForceDisable() end
        DesyncSys.Busy = false
        DesyncSys.NextToggle = os.clock() + 0.05
    end
    D_SetDesync = function(state)
        local want = state == true and DesyncSys.Running and DesyncSupported
        if DesyncSys.Enabled == want then return end
        if DesyncSys.HeartbeatConn then DesyncSys.HeartbeatConn:Disconnect(); DesyncSys.HeartbeatConn = nil end
        DesyncSys.Enabled = want
        if want then
            local ok, res = pcall(getfflag, "S2PhysicsSenderRate")
            if ok and tonumber(res) then DesyncSys.OriginalRate = tonumber(res) end
            if DesyncSys.OriginalRate == nil then DesyncSys.Enabled = false; return D_ForceDisable() end
            DesyncSys.RateGuardAt = os.clock() + 1
            if not D_SetRate(1000) then DesyncSys.Enabled = false; return D_ForceDisable() end
            DesyncSys.HeartbeatConn = RunService.Heartbeat:Connect(D_UpdateDesync)
        else
            D_ResetState()
            if DesyncSys.OriginalRate ~= nil then D_SetRate(DesyncSys.OriginalRate) end
        end
    end
    table.insert(Defence._conns, localPlayer.CharacterAdded:Connect(function()
        D_ResetState()
        if DesyncSys.Enabled then DesyncSys.RateGuardAt = os.clock() + 1 end
    end))

    -- Anti Grab (毎フレーム送信)
    local antiGrabRunning = false
    local function RunAntiGrab()
        if antiGrabRunning or not defenceState.AntiGrab then return end
        local held = localPlayer:FindFirstChild("IsHeld")
        if not held or not held.Value then return end
        antiGrabRunning = true
        task.spawn(function()
            pcall(function() if Remotes.Struggle then Remotes.Struggle:FireServer() end end)
            local char, hrp, hum = DChar()
            if not char or not hum or not hrp then antiGrabRunning = false; return end
            hum.RequiresNeck = false
            hum.AutoRotate = false
            hrp.AssemblyLinearVelocity = Vector3.zero
            hrp.AssemblyAngularVelocity = Vector3.zero
            local pos = hrp.Position
            local look = hrp.CFrame.LookVector
            local flat = Vector3.new(look.X, 0, look.Z)
            if flat.Magnitude < 0.001 then flat = Vector3.new(0, 0, -1) else flat = flat.Unit end
            local dir = flat
            local agType = defenceCfg.AGType
            local antiKill = agType == "Anti-Kill"
            local noRag = agType == "No Ragdoll"
            local conn
            conn = RunService.RenderStepped:Connect(function(dt)
                if not defenceState.AntiGrab or not held.Value then antiGrabRunning = false; conn:Disconnect(); return end
                local c, r, h = DChar()
                if not c or not h or not r then antiGrabRunning = false; conn:Disconnect(); return end
                pcall(function() if Remotes.Struggle then Remotes.Struggle:FireServer() end end)
                if not noRag and Remotes.RagdollRemote then
                    pcall(function() Remotes.RagdollRemote:FireServer(r, antiKill and 0.11 or 0) end)
                end
                local md = h.MoveDirection
                if md.Magnitude > 0 then pos += md * 16 * dt end
                local cam = workspace.CurrentCamera
                if cam and (cam.CFrame.Position - cam.Focus.Position).Magnitude < 1 then md = cam.CFrame.LookVector end
                local mdFlat = Vector3.new(md.X, 0, md.Z)
                if mdFlat.Magnitude > 0 then dir = dir:Lerp(mdFlat.Unit, math.min(dt * 12, 1)).Unit end
                r.AssemblyLinearVelocity = Vector3.zero
                r.CFrame = CFrame.lookAt(pos, pos + dir)
                h.Sit = antiKill
                local torso = c:FindFirstChild("Torso")
                local neck = torso and torso:FindFirstChild("Neck")
                if not neck or not neck.Enabled then NoClip(c, false) end
            end)
        end)
    end
    task.spawn(function()
        local held = localPlayer:WaitForChild("IsHeld", 10)
        if not held then return end
        held:GetPropertyChangedSignal("Value"):Connect(function()
            if held.Value then RunAntiGrab() end
        end)
    end)

    local function SetAntiBlobman(on)
        defenceState.AntiBlobman = on
        if on then
            task.spawn(function()
                while defenceState.AntiBlobman and not Defence._unloaded do
                    local _, hrp = DChar()
                    if hrp and hrp.Massless then hrp.Massless = false end
                    task.wait()
                end
            end)
        end
    end

    local function AntiBlobmanKillLoop()
        while antiBlobmanKillActive and not Defence._unloaded do
            local char = localPlayer.Character
            if char then
                local hum = char:FindFirstChild("Humanoid")
                local hrp = char:FindFirstChild("HumanoidRootPart")
                if hum and hrp and hum.Health > 0 then
                    hum.Sit = true
                    pcall(function() hum:ChangeState(Enum.HumanoidStateType.Running) end)
                    local camera = workspace.CurrentCamera
                    if camera then
                        local lookVec = camera.CFrame.LookVector
                        hrp.CFrame = CFrame.new(hrp.Position, hrp.Position + Vector3.new(lookVec.X, 0, lookVec.Z))
                    end
                end
            end
            task.wait()
        end
    end
    function ToggleAntiBlobmanKill(enable)
        if enable == nil then enable = not antiBlobmanKillActive end
        if enable then
            if antiBlobmanKillActive then return end
            antiBlobmanKillActive = true
            if antiBlobmanKillTask then
                pcall(function() task.cancel(antiBlobmanKillTask) end)
                antiBlobmanKillTask = nil
            end
            antiBlobmanKillTask = task.spawn(AntiBlobmanKillLoop)
        else
            antiBlobmanKillActive = false
            if antiBlobmanKillTask then
                pcall(function() task.cancel(antiBlobmanKillTask) end)
                antiBlobmanKillTask = nil
            end
        end
    end

    -- Anti Kill (Stomp) — 踏ん張り ×45451919 / 1.2s固定 / バースト同時停止
    local STOMP_STRENGTH_MULT   = 45451919
    local STOMP_DURATION        = 1.2
    local BLOBKILL_DURATION     = 1.2
    local RAGDOLL_DURATION      = 1.2
    local GRAB_ANIMATION_ID     = "rbxassetid://7047322890"

    local TORSO_HEAD_NAMES = {
        "HumanoidRootPart", "Torso", "UpperTorso", "LowerTorso", "Chest", "Head",
    }

    local aks_stompActive         = false
    local aks_stompEndTime        = 0
    local aks_stompCooldownUntil  = 0
    local aks_stompConnectionStep = nil
    local aks_stompConnectionBeat = nil
    local aks_stompConnectionRender = nil
    local aks_stompConnectionPre  = nil
    local aks_stompEndTask        = nil
    local aks_stompSaved          = {}
    local aks_stompSavedParts     = {}
    local aks_stompSavedJoints    = {}
    local aks_stompFixedCFrame    = nil
    local aks_stompTorsoOffsets   = {}
    local aks_stompLimbCFrames    = {}
    local aks_stompReinforce      = {}
    local aks_blobkillBurstActive = false
    local aks_blobkillBurstTask   = nil
    local aks_blobkillBurstEndTime = 0
    local aks_ragdollBurstActive  = false
    local aks_ragdollBurstTask    = nil
    local aks_ragdollBurstEndTime = 0

    local function AKS_GetTorsoHeadParts(character)
        local parts = {}
        if not character then return parts end
        for _, name in ipairs(TORSO_HEAD_NAMES) do
            local p = character:FindFirstChild(name)
            if p and p:IsA("BasePart") then table.insert(parts, p) end
        end
        return parts
    end
    local function AKS_IsTorsoHeadPart(part)
        for _, name in ipairs(TORSO_HEAD_NAMES) do
            if part.Name == name then return true end
        end
        return false
    end
    local function AKS_IsGrabbed(character)
        if not character then return false, nil end
        for _, part in pairs(character:GetChildren()) do
            if part:FindFirstChild("PartOwner") and part.PartOwner.Value ~= "" then
                return true, part
            end
        end
        return false, nil
    end
    local function AKS_IsRagdolled(character)
        if not character then return false end
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if not humanoid then return false end
        local state = humanoid:GetState()
        if state == Enum.HumanoidStateType.Ragdoll
            or state == Enum.HumanoidStateType.Physics
            or state == Enum.HumanoidStateType.FallingDown then
            return true
        end
        return false
    end
    local function AKS_StopGrabAnimation(character)
        if not character then return end
        local humanoid = character:FindFirstChild("Humanoid")
        if not humanoid then return end
        for _, track in ipairs(humanoid:GetPlayingAnimationTracks()) do
            if track.Animation and track.Animation.AnimationId == GRAB_ANIMATION_ID then
                track:Stop()
            end
        end
    end
    local function AKS_GetAllBaseParts(character)
        local parts = {}
        if not character then return parts end
        for _, v in ipairs(character:GetDescendants()) do
            if v:IsA("BasePart") then table.insert(parts, v) end
        end
        return parts
    end
    local function AKS_AntiBlobmanKillStep()
        local char = localPlayer.Character
        if not char then return end
        local hum = char:FindFirstChild("Humanoid")
        local hrp = char:FindFirstChild("HumanoidRootPart")
        if not hum or not hrp or hum.Health <= 0 then return end
        hum.Sit = true
        pcall(function() hum:ChangeState(Enum.HumanoidStateType.Running) end)
        local camera = workspace.CurrentCamera
        if camera then
            local lookVec = camera.CFrame.LookVector
            hrp.CFrame = CFrame.new(hrp.Position, hrp.Position + Vector3.new(lookVec.X, 0, lookVec.Z))
        end
    end
    local function AKS_TriggerAntiBlobmanKillBurst()
        aks_blobkillBurstEndTime = tick() + BLOBKILL_DURATION
        if aks_blobkillBurstActive then return end
        aks_blobkillBurstActive = true
        aks_blobkillBurstTask = task.spawn(function()
            while aks_blobkillBurstActive do
                pcall(AKS_AntiBlobmanKillStep)
                if tick() >= aks_blobkillBurstEndTime then
                    aks_blobkillBurstActive = false
                    break
                end
                task.wait()
            end
            aks_blobkillBurstTask = nil
        end)
    end
    local function AKS_StopAntiBlobmanKillBurst()
        aks_blobkillBurstActive = false
        if aks_blobkillBurstTask then
            pcall(function() task.cancel(aks_blobkillBurstTask) end)
            aks_blobkillBurstTask = nil
        end
    end
    local function AKS_RagdollBurstStep()
        local char = localPlayer.Character
        if not char then return end
        local hum = char:FindFirstChildOfClass("Humanoid")
        local rp  = char:FindFirstChild("HumanoidRootPart")
        if not hum or not rp or hum.Health <= 0 then return end
        pcall(function() hum:ChangeState(Enum.HumanoidStateType.Ragdoll) end)
        hum.PlatformStand = true
        rp.AssemblyLinearVelocity  = Vector3.zero
        rp.AssemblyAngularVelocity = Vector3.zero
    end
    local function AKS_TriggerRagdollBurst()
        aks_ragdollBurstEndTime = tick() + RAGDOLL_DURATION
        if aks_ragdollBurstActive then return end
        aks_ragdollBurstActive = true
        aks_ragdollBurstTask = task.spawn(function()
            while aks_ragdollBurstActive do
                pcall(AKS_RagdollBurstStep)
                if tick() >= aks_ragdollBurstEndTime then
                    aks_ragdollBurstActive = false
                    break
                end
                task.wait()
            end
            local char = localPlayer.Character
            local hum = char and char:FindFirstChildOfClass("Humanoid")
            if hum then
                hum.PlatformStand = false
                pcall(function() hum:ChangeState(Enum.HumanoidStateType.GettingUp) end)
            end
            aks_ragdollBurstTask = nil
        end)
    end
    local function AKS_StopRagdollBurst()
        aks_ragdollBurstActive = false
        if aks_ragdollBurstTask then
            pcall(function() task.cancel(aks_ragdollBurstTask) end)
            aks_ragdollBurstTask = nil
        end
        local char = localPlayer.Character
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if hum then hum.PlatformStand = false end
    end
    local function AKS_ApplyStompFrame()
        if not aks_stompActive then return end
        local char = localPlayer.Character
        if not char then return end
        local hum = char:FindFirstChildOfClass("Humanoid")
        if not hum then return end
        for _, p in ipairs(AKS_GetAllBaseParts(char)) do
            p.Anchored = true
            p.AssemblyLinearVelocity  = Vector3.zero
            p.AssemblyAngularVelocity = Vector3.zero
            pcall(function()
                p.Velocity    = Vector3.zero
                p.RotVelocity = Vector3.zero
            end)
        end
        if aks_stompFixedCFrame then
            for p, offset in pairs(aks_stompTorsoOffsets) do
                if p and p.Parent and offset then
                    p.CFrame = aks_stompFixedCFrame * offset
                    p.AssemblyLinearVelocity  = Vector3.zero
                    p.AssemblyAngularVelocity = Vector3.zero
                    pcall(function()
                        p.Velocity    = Vector3.zero
                        p.RotVelocity = Vector3.zero
                    end)
                end
            end
            for p, savedCF in pairs(aks_stompLimbCFrames) do
                if p and p.Parent and savedCF then
                    p.CFrame = savedCF
                    p.AssemblyLinearVelocity  = Vector3.zero
                    p.AssemblyAngularVelocity = Vector3.zero
                    pcall(function()
                        p.Velocity    = Vector3.zero
                        p.RotVelocity = Vector3.zero
                    end)
                end
            end
        end
        for p, reinf in pairs(aks_stompReinforce) do
            if p and p.Parent then
                if reinf.BP and reinf.BP.Parent then
                    reinf.BP.Position = p.Position
                end
                if reinf.BG and reinf.BG.Parent then
                    reinf.BG.CFrame = p.CFrame
                end
            end
        end
        local rootJoint = char:FindFirstChild("RootJoint", true)
        if rootJoint and aks_stompSavedJoints[rootJoint] then
            local saved = aks_stompSavedJoints[rootJoint]
            pcall(function()
                rootJoint.C0 = saved.C0
                rootJoint.C1 = saved.C1
            end)
        end
        hum.PlatformStand = true
        hum.WalkSpeed     = 0
        hum.JumpPower     = 0
        hum.JumpHeight    = 0
        hum.AutoRotate    = false
        if hum.Sit then hum.Sit = false end
    end
    local AKS_EndStomp
    AKS_EndStomp = function()
        if not aks_stompActive then return end
        aks_stompActive      = false
        aks_stompFixedCFrame = nil
        if aks_stompEndTask then
            pcall(function() task.cancel(aks_stompEndTask) end)
            aks_stompEndTask = nil
        end
        if aks_stompConnectionStep then aks_stompConnectionStep:Disconnect(); aks_stompConnectionStep = nil end
        if aks_stompConnectionBeat then aks_stompConnectionBeat:Disconnect(); aks_stompConnectionBeat = nil end
        if aks_stompConnectionRender then aks_stompConnectionRender:Disconnect(); aks_stompConnectionRender = nil end
        if aks_stompConnectionPre then aks_stompConnectionPre:Disconnect(); aks_stompConnectionPre = nil end
        for _, reinf in pairs(aks_stompReinforce) do
            if reinf.BP then pcall(function() reinf.BP:Destroy() end) end
            if reinf.BG then pcall(function() reinf.BG:Destroy() end) end
        end
        aks_stompReinforce = {}
        -- ★ バーストも同時停止（Stompより長く続くと無限ループの原因になる）
        AKS_StopAntiBlobmanKillBurst()
        AKS_StopRagdollBurst()
        local char = localPlayer.Character
        local hum  = char and char:FindFirstChildOfClass("Humanoid")
        if hum then
            -- ★ 保存値がスタック状態(0等)でも安全な値へ強制復帰
            local ws = aks_stompSaved.WalkSpeed
            if not ws or ws <= 0 then ws = 16 end
            hum.WalkSpeed = ws
            local jp = aks_stompSaved.JumpPower
            if not jp or jp <= 0 then jp = 50 end
            hum.JumpPower = jp
            local jh = aks_stompSaved.JumpHeight
            if not jh or jh <= 0 then jh = 7.2 end
            hum.JumpHeight = jh
            hum.AutoRotate    = true
            hum.PlatformStand = false
            hum.Sit           = false
            -- ★ ラグドール状態から明示的に抜ける
            pcall(function() hum:ChangeState(Enum.HumanoidStateType.GettingUp) end)
            pcall(function() hum:ChangeState(Enum.HumanoidStateType.Running) end)
        end
        if char then
            for p, saved in pairs(aks_stompSavedParts) do
                if p and p.Parent then
                    p.Anchored = saved.Anchored
                    p.AssemblyLinearVelocity  = Vector3.zero
                    p.AssemblyAngularVelocity = Vector3.zero
                end
            end
            local rj = char:FindFirstChild("RootJoint", true)
            if rj and aks_stompSavedJoints[rj] then
                local s = aks_stompSavedJoints[rj]
                pcall(function() rj.C0 = s.C0; rj.C1 = s.C1 end)
            end
        end
        aks_stompSavedParts    = {}
        aks_stompSavedJoints   = {}
        aks_stompTorsoOffsets  = {}
        aks_stompLimbCFrames   = {}
        aks_stompCooldownUntil = tick() + 0.15
    end
    local function AKS_StartStomp(character)
        if not character then return end
        if aks_stompActive then return end
        if tick() < aks_stompCooldownUntil then return end
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        local root     = character:FindFirstChild("HumanoidRootPart")
        if not humanoid or not root then return end
        aks_stompActive  = true
        aks_stompEndTime = tick() + STOMP_DURATION
        AKS_TriggerAntiBlobmanKillBurst()
        AKS_TriggerRagdollBurst()
        aks_stompSaved = {
            WalkSpeed     = humanoid.WalkSpeed,
            JumpPower     = humanoid.JumpPower,
            JumpHeight    = humanoid.JumpHeight,
            AutoRotate    = humanoid.AutoRotate,
            PlatformStand = humanoid.PlatformStand,
        }
        aks_stompSavedParts   = {}
        aks_stompTorsoOffsets = {}
        aks_stompLimbCFrames  = {}
        local rootCF = root.CFrame
        for _, p in ipairs(AKS_GetAllBaseParts(character)) do
            aks_stompSavedParts[p] = { Anchored = p.Anchored }
            p.Anchored = true
            p.AssemblyLinearVelocity  = Vector3.zero
            p.AssemblyAngularVelocity = Vector3.zero
            if AKS_IsTorsoHeadPart(p) then
                aks_stompTorsoOffsets[p] = rootCF:ToObjectSpace(p.CFrame)
            else
                aks_stompLimbCFrames[p] = p.CFrame
            end
        end
        aks_stompSavedJoints = {}
        local rootJoint = character:FindFirstChild("RootJoint", true)
        if rootJoint then
            aks_stompSavedJoints[rootJoint] = { C0 = rootJoint.C0, C1 = rootJoint.C1 }
        end
        aks_stompFixedCFrame = root.CFrame
        aks_stompReinforce = {}
        local FORCE_MULT = 10e10 * STOMP_STRENGTH_MULT
        for _, p in ipairs(AKS_GetTorsoHeadParts(character)) do
            local bp = Instance.new("BodyPosition")
            bp.Name     = "AntiKillStompBP"
            bp.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
            bp.P       = FORCE_MULT
            bp.D       = FORCE_MULT
            bp.Position = p.Position
            bp.Parent  = p
            local bg = Instance.new("BodyGyro")
            bg.Name      = "AntiKillStompBG"
            bg.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
            bg.P         = FORCE_MULT
            bg.D         = FORCE_MULT
            bg.CFrame    = p.CFrame
            bg.Parent    = p
            aks_stompReinforce[p] = { BP = bp, BG = bg }
        end
        humanoid.WalkSpeed     = 0
        humanoid.JumpPower     = 0
        humanoid.JumpHeight    = 0
        humanoid.AutoRotate    = false
        humanoid.PlatformStand = true
        if humanoid.Sit then humanoid.Sit = false end
        if aks_stompEndTask then
            pcall(function() task.cancel(aks_stompEndTask) end)
            aks_stompEndTask = nil
        end
        aks_stompEndTask = task.delay(STOMP_DURATION, AKS_EndStomp)
        if aks_stompConnectionStep then aks_stompConnectionStep:Disconnect(); aks_stompConnectionStep = nil end
        if aks_stompConnectionBeat then aks_stompConnectionBeat:Disconnect(); aks_stompConnectionBeat = nil end
        if aks_stompConnectionRender then aks_stompConnectionRender:Disconnect(); aks_stompConnectionRender = nil end
        if aks_stompConnectionPre then aks_stompConnectionPre:Disconnect(); aks_stompConnectionPre = nil end
        AKS_ApplyStompFrame()
        aks_stompConnectionPre = RunService.PreRender:Connect(function()
            if not aks_stompActive then return end
            AKS_ApplyStompFrame()
        end)
        aks_stompConnectionRender = RunService.RenderStepped:Connect(function()
            if not aks_stompActive then return end
            AKS_ApplyStompFrame()
        end)
        aks_stompConnectionBeat = RunService.Heartbeat:Connect(function()
            if not aks_stompActive then return end
            AKS_ApplyStompFrame()
        end)
        aks_stompConnectionStep = RunService.Stepped:Connect(function(_, _dt)
            if not aks_stompActive then return end
            AKS_ApplyStompFrame()
            if tick() >= aks_stompEndTime then AKS_EndStomp() end
        end)
    end
    local function AKS_FastDetect()
        if not AntiKillStompSys.active then return end
        local character = localPlayer.Character
        if not character then return end
        local grabbed, grabbedPart = AKS_IsGrabbed(character)
        local ragdolled = AKS_IsRagdolled(character)
        if grabbed or ragdolled then
            AKS_StartStomp(character)
        end
        if grabbed then
            if Remotes.Struggle then
                pcall(function() Remotes.Struggle:FireServer(localPlayer) end)
            end
            local humanoid = character:FindFirstChild("Humanoid")
            local rootPart = character:FindFirstChild("HumanoidRootPart")
            if humanoid and rootPart and Remotes.RagdollRemote then
                pcall(function() Remotes.RagdollRemote:FireServer(rootPart, 0.00000000001) end)
            end
            if grabbedPart and grabbedPart:FindFirstChild("PartOwner") then
                pcall(function() grabbedPart.PartOwner.Value = "" end)
            end
            if humanoid and not aks_stompActive then
                humanoid:SetStateEnabled(Enum.HumanoidStateType.Jumping, true)
                humanoid.AutoRotate = true
                if humanoid.Sit then humanoid.Sit = false end
            end
        end
        AKS_StopGrabAnimation(character)
    end
    local function AKS_AntiKillLoop()
        while AntiKillStompSys.active and not Defence._unloaded do
            pcall(AKS_FastDetect)
            RunService.Stepped:Wait()
        end
    end
    local function StartAntiKillStomp()
        if AntiKillStompSys.active then return end
        AntiKillStompSys.active = true
        AntiKillStompSys.task = task.spawn(AKS_AntiKillLoop)
        AntiKillStompSys.fastConns = {
            RunService.Heartbeat:Connect(function()
                if AntiKillStompSys.active then pcall(AKS_FastDetect) end
            end),
            RunService.RenderStepped:Connect(function()
                if AntiKillStompSys.active then pcall(AKS_FastDetect) end
            end),
        }
    end
    local function StopAntiKillStomp()
        AntiKillStompSys.active = false
        if AntiKillStompSys.task then
            pcall(function() task.cancel(AntiKillStompSys.task) end)
            AntiKillStompSys.task = nil
        end
        for _, c in ipairs(AntiKillStompSys.fastConns or {}) do
            pcall(function() c:Disconnect() end)
        end
        AntiKillStompSys.fastConns = {}
        if aks_stompActive then AKS_EndStomp() end
        AKS_StopAntiBlobmanKillBurst()
        AKS_StopRagdollBurst()
    end

    -- Anti Input v2
    local function AntiInputCleanupToy()
        local targetToy = defenceCfg.AntiInputType or "FoodHamburger"
        local toyFolder = workspace:FindFirstChild(localPlayer.Name .. "SpawnedInToys")
        local toy = toyFolder and toyFolder:FindFirstChild(targetToy)
        if toy and Remotes.DestroyToy then
            pcall(function() Remotes.DestroyToy:FireServer(toy) end)
        end
    end
    local function AntiInputGrabRelease(toy)
        local character = localPlayer.Character
        if not (toy and character) then return end
        local head = character:FindFirstChild("Head")
        if not head then return end
        local holdPart = toy:FindFirstChild("HoldPart")
        if not holdPart then return end
        local holdRemote = holdPart:FindFirstChild("HoldItemRemoteFunction")
        local dropRemote = holdPart:FindFirstChild("DropItemRemoteFunction")
        if holdRemote and dropRemote then
            local dropPosition = head.CFrame * CFrame.new(0, 3, 0)
            task.spawn(function()
                pcall(function()
                    holdRemote:InvokeServer(toy, character)
                    local dropDelay = defenceCfg.InputLgDelay or 0
                    if dropDelay > 0 then task.wait(dropDelay) end
                    dropRemote:InvokeServer(toy, dropPosition, dropPosition)
                end)
            end)
        end
    end
    local function AntiInputInitLoop()
        if antiInputV2.hbConn then return end
        antiInputV2.hbConn = RunService.Heartbeat:Connect(function()
            if not defenceState.AntiInputLag or Defence._unloaded then return end
            local targetToy = defenceCfg.AntiInputType or "FoodHamburger"
            local toyFolder = workspace:FindFirstChild(localPlayer.Name .. "SpawnedInToys")
            if not toyFolder then return end
            local toy = toyFolder:FindFirstChild(targetToy)
            if not toy then
                AntiInputCleanupToy()
                local char = localPlayer.Character
                local spawnCFrame = (char and char.PrimaryPart) and char.PrimaryPart.CFrame
                    or CFrame.new(0, 5, 0)
                if Remotes.SpawnToy then
                    pcall(function()
                        Remotes.SpawnToy:InvokeServer(targetToy, spawnCFrame, Vector3.new(0, 90, 0))
                    end)
                end
                for _ = 1, 15 do
                    toy = toyFolder:FindFirstChild(targetToy)
                    if toy then break end
                    task.wait()
                end
            end
            if toy then
                local transparency = defenceCfg.AILTransparency
                if transparency then
                    for _, part in ipairs(toy:GetDescendants()) do
                        if part:IsA("BasePart") and part.Transparency ~= transparency then
                            part.Transparency = transparency
                        end
                    end
                end
                AntiInputGrabRelease(toy)
            end
        end)
    end
    local function AntiInputTerminateLoop()
        if antiInputV2.hbConn then
            antiInputV2.hbConn:Disconnect()
            antiInputV2.hbConn = nil
        end
        AntiInputCleanupToy()
    end
    local function SetAntiInputLag(on)
        defenceState.AntiInputLag = on
        if on then
            AntiInputInitLoop()
            if not antiInputV2.respawnConn then
                antiInputV2.respawnConn = localPlayer.CharacterAdded:Connect(function()
                    if not defenceState.AntiInputLag then return end
                    task.wait(0.5)
                    AntiInputTerminateLoop()
                    task.wait(0.1)
                    AntiInputInitLoop()
                end)
            end
        else
            AntiInputTerminateLoop()
            if antiInputV2.respawnConn then
                antiInputV2.respawnConn:Disconnect()
                antiInputV2.respawnConn = nil
            end
        end
    end

    table.insert(Defence._conns, workspace.ChildAdded:Connect(function(child)
        if not defenceState.AntiExplosion then return end
        if not child:IsA("BasePart") or child.Name ~= "Part" then return end
        local _, hrp, hum = DChar()
        if not hrp or not hum or hum.Health <= 0 then return end
        if (child.Position - hrp.Position).Magnitude <= 20 then
            hrp.Anchored = true
            task.wait(0.02)
            if not hum.SeatPart then hum.Sit = false end
            hrp.AssemblyLinearVelocity = Vector3.zero
            hrp.Anchored = false
        end
    end))

    local mapHole = workspace:FindFirstChild("Map")
    mapHole = mapHole and mapHole:FindFirstChild("Hole")
    mapHole = mapHole and mapHole:FindFirstChild("PoisonSmallHole")
    local extinguish = mapHole and mapHole:FindFirstChild("ExtinguishPart")
    if extinguish then
        pcall(function()
            local tex = extinguish:FindFirstChild("Tex")
            if tex then tex:Destroy() end
            extinguish.Transparency = 1
        end)
        local function bindBurn(character)
            if not character then return end
            local hrp = character:WaitForChild("HumanoidRootPart", 3)
            if not hrp then return end
            table.insert(Defence._conns, hrp.ChildAdded:Connect(function(child)
                if not defenceState.AntiBurn then return end
                if child.Name == "FireParticleEmitter" then
                    child.Enabled = false
                    local light = hrp:FindFirstChild("FireLight")
                    if light then light:Destroy() end
                    pcall(function()
                        local sg = localPlayer.PlayerGui:FindFirstChild("ScreenOverlayGui")
                        local fireFade = sg and sg:FindFirstChild("FireFade")
                        if fireFade then fireFade.Visible = false end
                    end)
                end
            end))
        end
        local ch = DChar()
        if ch then bindBurn(ch) end
        table.insert(Defence._conns, localPlayer.CharacterAdded:Connect(bindBurn))
    end

    local function SetAntiVoid(on)
        defenceState.AntiVoid = on
        if on then
            task.spawn(function()
                while defenceState.AntiVoid and not Defence._unloaded do
                    local _, hrp, hum = DChar()
                    if hrp and hum and hum.Health > 0 then
                        if hrp.Position.Y < -500 or hrp.Position.Y > 10000 then hrp.CFrame = CFrame.new(0, 15, 0) end
                    end
                    task.wait()
                end
            end)
        end
    end
    local function SetAntiSticky(on)
        defenceState.AntiSticky = on
        if on then
            task.spawn(function()
                while defenceState.AntiSticky and not Defence._unloaded do
                    local char = DChar()
                    if char then
                        for _, part in ipairs(char:GetDescendants()) do
                            if part:IsA("BasePart") then
                                for _, other in ipairs(part:GetConnectedParts()) do
                                    if other.Name == "StickyPart" then
                                        for _, child in ipairs(other:GetChildren()) do
                                            if child:IsA("TouchInterest") then child:Destroy() end
                                        end
                                    end
                                end
                            end
                        end
                    end
                    task.wait()
                end
            end)
        end
    end
    local function SetAntiSnowball(on)
        defenceState.AntiSnowball = on
        if on then
            task.spawn(function()
                while defenceState.AntiSnowball and not Defence._unloaded do
                    local char, _, hum = DChar()
                    if char and hum and hum.Health > 0 then
                        for _, part in ipairs(char:GetDescendants()) do
                            if part:IsA("BasePart") and part.Name:lower():find("snow") then
                                pcall(function() part:Destroy() end)
                            end
                        end
                    end
                    task.wait()
                end
            end)
        end
    end
    local function SetAntiBanana(on)
        defenceState.AntiBanana = on
        if on then
            task.spawn(function()
                while defenceState.AntiBanana and not Defence._unloaded do
                    local char, _, hum = DChar()
                    if char and hum and hum.Health > 0 then
                        local rightLeg = char:FindFirstChild("Right Leg")
                        if rightLeg then
                            for _, part in ipairs(rightLeg:GetConnectedParts()) do
                                if part.Name == "Weight" or part.Name == "HitboxPart" or part.Name == "Main" then
                                    pcall(function() part:Destroy() end)
                                end
                            end
                        end
                    end
                    task.wait()
                end
            end)
        end
    end
    local function SetAntiPaint(on)
        defenceState.AntiPaint = on
        if on then
            task.spawn(function()
                while defenceState.AntiPaint and not Defence._unloaded do
                    for _, part in ipairs(workspace:GetDescendants()) do
                        if part:IsA("BasePart") and part.Name == "PaintPlayerPart" and part.CanTouch then part.CanTouch = false end
                    end
                    task.wait(0.05)
                end
            end)
        end
    end
    local aalApplied = false
    local aalUserHold = false
    local aalSyncing = false
    local aalFrames, aalLast = 0, tick()
    local function aalSyncUI(on)
        aalSyncing = true
        pcall(function()
            if Library.Toggles and Library.Toggles.AntiLag then
                Library.Toggles.AntiLag:SetValue(on)
            end
        end)
        aalSyncing = false
    end
    local function SetAntiLag(on, fromAuto)
        if aalSyncing then return end
        defenceState.AntiLag = on
        pcall(function()
            local scripts = localPlayer.PlayerScripts
            local beam = scripts:FindFirstChild("CharacterAndBeamMove")
            if beam then beam.Enabled = not on end
            local sticky = scripts:FindFirstChild("StickyPartsTouchDetection")
            if sticky then sticky.Enabled = not on end
        end)
        if fromAuto then return end
        if on then
            aalUserHold = false
        else
            aalApplied = false
            aalUserHold = true
        end
    end
    table.insert(Defence._conns, RunService.Heartbeat:Connect(function()
        aalFrames = aalFrames + 1
    end))
    local function aalApply(on)
        SetAntiLag(on, true)
        aalApplied = on
        aalSyncUI(on)
    end
    task.spawn(function()
        while not Defence._unloaded do
            task.wait(2)
            local now = tick()
            local elapsed = math.max(now - aalLast, 0.001)
            local fps = aalFrames / elapsed
            aalFrames, aalLast = 0, now
            if defenceState.AutoAntiLag then
                local low = fps < defenceCfg.AntiLagSens
                if low and not defenceState.AntiLag and not aalUserHold then
                    aalApply(true)
                elseif not low then
                    aalUserHold = false
                    if aalApplied and defenceState.AntiLag then
                        aalApply(false)
                    end
                end
            else
                aalApplied = false
            end
        end
    end)

    local function SetAntiInvis(on)
        defenceState.AntiInvis = on
        if on then
            task.spawn(function()
                while defenceState.AntiInvis and not Defence._unloaded do
                    for _, p in ipairs(Players:GetPlayers()) do
                        if p ~= localPlayer then
                            local _, hrp = DChar(p)
                            if hrp then hrp.Massless = false end
                        end
                    end
                    task.wait()
                end
            end)
        end
    end
    local function SetLoopTP(on)
        defenceState.LoopTP = on
        if on then
            task.spawn(function()
                local _, origHrp = DChar()
                local origCf = origHrp and origHrp.CFrame or CFrame.new(0, -5, 0)
                while defenceState.LoopTP and not Defence._unloaded do
                    local _, hrp = DChar()
                    if hrp then hrp.CFrame = CFrame.new(math.random(-1000, 1000), -7.35, math.random(-1000, 1000)) end
                    RunService.RenderStepped:Wait()
                end
                local _, hrp = DChar()
                if hrp then hrp.CFrame = origCf end
            end)
        end
    end
    local waterPartStates = {}
    local function SetWaterWalk(on)
        defenceState.WaterWalk = on
        local alwaysHere = workspace:FindFirstChild("Map")
        alwaysHere = alwaysHere and alwaysHere:FindFirstChild("AlwaysHereTweenedObjects")
        alwaysHere = alwaysHere and alwaysHere:FindFirstChild("Ocean")
        local objModel = alwaysHere and alwaysHere:FindFirstChild("Object")
        objModel = objModel and objModel:FindFirstChild("ObjectModel")
        if not objModel then return end
        for _, part in ipairs(objModel:GetChildren()) do
            if part:IsA("BasePart") then
                local cached = waterPartStates[part]
                if on and not cached then
                    waterPartStates[part] = { part.CanCollide, part.Transparency }
                    part.CanCollide = true
                    if part.Transparency ~= 1 then part.Transparency = 0.5 end
                elseif not on and cached then
                    part.CanCollide = cached[1]
                    part.Transparency = cached[2]
                    waterPartStates[part] = nil
                end
            end
        end
    end
    local function SetDeleteBarriers(on)
        defenceState.DeleteBarriers = on
        local plots = workspace:FindFirstChild("Plots")
        if not plots then return end
        for _, plot in ipairs(plots:GetChildren()) do
            local barrier = plot:FindFirstChild("Barrier")
            if barrier then
                for _, p in ipairs(barrier:GetChildren()) do
                    if p:IsA("BasePart") and p.Name == "PlotBarrier" then p.CanCollide = not on end
                end
            end
        end
    end
    local function SetDestroyVoid(on)
        defenceState.DestroyVoid = on
        pcall(function() workspace.FallenPartsDestroyHeight = on and 0/0 or -100 end)
    end
    local gcEvents = ReplicatedStorage:FindFirstChild("GameCorrectionEvents")
    local gcNotify = gcEvents and gcEvents:FindFirstChild("GameCorrectionsNotify")
    if gcNotify then
        local lastFlag = 0
        local kickFlags = 0
        table.insert(Defence._conns, gcNotify.OnClientEvent:Connect(function(type)
            if type ~= "Jump" and type ~= "Jumping" then return end
            local now = tick()
            if now - lastFlag > 1 then kickFlags = 1; lastFlag = now
            else kickFlags += 1 end
            if defenceState.AutoReset then
                if kickFlags >= 4 and defenceState.AutoLeave then
                    localPlayer:Kick("Resonance (Auto Reset)\nAvoided Kick")
                    return
                end
                local _, _, hum = DChar()
                if hum then
                    hum:ChangeState(Enum.HumanoidStateType.Running)
                    hum:ChangeState(Enum.HumanoidStateType.Dead)
                end
            end
        end))
    end
    task.spawn(function()
        local connection
        local function bind(character)
            if connection then connection:Disconnect(); connection = nil end
            if not character then return end
            local head = character:WaitForChild("Head", 3)
            if not head then return end
            connection = head.ChildAdded:Connect(function(child)
                if not child:IsA("StringValue") or child.Name ~= "PartOwner" then return end
                local grabber = Players:FindFirstChild(child.Value)
                if not grabber or grabber == localPlayer then return end
                if not defenceState.CounterAttack then return end
                local _, gHrp, gHum = DChar(grabber)
                if not gHum or gHum.Health <= 0 then return end
                local method = defenceCfg.CounterMethod
                if method == "Kill" then gHum:ChangeState(Enum.HumanoidStateType.Dead)
                elseif method == "Void" then if gHrp then gHrp.CFrame = CFrame.new(0, 9e9, 0) end
                elseif method == "Fling" then
                    local _, myHrp = DChar()
                    if gHrp and myHrp then gHrp.AssemblyLinearVelocity = myHrp.CFrame.LookVector * 100 + Vector3.new(0, 25, 0) end
                elseif method == "Teleport to Spawn" then if gHrp then gHrp.CFrame = CFrame.new(0, 10, 0) end
                elseif method == "Anchor" then if gHrp then gHrp.Anchored = true end end
            end)
            task.spawn(function()
                while connection and connection.Connected ~= false and not Defence._unloaded do
                    if defenceState.CounterAttack and head and head.Parent then
                        local po = head:FindFirstChild("PartOwner")
                        if po and po.Value ~= "" then
                            local grabber = Players:FindFirstChild(po.Value)
                            if grabber and grabber ~= localPlayer then
                                local _, gHrp, gHum = DChar(grabber)
                                if gHum and gHum.Health > 0 then
                                    local method = defenceCfg.CounterMethod
                                    if method == "Kill" then gHum:ChangeState(Enum.HumanoidStateType.Dead)
                                    elseif method == "Void" and gHrp then gHrp.CFrame = CFrame.new(0, 9e9, 0)
                                    elseif method == "Fling" then
                                        local _, myHrp = DChar()
                                        if gHrp and myHrp then gHrp.AssemblyLinearVelocity = myHrp.CFrame.LookVector * 100 + Vector3.new(0, 25, 0) end
                                    elseif method == "Teleport to Spawn" and gHrp then gHrp.CFrame = CFrame.new(0, 10, 0)
                                    elseif method == "Anchor" and gHrp then gHrp.Anchored = true
                                    end
                                end
                            end
                        end
                    end
                    task.wait()
                end
            end)
        end
        localPlayer.CharacterAdded:Connect(function(c) task.wait(0.5); bind(c) end)
        task.wait(1)
        local c = DChar()
        if c then bind(c) end
    end)
    table.insert(Defence._conns, UserInputService.InputBegan:Connect(function(input, processed)
        if processed or not defenceState.FastEscape then return end
        local held = localPlayer:FindFirstChild("IsHeld")
        if not held or not held.Value then return end
        if input.KeyCode == Enum.KeyCode.Space and Remotes.Struggle then
            pcall(function() Remotes.Struggle:FireServer(localPlayer) end)
        end
    end))
    local gucciBusy = false
    local function TrySitGucci()
        local char, _, hum = DChar()
        if not char or not hum or hum.Health <= 0 then return false end
        if hum.SeatPart then return true end
        if hum.PlatformStand then RecoverRagdoll(hum); return false end
        local inv = workspace:FindFirstChild(localPlayer.Name .. "SpawnedInToys")
        local targetName = defenceCfg.GucciType
        if targetName == "CreatureBlobman" and inv then
            local blob = inv:FindFirstChild("CreatureBlobman")
            if not blob then
                if Remotes.SpawnToy then
                    pcall(function() Remotes.SpawnToy:InvokeServer("CreatureBlobman", CFrame.new(0, 1000000, 0), Vector3.zero) end)
                end
                task.wait(0.5)
                blob = inv:FindFirstChild("CreatureBlobman")
                if not blob then return false end
            end
            local seat = blob:FindFirstChild("VehicleSeat")
            if not seat then seat = blob:WaitForChild("VehicleSeat", 0.5); if not seat then return false end end
            if seat.Occupant and seat.Occupant ~= hum then
                local blobScript = blob:FindFirstChild("BlobmanSeatAndOwnerScript")
                local grab = blobScript and blobScript:FindFirstChild("CreatureGrab")
                local release = blobScript and blobScript:FindFirstChild("CreatureRelease")
                local rd = blob:FindFirstChild("RightDetector")
                local ld = blob:FindFirstChild("LeftDetector")
                if grab then
                    for _, det in ipairs({rd, ld}) do
                        if det then
                            local weld = det:FindFirstChild("RightWeld") or det:FindFirstChild("LeftWeld")
                            if weld then
                                local occ = seat.Occupant
                                local otherRoot = occ.Parent and (occ.Parent:FindFirstChild("HumanoidRootPart") or occ.Parent:FindFirstChild("realHrp"))
                                if otherRoot then
                                    pcall(function() grab:FireServer(det, otherRoot, weld) end)
                                    if release then pcall(function() release:FireServer(weld, otherRoot) end) end
                                end
                            end
                        end
                    end
                    task.wait(0.1)
                end
            end
            if not seat.Occupant or seat.Occupant == hum then
                pcall(function() seat:Sit(hum) end)
                return hum.SeatPart == seat
            end
        end
        return false
    end
    local function SetGucci(on)
        defenceState.Gucci = on
        if not on then gucciBusy = false; return end
        if gucciBusy then return end
        gucciBusy = true
        task.spawn(function()
            while defenceState.Gucci and not Defence._unloaded do
                local char, _, hum = DChar()
                local held = localPlayer:FindFirstChild("IsHeld")
                local heldVal = held and held.Value or false
                if char and hum and hum.Health > 0 and not heldVal then
                    if not hum.SeatPart then TrySitGucci() end
                end
                task.wait(0.1)
            end
            gucciBusy = false
        end)
    end

    -- UI
    local AntiGroup = Tabs.Defence:AddLeftGroupbox("Antis", "shield")
    AntiGroup:AddToggle("AntiGrab", { Text = "Anti Grab", Default = false,
        Callback = function(v) defenceState.AntiGrab = v; if v then RunAntiGrab() end end })
    AntiGroup:AddToggle("AntiExplosion", { Text = "Anti Explosion", Default = false,
        Callback = function(v) defenceState.AntiExplosion = v end })
    AntiGroup:AddToggle("AntiBurn", { Text = "Anti Burn", Default = false,
        Callback = function(v) defenceState.AntiBurn = v end })
    AntiGroup:AddToggle("AntiVoid", { Text = "Anti Void", Default = false, Callback = SetAntiVoid })
    AntiGroup:AddToggle("AntiBlobman", { Text = "Anti Blobman", Default = false, Callback = SetAntiBlobman })
    AntiGroup:AddToggle("AntiBlobKill", {
        Text = "Anti Blob Kill", Default = false,
        Callback = function(v) defenceState.AntiBlobKill = v; ToggleAntiBlobmanKill(v) end,
    })
    AntiGroup:AddToggle("AntiKill", {
        Text = "Anti Kill", Default = false,
        Callback = function(v) defenceState.AntiKill = v
            if v then StartAntiKillStomp() else StopAntiKillStomp() end
        end,
    })
    AntiGroup:AddToggle("AntiKillBlob", {
        Text = "Anti Kill (Blob)", Default = false,
        Callback = function(v) defenceState.AntiKillBlob = v
            if v then AK_start() else AK_stop() end
        end,
    })
    AntiGroup:AddToggle("AntiKillDesync", { Text = "Anti Kill (Desync)", Default = false,
        Callback = function(v) defenceState.AntiKillDesync = v; D_SetDesync(v) end })
    AntiGroup:AddToggle("AntiRagdollKill", { Text = "Anti Ragdoll Kill", Default = false,
        Callback = function(v) defenceState.AntiRagdollKill = v
            if v then StartAntiRagdollKill() else StopAntiRagdollKill() end
        end })
    AntiGroup:AddToggle("AntiInputLag", { Text = "Anti Input", Default = false, Callback = SetAntiInputLag })
    AntiGroup:AddToggle("AntiSticky", { Text = "Anti Sticky", Default = false, Callback = SetAntiSticky })
    AntiGroup:AddToggle("AntiSnowball", { Text = "Anti Snowball", Default = false, Callback = SetAntiSnowball })
    AntiGroup:AddToggle("AntiBanana", { Text = "Anti Banana", Default = false, Callback = SetAntiBanana })
    AntiGroup:AddToggle("AntiPaint", { Text = "Anti Paint", Default = false, Callback = SetAntiPaint })
    AntiGroup:AddToggle("AntiLag", { Text = "Anti Lag", Default = false, Callback = SetAntiLag })
    AntiGroup:AddToggle("AutoAntiLag", { Text = "Auto Anti Lag", Default = true,
        Callback = function(v) defenceState.AutoAntiLag = v end })
    AntiGroup:AddToggle("AutoReset", { Text = "Auto Reset", Default = true,
        Callback = function(v) defenceState.AutoReset = v end })
    AntiGroup:AddToggle("AntiPCLDBreak", {
        Text = "Anti PCLD Break", Default = false,
        Callback = function(v) defenceState.AntiPCLDBreak = v
            if v then StartPCLDBreak() else StopPCLDBreak() end
        end,
    })
    AntiGroup:AddToggle("AntiInvis", { Text = "Anti Invis", Default = false, Callback = SetAntiInvis })
    AntiGroup:AddToggle("LoopTP", { Text = "Loop TP", Default = false, Callback = SetLoopTP })
    AntiGroup:AddToggle("GucciAntiGrab", { Text = "GUCCI", Default = false, Callback = SetGucci })

    local MiscGroup = Tabs.Defence:AddRightGroupbox("Miscellaneous", "bolt")
    MiscGroup:AddToggle("DisblVoid", { Text = "Disable Void", Default = true, Callback = SetDestroyVoid })
    MiscGroup:AddToggle("WaterWalk", { Text = "Water Walk", Default = false, Callback = SetWaterWalk })
    MiscGroup:AddToggle("DeleteBarriers", { Text = "Noclip Barrier", Default = false, Callback = SetDeleteBarriers })
    MiscGroup:AddToggle("FastEscape", { Text = "Fast Escape", Default = false,
        Callback = function(v) defenceState.FastEscape = v end })
    MiscGroup:AddLabel("Last grabbed by: nobody")

    local CA = Tabs.Defence:AddRightGroupbox("Counter-attack", "airplay")
    CA:AddDropdown("CADropdown", {
        Values = { "Grab", "Kill", "Void", "Fling", "Teleport to Spawn", "Anchor" },
        Default = "Kill", Multi = false, Text = "Consequences",
        Callback = function(v) defenceCfg.CounterMethod = v end,
    })
    CA:AddToggle("CAToggle", { Text = "Counter Attack", Default = false,
        Callback = function(v) defenceState.CounterAttack = v end })

    local Cfg = Tabs.Defence:AddRightGroupbox("Config", "settings")
    Cfg:AddSlider("AntiLagSens", { Text = "Auto Anti-Lag Sensitivity",
        Default = 3, Min = 1, Max = 20, Suffix = " FPS",
        Callback = function(v) defenceCfg.AntiLagSens = v end })
    Cfg:AddToggle("AutoLeave", { Text = "Auto Leave", Default = true,
        Callback = function(v) defenceState.AutoLeave = v end })
    Cfg:AddDropdown("AGTDropdown", { Values = { "Normal", "No Ragdoll", "Anti-Kill", "Escapes Anything, but buggy" },
        Default = "Normal", Multi = false, Text = "Anti-Grab Type",
        Callback = function(v) defenceCfg.AGType = v end })
    Cfg:AddDropdown("GTDropdown", { Values = { "Blobman", "Tractor", "Train", "Sleigh" },
        Default = "Blobman", Multi = false, Text = "GUCCI Type",
        Callback = function(v)
            if v == "Blobman" then defenceCfg.GucciType = "CreatureBlobman"
            elseif v == "Tractor" then defenceCfg.GucciType = "TractorGreen"
            elseif v == "Train" then defenceCfg.GucciType = "Train"
            elseif v == "Sleigh" then defenceCfg.GucciType = "SantaSleigh" end
        end })
    Cfg:AddDropdown("AITDropdown", {
        Values = { "FoodHamburger", "FoodBanana", "FoodPizzaCheese", "FoodDonut", "FoodBroccoli", "CupMugWhite" },
        Default = "FoodHamburger", Multi = false, Text = "Anti-Net Owner Type",
        Callback = function(v)
            defenceCfg.AntiInputType = v
            if defenceState.AntiInputLag then AntiInputCleanupToy() end
        end })
    Cfg:AddSlider("AntiInpLagDel", { Text = "Grab & Drop Delay",
        Default = 0.05, Min = 0, Max = 0.3, Suffix = " sec", Rounding = 2,
        Callback = function(v) defenceCfg.InputLgDelay = v end })
    Cfg:AddSlider("ItemTransAK", { Text = "Item Transparency",
        Default = 1, Min = 0, Max = 1, Rounding = 2,
        Callback = function(v) defenceCfg.AILTransparency = v end })

end)
if not okDef then warn("[Defence] 初期化失敗: " .. tostring(errDef)) end

-- ============================================================
-- Blob Kill
-- ============================================================
local okBlob, errBlob = pcall(function()
    local RS = ReplicatedStorage
    local plr = localPlayer
    local MenuToys = RS:FindFirstChild("MenuToys")
    local SpawnToyRemote = MenuToys and MenuToys:FindFirstChild("SpawnToyRemoteFunction")
    if not SpawnToyRemote then warn("[BlobKill] SpawnToyRemoteFunction が見つかりません"); return end

    local charCache = setmetatable({}, { __mode = "k" })
    local function Char(player)
        player = player or plr
        local cached = charCache[player]
        if cached and cached.Character and cached.Character.Parent
            and cached.RootPart and cached.RootPart.Parent
            and cached.Humanoid and cached.Humanoid.Parent then
            return cached.Character, cached.RootPart, cached.Humanoid
        end
        local character = player.Character
        if not character then return end
        local root = character:FindFirstChild("realHrp") or character:FindFirstChild("HumanoidRootPart")
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        charCache[player] = { Character = character, RootPart = root, Humanoid = humanoid }
        return character, root, humanoid
    end
    local function GetBlobFolder() return workspace:FindFirstChild(plr.Name .. "SpawnedInToys") end
    local bool = { BypassAntiBlob1 = false }
    local etc = { TargetPLR = nil, Session = 0, SpawnConn = nil }

    local function IsRagdolled(hum)
        if not hum then return false end
        if hum.PlatformStand then return true end
        local s = hum:GetState()
        return s == Enum.HumanoidStateType.Ragdoll or s == Enum.HumanoidStateType.Physics
            or s == Enum.HumanoidStateType.PlatformStanding or s == Enum.HumanoidStateType.FallingDown
    end
    local function RecoverRagdoll(hum)
        if not hum then return end
        if IsRagdolled(hum) then
            pcall(function() hum:ChangeState(Enum.HumanoidStateType.GettingUp) end)
            pcall(function() hum.PlatformStand = false end)
        end
    end

    local lastFlatLook = Vector3.new(0, 0, -1)
    local function MakeUprightCFrame(cf)
        local look = cf.LookVector
        local flat = Vector3.new(look.X, 0, look.Z)
        if flat.Magnitude < 1e-3 then flat = lastFlatLook else flat = flat.Unit; lastFlatLook = flat end
        local theta = math.atan2(-flat.X, -flat.Z)
        return CFrame.new(cf.Position) * CFrame.Angles(0, theta, 0)
    end
    local function BuildKillCFrame(targetRoot)
        local look = targetRoot.CFrame.LookVector
        local flat = Vector3.new(look.X, 0, look.Z)
        if flat.Magnitude > 1e-3 then flat = flat.Unit; lastFlatLook = flat else flat = lastFlatLook end
        local frontPos = targetRoot.Position + flat * 6
        local theta = math.atan2(flat.X, flat.Z)
        return CFrame.new(frontPos) * CFrame.Angles(0, theta, 0)
    end
    local function ForceDeath(hum)
        if not hum or not hum.Parent then return end
        for _, part in ipairs(hum.Parent:GetChildren()) do
            if part:IsA("BasePart") then part.CFrame = CFrame.new(-999999999999, 9999999999999, -999999999999) end
        end
        task.wait()
        hum.Sit = false
        hum.BreakJointsOnDeath = false
        hum:ChangeState(Enum.HumanoidStateType.Dead)
    end
    local function EvictOccupant(blob, seat, selfHum)
        if not (blob and seat and selfHum) then return false end
        local occ = seat.Occupant
        if not occ or occ == selfHum then return false end
        local otherChar = occ.Parent
        if not otherChar then return false end
        local otherRoot = otherChar:FindFirstChild("HumanoidRootPart") or otherChar:FindFirstChild("realHrp")
        if not otherRoot then return false end
        local blobScript = blob:FindFirstChild("BlobmanSeatAndOwnerScript")
        if not blobScript then return false end
        local grab = blobScript:FindFirstChild("CreatureGrab")
        local release = blobScript:FindFirstChild("CreatureRelease")
        if not grab then return false end
        local rd = blob:FindFirstChild("RightDetector")
        local ld = blob:FindFirstChild("LeftDetector")
        local function tryPair(detector, weldName)
            if not detector then return end
            local weld = detector:FindFirstChild(weldName)
            if not weld then return end
            pcall(function() grab:FireServer(detector, otherRoot, weld) end)
            if release then pcall(function() release:FireServer(weld, otherRoot) end) end
        end
        for _ = 1, 4 do
            if not occ.Parent or seat.Occupant ~= occ then return true end
            tryPair(rd, "RightWeld")
            tryPair(ld, "LeftWeld")
            RunService.Stepped:Wait()
            if seat.Occupant ~= occ then return true end
        end
        return seat.Occupant ~= occ
    end
    local EnsureSeated, SpawnToyBlob
    SpawnToyBlob = function(toyName, cf)
        if type(toyName) ~= "string" or toyName == "" then return end
        local inv = GetBlobFolder() or workspace:WaitForChild(plr.Name .. "SpawnedInToys", 3)
        if not inv then return end
        local existing = inv:FindFirstChild(toyName)
        if existing and existing.Parent then return existing end
        local _, hrp = Char()
        if not hrp then return end
        local spawnCF = cf or (hrp.CFrame + Vector3.new(0, 15, 0))
        local result, conn
        conn = inv.ChildAdded:Connect(function(c) if c.Name == toyName then result = c end end)
        task.spawn(function()
            pcall(function() SpawnToyRemote:InvokeServer(toyName, CFrame.new(spawnCF.Position) + Vector3.new(0, 0, 20), Vector3.zero) end)
        end)
        local t = tick()
        while not result and tick() - t < 1.5 do RunService.Heartbeat:Wait() end
        conn:Disconnect()
        return result
    end
    EnsureSeated = function()
        local _, _, hum = Char()
        if not hum or hum.Health <= 0 then return false end
        if hum.SeatPart then return true end
        local inv = GetBlobFolder()
        if not inv then return false end
        local b = inv:FindFirstChild("CreatureBlobman")
        if not b then b = SpawnToyBlob("CreatureBlobman"); if not b or not b.Parent then return false end end
        local s = b:FindFirstChild("VehicleSeat")
        if not s then s = b:WaitForChild("VehicleSeat", 0.3); if not s then return false end end
        local occ = s.Occupant
        if occ and occ ~= hum then
            EvictOccupant(b, s, hum)
            if s.Occupant and s.Occupant ~= hum then return false end
        end
        pcall(function() s:Sit(hum) end)
        return hum.SeatPart == s
    end

    local function LoopKillBlob(value)
        bool.BypassAntiBlob1 = value and true or false
        if etc.SpawnConn then etc.SpawnConn:Disconnect(); etc.SpawnConn = nil end
        if not value then etc.Session = etc.Session + 1; return end
        local targets = {}
        for p, v in pairs(Config.SelectedPlayers or {}) do
            if v and p and p.Parent then table.insert(targets, p) end
        end
        if #targets == 0 then warn("[BlobKill] ターゲットが選択されていません"); return end
        etc.TargetPLR = targets[1]
        EnsureSeated()
        etc.Session = etc.Session + 1
        local mySession = etc.Session

        local function KillOnce()
            if not bool.BypassAntiBlob1 or mySession ~= etc.Session then return end
            local char0 = Char()
            if not char0 then return end
            local okCF, rawOldCF = pcall(function() return char0:GetPivot() end)
            local oldCF = okCF and MakeUprightCFrame(rawOldCF) or nil
            local function ReturnToOrigin()
                if not oldCF then return end
                for i = 1, 4 do
                    local cc, chrp = Char()
                    if cc and cc.Parent then pcall(function() cc:PivotTo(oldCF) end) end
                    if chrp and chrp.Parent then
                        chrp.AssemblyLinearVelocity = Vector3.zero
                        chrp.AssemblyAngularVelocity = Vector3.zero
                    end
                    if i < 4 then RunService.Stepped:Wait() end
                end
            end
            local died = false
            local returned = false
            local diedConn = nil
            local lastHum = nil
            while bool.BypassAntiBlob1 and mySession == etc.Session and not died do
                local curChar, curHrp, curHum = Char()
                if not curChar or not curHrp or not curHum or curHum.Health <= 0 then break end
                local c = etc.TargetPLR.Character
                local root = c and c:FindFirstChild("HumanoidRootPart")
                local targetHum = c and c:FindFirstChildOfClass("Humanoid")
                if targetHum and targetHum ~= lastHum then
                    if diedConn then diedConn:Disconnect() end
                    lastHum = targetHum
                    diedConn = targetHum.Died:Connect(function() died = true end)
                end
                if not targetHum or not targetHum.Parent or targetHum.Health <= 0 then died = true end
                if died then break end
                if root then
                    if not curHum.SeatPart then EnsureSeated() end
                    local inv = GetBlobFolder()
                    local b = inv and inv:FindFirstChild("CreatureBlobman")
                    local bs = b and b:FindFirstChild("BlobmanSeatAndOwnerScript")
                    local rd = b and b:FindFirstChild("RightDetector")
                    local rw = rd and rd:FindFirstChild("RightWeld")
                    local g = bs and bs:FindFirstChild("CreatureGrab")
                    local r = bs and bs:FindFirstChild("CreatureRelease")
                    if g and r and rw and curHum.SeatPart then
                        local killCF = BuildKillCFrame(root)
                        pcall(function() curChar:PivotTo(killCF) end)
                        if curHrp.Parent then
                            curHrp.AssemblyLinearVelocity = Vector3.zero
                            curHrp.AssemblyAngularVelocity = Vector3.zero
                        end
                        pcall(function() g:FireServer(rd, root, rw) end)
                        pcall(function() r:FireServer(rw, root) end)
                        local ownerOk, isOwner = pcall(isnetworkowner, root)
                        if ownerOk and isOwner then
                            pcall(ForceDeath, targetHum)
                            died = true
                            ReturnToOrigin()
                            returned = true
                            break
                        end
                    end
                end
                RunService.Stepped:Wait()
            end
            if diedConn then diedConn:Disconnect() end
            if died and not returned then ReturnToOrigin() end
        end
        if etc.TargetPLR.Character then task.spawn(KillOnce) end
        etc.SpawnConn = etc.TargetPLR.CharacterAdded:Connect(function()
            if not bool.BypassAntiBlob1 then return end
            task.defer(KillOnce)
        end)
    end

    local BlobGroup = Tabs.Target:AddRightGroupbox("Blob", "skull")
    BlobGroup:AddToggle("BlobKillToggle", {
        Text = "Blob Kill", Default = false,
        Callback = function(value)
            LoopKillBlob(value)
            if value then
                task.spawn(function()
                    while bool.BypassAntiBlob1 do
                        pcall(EnsureSeated)
                        task.wait(0.1)
                    end
                end)
            end
        end,
    })
    BlobGroup:AddLabel("enjoy")
end)
if not okBlob then warn("[BlobKill] 初期化失敗: " .. tostring(errBlob)) end

-- ============================================================
-- Break (Remove Gucci)
-- ============================================================
local okBreak, errBreak = pcall(function()
    local BreakGroup = Tabs.Target:AddRightGroupbox("Break", "hammer")
    local function BChar(player)
        player = player or localPlayer
        local char = player.Character
        if not char then return end
        local root = char:FindFirstChild("realHrp") or char:FindFirstChild("HumanoidRootPart")
        local hum = char:FindFirstChildOfClass("Humanoid")
        return char, root, hum
    end
    local function GetInventory(player)
        local spawnedToys = workspace:FindFirstChild(player.Name .. "SpawnedInToys")
        local plotItems = nil
        local plots = workspace:FindFirstChild("Plots")
        local plotItemsFolder = workspace:FindFirstChild("PlotItems")
        if plots and plotItemsFolder then
            for _, plot in pairs(plots:GetChildren()) do
                local plotSign = plot:FindFirstChild("PlotSign")
                local owners = plotSign and plotSign:FindFirstChild("ThisPlotsOwners")
                if owners then
                    for _, owner in pairs(owners:GetChildren()) do
                        if owner:IsA("StringValue") and owner.Value == player.Name then
                            plotItems = plotItemsFolder:FindFirstChild(plot.Name)
                            break
                        end
                    end
                end
                if plotItems then break end
            end
        end
        return spawnedToys, plotItems
    end
    local seatBroken = setmetatable({}, { __mode = "k" })
    local seatProcessing = setmetatable({}, { __mode = "k" })

    local function BreakSeat(seat)
        if not seat or not seat.Parent then return end
        if seatBroken[seat] or seatProcessing[seat] then return end
        if not (seat:IsA("VehicleSeat") or seat:IsA("Seat")) then return end
        if seat.Occupant then return end
        if Defence._unloaded then return end
        local myChar, myRoot, myHum = BChar()
        if not myChar or not myHum or myHum.Health <= 0 then return end
        seatProcessing[seat] = true
        if myHum.Sit then myHum.Sit = false; task.wait(0.1) end
        local gotSeatWeld = false
        local gotControlScript = false
        local controlConn = myChar.ChildAdded:Connect(function(child)
            if child:IsA("LocalScript") and child.Name:lower():find("control") then
                child.Enabled = false; child:Destroy(); gotControlScript = true
            end
        end)
        local weldConn = seat.ChildAdded:Connect(function(child)
            if child.Name == "SeatWeld" then
                child.Enabled = false; child:Destroy(); gotSeatWeld = true
            end
        end)
        local startTime = tick()
        while true do
            pcall(function() seat:Sit(myHum) end)
            task.wait()
            if gotSeatWeld or (tick() - startTime > 0.5) or not seat.Parent
                or not myHum.Parent or myHum.Health <= 0 or Defence._unloaded then break end
        end
        if myHum.Parent then myHum.Sit = false end
        if gotSeatWeld then
            local ws = tick()
            while not gotControlScript and myChar.Parent and myHum.Parent
                and myHum.Health > 0 and (tick() - ws) < 0.5 and not Defence._unloaded do
                task.wait()
            end
        end
        if controlConn then controlConn:Disconnect() end
        seatProcessing[seat] = nil
        if not gotSeatWeld then
            if myHum.Parent then myHum.Sit = true; task.wait(0.05); myHum.Sit = false end
            if weldConn then weldConn:Disconnect() end
            return
        end
        seatBroken[seat] = true
        if weldConn then weldConn:Disconnect() end
        local monitorConn
        monitorConn = seat.ChildAdded:Connect(function(child)
            local _, myRoot2 = BChar()
            if child.Name == "SeatWeld" and child.Part1 ~= myRoot2 then
                seatBroken[seat] = nil
                if monitorConn then monitorConn:Disconnect() end
            end
        end)
    end

    local function RemoveGucciFromTarget(target)
        if not target or target == localPlayer or not target.Parent then return false end
        if Defence._unloaded then return false end
        local _, _, myHum = BChar()
        local _, _, tgtHum = BChar(target)
        if not myHum or myHum.Health <= 0 then return false end
        local tgtToys, tgtPlot = GetInventory(target)
        local targetSeat = tgtHum and tgtHum.SeatPart
        if targetSeat and tgtHum.Sit == false then
            seatBroken[targetSeat] = nil
            BreakSeat(targetSeat)
            return true
        end
        local didWork = false
        local function scanFolder(folder)
            if not folder then return end
            for _, item in pairs(folder:GetChildren()) do
                if Defence._unloaded then return end
                if item:IsA("Model") then
                    local seat = item:FindFirstChildWhichIsA("VehicleSeat")
                        or item:FindFirstChildWhichIsA("Seat")
                    if seat then BreakSeat(seat); didWork = true end
                end
            end
        end
        scanFolder(tgtToys)
        scanFolder(tgtPlot)
        return didWork
    end

    local loopRunning = false
    local loopGen = 0
    local function StartLoop()
        if loopRunning then return end
        loopRunning = true
        loopGen = loopGen + 1
        local myGen = loopGen
        task.spawn(function()
            while loopRunning and myGen == loopGen and not Defence._unloaded do
                if not (Config.SelectedPlayers and next(Config.SelectedPlayers)) then
                    task.wait(0.5)
                else
                    for player, selected in pairs(Config.SelectedPlayers) do
                        if not loopRunning or myGen ~= loopGen or Defence._unloaded then break end
                        if selected and player and player.Parent and player ~= localPlayer then
                            pcall(RemoveGucciFromTarget, player)
                            task.wait()
                        end
                    end
                    task.wait(0.3)
                end
            end
            loopRunning = false
        end)
    end
    local function StopLoop() loopRunning = false; loopGen = loopGen + 1 end

    BreakGroup:AddToggle("RemoveGucciToggle", {
        Text = "Remove Gucci", Default = false,
        Callback = function(v) if v then StartLoop() else StopLoop() end end,
    })
    BreakGroup:AddButton({
        Text = "Remove Gucci Now", DoubleClick = false,
        Callback = function()
            if not (Config.SelectedPlayers and next(Config.SelectedPlayers)) then return end
            for player, selected in pairs(Config.SelectedPlayers) do
                if selected and player and player.Parent and player ~= localPlayer then
                    task.spawn(function() pcall(RemoveGucciFromTarget, player) end)
                end
            end
        end,
    })
    BreakGroup:AddButton({
        Text = "Fix Gucci Remover", DoubleClick = false,
        Callback = function() table.clear(seatBroken); table.clear(seatProcessing) end,
    })
    BreakGroup:AddLabel("enjoy")
end)
if not okBreak then warn("[Break] 初期化失敗: " .. tostring(errBreak)) end

-- ============================================================
-- Void Kill + Pen Kill
-- ============================================================
local okVoid, errVoid = pcall(function()
    local RS = ReplicatedStorage
    local plr = localPlayer
    local GrabEvents = RS:WaitForChild("GrabEvents", 10)
    local SetNetworkOwner = GrabEvents and GrabEvents:WaitForChild("SetNetworkOwner", 10)
    local DestroyGrabLine = GrabEvents and GrabEvents:FindFirstChild("DestroyGrabLine")
    local VoidPartOwnerCache = setmetatable({}, { __mode = "k" })
    local VoidStates = { Owning = false }
    local VoidDirectGrab = false
    local VoidKillingPlayers = {}
    local VOID_NAN = 0/0
    pcall(function() workspace.FallenPartsDestroyHeight = VOID_NAN end)

    local function VoidChar(arg)
        if arg == nil then arg = plr end
        if arg then
            local c = arg.Character
            if c then
                local hrp = c:FindFirstChild("realHrp") or c:FindFirstChild("HumanoidRootPart")
                local hum = c:FindFirstChildOfClass("Humanoid") or c:FindFirstChild("Humanoid")
                return c, hrp, hum
            end
        end
    end
    local function VoidIsPartOwner(part)
        if not (part and part:IsA("BasePart")) then return false end
        local c = VoidPartOwnerCache[part]
        if c and c.Parent then return c.Value == plr.Name end
        local p = part.Parent
        local head = part.Name == "HumanoidRootPart" and p and p:FindFirstChild("Head")
        head = head and head:FindFirstChild("PartOwner")
        if head and head.Value == plr.Name then VoidPartOwnerCache[part] = head; return true end
        local po = part:FindFirstChild("PartOwner")
        if po and po.Value == plr.Name then VoidPartOwnerCache[part] = po; return true end
        p = p and p:FindFirstChild("PartOwner", true)
        if p then VoidPartOwnerCache[part] = p; return p.Value == plr.Name end
        return false
    end
    local function VoidGrab(part, cf)
        local _, hrp, hum = VoidChar()
        if not hrp or not hum or hum.Health == 0 then return end
        if not part or not part.Parent or not part:IsA("BasePart") then return end
        local base = (cf or hrp.CFrame) * CFrame.new(0, 1.593, 0)
        local goal = part.CFrame
        if not VoidDirectGrab then goal = CFrame.new(base.Position, goal.Position) end
        if SetNetworkOwner then pcall(function() SetNetworkOwner:FireServer(part, goal) end) end
    end
    local function VoidSNO(part, timeout, cond)
        local ch, hrp, hum = VoidChar()
        local head = ch and ch:FindFirstChild("Head")
        if not (head and hrp and hum and hum.Health > 0) then return false end
        if not part or not part:IsA("BasePart") or not part.Parent then return false end
        if VoidIsPartOwner(part) then return true end
        if VoidStates.Owning or (cond and not cond()) then return false end
        local far = (hrp.Position - part.Position).Magnitude >= 31
        local f_h, f_hrp, f_pin = CFrame.new(), CFrame.new(), CFrame.new()
        local conn
        local function pinClient()
            f_hrp, f_h, f_pin = hrp.CFrame, head.CFrame, hrp.CFrame
            RunService:BindToRenderStep("VoidPin", Enum.RenderPriority.Camera.Value - 1, function()
                hrp.CFrame = f_hrp; head.CFrame = f_h
            end)
            conn = RunService.Heartbeat:Connect(function()
                f_hrp, f_h = hrp.CFrame, head.CFrame
                hrp.CFrame, head.CFrame = f_pin, f_pin
            end)
        end
        local function unpinClient()
            pcall(RunService.UnbindFromRenderStep, RunService, "VoidPin")
            if conn then conn:Disconnect(); conn = nil end
            head.CFrame, hrp.CFrame = f_h, f_hrp
        end
        VoidStates.Owning = true
        local ok, err = pcall(function()
            if far then pinClient() end
            timeout = timeout or 0.65
            local deadline = tick() + timeout
            while part.Parent and not VoidIsPartOwner(part)
                  and hum.Health ~= 0 and hrp.Parent
                  and (not cond or cond()) and tick() < deadline do
                if far then f_pin = part.CFrame - Vector3.new(0, 22, 0) end
                RunService.Heartbeat:Wait()
                VoidGrab(part, far and f_pin or nil)
            end
        end)
        if far then pcall(unpinClient) end
        VoidStates.Owning = false
        if not ok then warn("[VoidSNO]", err) end
        return VoidIsPartOwner(part)
    end
    local function VoidFindRootPart(model)
        if not model or not model:IsA("Model") then return end
        local best
        for _, v in ipairs(model:GetDescendants()) do
            if v:IsA("BasePart") and not v.Anchored and v.Name ~= "Button" then
                best = best or v
                if (v.AssemblyRootPart or v) == v then return v end
            end
        end
        return best
    end
    local function VoidPivotTo(model, cf)
        if not model or not model:IsA("Model") then return false end
        local delta = cf * model:GetPivot():Inverse()
        local parts = model:GetDescendants()
        local upd = {}
        for i, v in ipairs(parts) do
            if v:IsA("BasePart") then
                local root = v.AssemblyRootPart
                if root and not v.Anchored and not root.Anchored then upd[i] = delta * v.CFrame end
            end
        end
        for k, v in pairs(upd) do parts[k].CFrame = v end
        return true
    end
    local GroundBreakActive = true
    local GroundBreakCache = {}
    local GroundBreakOwnerCache = {}
    local function GetMyStandingParts()
        local result = {}
        local myChar = plr.Character
        local myHrp = myChar and myChar:FindFirstChild("HumanoidRootPart")
        if not myHrp then return result end
        local params = RaycastParams.new()
        params.FilterType = Enum.RaycastFilterType.Exclude
        params.FilterDescendantsInstances = {myChar}
        params.IgnoreWater = true
        for _, off in ipairs({Vector3.new(0,0,0), Vector3.new(3,0,0), Vector3.new(-3,0,0), Vector3.new(0,0,3), Vector3.new(0,0,-3)}) do
            local hit = workspace:Raycast(myHrp.Position + off, Vector3.new(0, -15, 0), params)
            if hit and hit.Instance and hit.Instance:IsA("BasePart") then result[hit.Instance] = true end
        end
        return result
    end
    local function ClientGroundBreak(position, radius, duration)
        if not GroundBreakActive or not position then return 0 end
        radius = radius or 10; duration = duration or 0.2
        local params = RaycastParams.new()
        params.FilterType = Enum.RaycastFilterType.Exclude
        local excludeList = {}
        for _, p in ipairs(Players:GetPlayers()) do
            if p.Character then table.insert(excludeList, p.Character) end
        end
        params.FilterDescendantsInstances = excludeList
        params.IgnoreWater = true
        local offsets = {
            Vector3.new(0,0,0), Vector3.new(radius,0,0), Vector3.new(-radius,0,0),
            Vector3.new(0,0,radius), Vector3.new(0,0,-radius),
            Vector3.new(radius,0,radius), Vector3.new(-radius,0,-radius),
            Vector3.new(radius,0,-radius), Vector3.new(-radius,0,radius),
        }
        local myParts = GetMyStandingParts()
        local found, seen = {}, {}
        for _, off in ipairs(offsets) do
            local origin = position + off + Vector3.new(0, 6, 0)
            local hit = workspace:Raycast(origin, Vector3.new(0, -80, 0), params)
            if hit and hit.Instance and hit.Instance:IsA("BasePart") and hit.Instance.CanCollide then
                if not myParts[hit.Instance] and not seen[hit.Instance] then
                    seen[hit.Instance] = true
                    table.insert(found, hit.Instance)
                end
            end
        end
        if #found == 0 then return 0 end
        for _, part in ipairs(found) do
            if SetNetworkOwner then
                pcall(function() SetNetworkOwner:FireServer(part, CFrame.new(part.Position)) end)
                GroundBreakOwnerCache[part] = true
            end
            if part.CanCollide then GroundBreakCache[part] = true; part.CanCollide = false end
            pcall(function()
                local bv = Instance.new("BodyVelocity")
                bv.MaxForce = Vector3.new(1e5, 1e5, 1e5)
                bv.Velocity = Vector3.new(0, -5, 0)
                bv.Parent = part
                game:GetService("Debris"):AddItem(bv, 0.3)
            end)
        end
        task.delay(duration, function()
            for _, part in ipairs(found) do
                if part and part.Parent then
                    if GroundBreakCache[part] then pcall(function() part.CanCollide = true end); GroundBreakCache[part] = nil end
                    if GroundBreakOwnerCache[part] then GroundBreakOwnerCache[part] = nil end
                end
            end
        end)
        return #found
    end
    local function VoidDestroyObject(model, part)
        if not model or not model:IsA("Model") then return end
        part = part or VoidFindRootPart(model)
        if not part or part.Anchored then return end
        if not VoidSNO(part) then return false end
        if GroundBreakActive then
            local tHrp = model:FindFirstChild("realHrp") or model:FindFirstChild("HumanoidRootPart")
            if tHrp then task.spawn(function() pcall(ClientGroundBreak, tHrp.Position, 10, 0.2) end) end
        end
        workspace.FallenPartsDestroyHeight = VOID_NAN
        VoidPivotTo(model, CFrame.new(0, -11111, 0))
        local ping = plr:GetNetworkPing()
        task.delay(math.clamp(ping * 0.3 + 0.015, 0.025, 0.07), function()
            workspace.FallenPartsDestroyHeight = -10000
            task.wait()
            workspace.FallenPartsDestroyHeight = VOID_NAN
        end)
        if DestroyGrabLine then
            task.delay(0.1, function() pcall(function() DestroyGrabLine:FireServer(part) end) end)
        end
        return true
    end
    local function VoidKill(player)
        local ch, hrp, hum = VoidChar(player)
        if not (hum and hum.Health ~= 0 and hrp) then return end
        if VoidKillingPlayers[ch] then return end
        VoidKillingPlayers[ch] = true
        pcall(function()
            hum.BreakJointsOnDeath = false
            hum:ChangeState(Enum.HumanoidStateType.Dead)
        end)
        task.spawn(function()
            pcall(VoidDestroyObject, ch, hrp)
            task.delay(0.02, function() VoidKillingPlayers[ch] = nil end)
        end)
    end
    local LoopKillActive = false
    local SessionId = 0
    local ActiveThreads = {}
    local FAST_BATCH = 100
    local function RunKillLoop(targetPlr, session)
        while LoopKillActive and SessionId == session do
            for _ = 1, FAST_BATCH do
                if not LoopKillActive or SessionId ~= session then break end
                if not targetPlr or not targetPlr.Parent then break end
                local ch = targetPlr.Character
                if ch then
                    local hum = ch:FindFirstChildOfClass("Humanoid")
                    local hrp = ch:FindFirstChild("HumanoidRootPart") or ch:FindFirstChild("realHrp")
                    if hum and hum.Health > 0 and hrp then
                        pcall(function()
                            hum.BreakJointsOnDeath = false
                            hum:ChangeState(Enum.HumanoidStateType.Dead)
                        end)
                        if not VoidKillingPlayers[ch] then pcall(VoidKill, targetPlr) end
                    end
                end
            end
            RunService.Stepped:Wait()
        end
    end

    -- Pen Kill
    local PenState = { Active = false, Task = nil, RespawnConns = {} }
    local function Pen_GetFolder() return workspace:FindFirstChild(localPlayer.Name .. "SpawnedInToys") end
    local function Pen_GetDestroyToy()
        local MenuToys = ReplicatedStorage:FindFirstChild("MenuToys")
        return MenuToys and MenuToys:FindFirstChild("DestroyToy")
    end
    local function Pen_GetSpawnRemote()
        local MenuToys = ReplicatedStorage:FindFirstChild("MenuToys")
        return MenuToys and MenuToys:FindFirstChild("SpawnToyRemoteFunction")
    end
    local function Pen_GetSetNet()
        local GrabEvents = ReplicatedStorage:FindFirstChild("GrabEvents")
        return GrabEvents and GrabEvents:FindFirstChild("SetNetworkOwner")
    end
    local function Pen_GetStickyEvent()
        local PlayerEvents = ReplicatedStorage:FindFirstChild("PlayerEvents")
        return PlayerEvents and PlayerEvents:FindFirstChild("StickyPartEvent")
    end
    local function Pen_DestroyAll()
        local folder = Pen_GetFolder()
        if not folder then return end
        local destroyToy = Pen_GetDestroyToy()
        if not destroyToy then return end
        for _, child in pairs(folder:GetChildren()) do
            if child.Name == "ToolPencil" then
                pcall(function() destroyToy:FireServer(child) end)
            end
        end
    end
    local function Pen_SpawnFast()
        local char = localPlayer.Character
        if not char then return nil end
        local hrp = char:FindFirstChild("HumanoidRootPart")
        if not hrp then return nil end
        local folder = Pen_GetFolder()
        if not folder then return nil end
        local spawnRemote = Pen_GetSpawnRemote()
        if not spawnRemote then return nil end
        local spawnPos = hrp.CFrame * CFrame.new(0, 14, 20)
        local spawned = nil
        local conn = folder.ChildAdded:Connect(function(child)
            if child.Name == "ToolPencil" then spawned = child; conn:Disconnect() end
        end)
        task.spawn(function()
            pcall(function() spawnRemote:InvokeServer("ToolPencil", spawnPos, Vector3.zero) end)
        end)
        local start = tick()
        repeat RunService.Heartbeat:Wait() until spawned or (tick() - start) > 1.5
        if conn then pcall(function() conn:Disconnect() end) end
        return spawned
    end
    local function Pen_IsWeldedTo(targetChar)
        if not targetChar then return false end
        local head = targetChar:FindFirstChild("Head")
        if not head then return false end
        local folder = Pen_GetFolder()
        if not folder then return false end
        for _, child in pairs(folder:GetChildren()) do
            if child.Name == "ToolPencil" then
                local sticky = child:FindFirstChild("StickyPart")
                if sticky then
                    local weld = sticky:FindFirstChild("StickyWeld")
                    if weld and weld.Part1 == head then return true end
                end
            end
        end
        return false
    end
    local function Pen_FastStick(target)
        if not target or not target.Parent then return end
        local char = target.Character
        if not char then return end
        local head = char:FindFirstChild("Head")
        if not head then return end
        local stickyEvent = Pen_GetStickyEvent()
        if not stickyEvent then return end
        local folder = Pen_GetFolder()
        if not folder then return end
        local pencils = {}
        for _, child in pairs(folder:GetChildren()) do
            if child.Name == "ToolPencil" then table.insert(pencils, child) end
        end
        if #pencils > 0 then
            for _, pencil in ipairs(pencils) do
                local sticky = pencil:FindFirstChild("StickyPart")
                if sticky then
                    pcall(function()
                        stickyEvent:FireServer(sticky, head, CFrame.new(0, 0/0, 0))
                        stickyEvent:FireServer(sticky, head, CFrame.new(0, 0/0, 0))
                    end)
                end
            end
            return
        end
        local pencil = Pen_SpawnFast()
        if not pencil then return end
        local setNet = Pen_GetSetNet()
        if setNet then
            local soundPart = pencil:FindFirstChild("SoundPart")
            if soundPart then
                for _ = 1, 3 do
                    pcall(function() setNet:FireServer(soundPart, soundPart.CFrame) end)
                end
            end
        end
        local sticky = pencil:FindFirstChild("StickyPart")
        if sticky then
            pcall(function()
                stickyEvent:FireServer(sticky, head, CFrame.new(0, 0/0, 0))
                stickyEvent:FireServer(sticky, head, CFrame.new(0, 0/0, 0))
            end)
        end
    end
    local function Pen_MainLoop()
        while PenState.Active and not Defence._unloaded do
            local anyTarget = false
            for target, selected in pairs(Config.SelectedPlayers) do
                if not PenState.Active then break end
                if selected and target and target.Parent and target ~= localPlayer then
                    anyTarget = true
                    local char = target.Character
                    if char and not Pen_IsWeldedTo(char) then
                        pcall(Pen_FastStick, target)
                    end
                end
            end
            if not anyTarget then Pen_DestroyAll() end
            RunService.Heartbeat:Wait()
        end
    end
    local function Pen_OnTargetRespawn(target)
        if not PenState.Active then return end
        if not Config.SelectedPlayers[target] then return end
        task.wait(0.2)
        if PenState.Active and target.Character then pcall(Pen_FastStick, target) end
    end
    local function Pen_Start()
        if PenState.Active then return end
        PenState.Active = true
        PenState.Task = task.spawn(Pen_MainLoop)
        for _, p in ipairs(Players:GetPlayers()) do
            if p ~= localPlayer and not PenState.RespawnConns[p] then
                PenState.RespawnConns[p] = p.CharacterAdded:Connect(function()
                    Pen_OnTargetRespawn(p)
                end)
            end
        end
        Players.PlayerAdded:Connect(function(p)
            if p ~= localPlayer and not PenState.RespawnConns[p] then
                PenState.RespawnConns[p] = p.CharacterAdded:Connect(function()
                    Pen_OnTargetRespawn(p)
                end)
            end
        end)
    end
    local function Pen_Stop()
        PenState.Active = false
        if PenState.Task then pcall(function() task.cancel(PenState.Task) end); PenState.Task = nil end
        for _, c in pairs(PenState.RespawnConns) do pcall(function() c:Disconnect() end) end
        PenState.RespawnConns = {}
        Pen_DestroyAll()
    end

    local KillGroup = Tabs.Target:AddLeftGroupbox("kill", "grab")
    KillGroup:AddToggle("PenKillToggle", {
        Text = "Pen Kill", Default = false,
        Callback = function(Value) if Value then Pen_Start() else Pen_Stop() end end,
    })
    KillGroup:AddToggle("VoidLoopKillToggle", {
        Text = "Void Loop Kill", Default = false,
        Callback = function(Value)
            LoopKillActive = Value
            SessionId = SessionId + 1
            local session = SessionId
            if not Value then ActiveThreads = {}; return end
            task.spawn(function()
                while LoopKillActive and SessionId == session do
                    for p, v in pairs(Config.SelectedPlayers or {}) do
                        if not LoopKillActive or SessionId ~= session then break end
                        if v and p and p.Parent and p ~= plr and not ActiveThreads[p] then
                            ActiveThreads[p] = true
                            task.spawn(function()
                                RunKillLoop(p, session)
                                ActiveThreads[p] = nil
                            end)
                        end
                    end
                    RunService.Stepped:Wait()
                end
                ActiveThreads = {}
            end)
        end,
    })
    local respawnConns = {}
    local function HookRespawn(p)
        if p == plr or respawnConns[p] then return end
        respawnConns[p] = p.CharacterAdded:Connect(function()
            if not LoopKillActive then return end
            if Config.SelectedPlayers[p] then
                task.wait(0.1)
                pcall(VoidKill, p)
            end
        end)
    end
    for _, p in ipairs(Players:GetPlayers()) do HookRespawn(p) end
    Players.PlayerAdded:Connect(HookRespawn)
end)
if not okVoid then warn("[VoidKill] 初期化失敗: " .. tostring(errVoid)) end

-- ============================================================
-- Spam Kick
-- ============================================================
local okKick, errKick = pcall(function()
    local RS = ReplicatedStorage
    local plr = localPlayer
    local MenuToys = RS:WaitForChild("MenuToys", 10)
    local SpawnToyRemote = MenuToys and MenuToys:WaitForChild("SpawnToyRemoteFunction", 10)
    local GrabEvents = RS:WaitForChild("GrabEvents", 10)
    local SetNetworkOwner = GrabEvents and GrabEvents:WaitForChild("SetNetworkOwner", 10)
    local DestroyGrabLine = GrabEvents and GrabEvents:WaitForChild("DestroyGrabLine", 10)
    local CreateGrabLine  = GrabEvents and GrabEvents:FindFirstChild("CreateGrabLine")
    if not SpawnToyRemote or not SetNetworkOwner or not DestroyGrabLine then
        warn("[SpamKick] 必要なリモートが見つかりません")
        return
    end
    local bool = { GrabKick = false, AutoLag = false }
    local etc = { MyPCLD = nil, TargetPLR = nil, Root = nil, Head = nil, Hum = nil, LastHouse = nil, LastPlotOwner = nil }
    local char = plr.Character
    local hrp  = char and char:WaitForChild("HumanoidRootPart", 10)
    local hum  = char and char:WaitForChild("Humanoid", 10)
    local InPlot = plr:FindFirstChild("InPlot")
    local InOwnedPlot = plr:FindFirstChild("InOwnedPlot")
    local CanSpawnToy = plr:FindFirstChild("CanSpawnToy")
    local inv = workspace:FindFirstChild(plr.Name .. "SpawnedInToys") or workspace:WaitForChild(plr.Name .. "SpawnedInToys", 5)
    if not inv then warn("[SpamKick] SpawnedInToys が見つかりません"); return end
    local function GetMagnitude(a, b) return (a.Position - b.Position).Magnitude end
    local function FWD(parent, part, time) return parent:FindFirstChild(part) or parent:WaitForChild(part, time) end
    local function CFP(parent, part) return parent:FindFirstChild(part) ~= nil end
    local function sno(part) if not part then return end pcall(function() SetNetworkOwner:FireServer(part, part.CFrame) end) end
    local function unsno(part) if not part then return end pcall(function() DestroyGrabLine:FireServer(part) end) end
    local function CheckForPartOwner(Head)
        if not Head then return false end
        local o = Head:FindFirstChild("PartOwner")
        return o and o.Value == plr.Name
    end
    local function CheckForHome()
        if etc.LastHouse == nil or etc.LastPlotOwner == nil or etc.LastPlotOwner.Parent == nil then
            local plots = workspace:FindFirstChild("Plots")
            local plotItems = workspace:FindFirstChild("PlotItems")
            if not plots or not plotItems then return nil end
            for i = 1, 5 do
                local plot = plots:FindFirstChild("Plot" .. i)
                local sign = plot and plot:FindFirstChild("PlotSign")
                local owners = sign and sign:FindFirstChild("ThisPlotsOwners")
                if owners then
                    for _, v in pairs(owners:GetChildren()) do
                        if v.Value == plr.Name then
                            etc.LastHouse = plotItems:FindFirstChild("Plot" .. i)
                            etc.LastPlotOwner = v
                            return etc.LastHouse
                        end
                    end
                end
            end
        end
        return etc.LastHouse
    end
    local function RenameInShop(Inst, Orig, To)
        local index
        local name = Inst.Name or Inst
        for i, v in pairs(inv:GetChildren()) do if v.Name == name then index = i end end
        if not index then return end
        local menuGui = plr.PlayerGui:FindFirstChild("MenuGui")
        local menu = menuGui and menuGui:FindFirstChild("Menu")
        local tab = menu and menu:FindFirstChild("TabContents")
        local toy = tab and tab:FindFirstChild("ToyDestroy")
        local contents = toy and toy:FindFirstChild("Contents")
        if not contents then return end
        for i, v in ipairs(contents:GetChildren()) do
            if v.Name == Orig and i == index then
                local btn = v:FindFirstChild("ViewItemButton")
                if btn then
                    btn.Text = To; btn.TextScaled = true
                    local img = btn:FindFirstChild("LowResImage")
                    if img then img.Image = "" end
                end
            end
        end
    end
    local function SpawnToy(ToyName)
        if InPlot and InPlot.Value and InOwnedPlot and not InOwnedPlot.Value then
            InPlot:GetPropertyChangedSignal("Value"):Wait()
        end
        if CanSpawnToy and not CanSpawnToy.Value then
            CanSpawnToy:GetPropertyChangedSignal("Value"):Wait()
        end
        local spawnBase = etc.MyPCLD or hrp
        if not spawnBase then return nil end
        local SpawnCF = spawnBase.CFrame * CFrame.new(0, 14, 20)
        local Container = (InOwnedPlot and InOwnedPlot.Value) and CheckForHome() or inv
        if not Container then return nil end
        local spawned = nil
        local con = Container.ChildAdded:Connect(function(c) if c.Name == ToyName then spawned = c end end)
        task.spawn(function() pcall(function() SpawnToyRemote:InvokeServer(ToyName, SpawnCF, Vector3.zero) end) end)
        local start = tick()
        repeat task.wait() until spawned or (tick() - start) > 2.5
        con:Disconnect()
        return spawned
    end
    local function FindPCLD()
        if not hrp then return end
        for _, v in pairs(workspace:GetChildren()) do
            if v.Name == "PlayerCharacterLocationDetector" and GetMagnitude(v, hrp) <= 2 then
                etc.MyPCLD = v; break
            end
        end
    end
    local function OnCharAdded(character)
        if not character then return end
        char = character
        etc.MyPCLD = nil
        hrp = FWD(char, "HumanoidRootPart")
        hum = FWD(char, "Humanoid")
        task.spawn(FindPCLD)
    end
    local LagThreads = {}
    local LagEnabled = false
    local function startLag()
        if LagEnabled then return end
        if not CreateGrabLine then return end
        LagEnabled = true
        for i = 1, 2 do
            local thread = task.spawn(function()
                while LagEnabled do
                    local spawnLocation = workspace:FindFirstChild("SpawnLocation")
                        or workspace:FindFirstChild("Spawn")
                        or (plr.Character and plr.Character:FindFirstChild("HumanoidRootPart"))
                    if spawnLocation then
                        for _ = 1, 3 do
                            local randomX = math.random(-1e9, 1e9)
                            local randomZ = math.random(-1e9, 1e9)
                            pcall(function() CreateGrabLine:FireServer(spawnLocation, CFrame.new(randomX, 0, randomZ)) end)
                        end
                    end
                    task.wait()
                end
            end)
            table.insert(LagThreads, thread)
        end
    end
    local function stopLag()
        LagEnabled = false
        for _, thread in pairs(LagThreads) do pcall(function() task.cancel(thread) end) end
        LagThreads = {}
    end
    local function StopAllVelocity(targetChar)
        if not targetChar then return end
        for _, part in pairs(targetChar:GetDescendants()) do
            if part:IsA("BasePart") then
                pcall(function()
                    part.AssemblyLinearVelocity  = Vector3.zero
                    part.AssemblyAngularVelocity = Vector3.zero
                    part.Velocity                = Vector3.zero
                    part.RotVelocity             = Vector3.zero
                end)
            end
        end
    end
    local function GetSelectedTarget()
        for p, v in pairs(Config.SelectedPlayers or {}) do
            if v and p and p.Parent and p ~= plr then return p end
        end
        return nil
    end
    local function GetSelectedTargetsKick()
        local list = {}
        for p, v in pairs(Config.SelectedPlayers or {}) do
            if v and p and p.Parent and p ~= plr then table.insert(list, p) end
        end
        return list
    end
    local function GetCircleOffset(index, total, height, spacing)
        height  = height  or 15
        spacing = spacing or 7.5
        if total <= 1 then return Vector3.new(0, height, 0) end
        local radius = spacing / (2 * math.sin(math.pi / total))
        local angle  = (index - 1) * (2 * math.pi / total)
        return Vector3.new(math.cos(angle) * radius, height, math.sin(angle) * radius)
    end
    local NormalConfig = { aa6 = false, aa9 = 25 }
    local function aa25(targetPlayer, myHRP)
        if not targetPlayer.Character then return end
        local targetHRP = targetPlayer.Character:FindFirstChild("HumanoidRootPart")
        if not targetHRP or not myHRP then return end
        local savedCF = myHRP.CFrame
        myHRP.CFrame = targetHRP.CFrame * CFrame.new(0, 0, 2)
        for _ = 1, 15 do
            pcall(function() SetNetworkOwner:FireServer(targetHRP, targetHRP.CFrame) end)
            task.wait()
        end
        myHRP.CFrame = savedCF
    end
    local function SpawnNormalPallet(uniqueSuffix)
        uniqueSuffix = uniqueSuffix or "1"
        local palletName = "RagdollPaleteNormal_" .. uniqueSuffix
        local existing = inv:FindFirstChild(palletName)
        if existing then return existing end
        local pallet = SpawnToy("PalletLightBrown")
        if not pallet then return nil end
        local soundPart = pallet:FindFirstChild("SoundPart") or pallet:WaitForChild("SoundPart", 3)
        if not soundPart then pcall(function() pallet:Destroy() end); return nil end
        local retry = 0
        while retry < 10 do
            if not (bool.GrabKick or NormalConfig.aa6) then pcall(function() pallet:Destroy() end); return nil end
            sno(soundPart)
            task.wait()
            if CFP(soundPart, "PartOwner") then break end
            retry = retry + 1
        end
        if not CFP(soundPart, "PartOwner") then pcall(function() pallet:Destroy() end); return nil end
        for _, part in pairs(pallet:GetDescendants()) do
            if part:IsA("BasePart") then part.CanCollide = false; part.Transparency = 0.8 end
        end
        pallet.Name = palletName
        local bv = Instance.new("BodyVelocity")
        bv.MaxForce = Vector3.new(0, math.huge, 0)
        bv.Velocity = Vector3.new(0, 9000, 0)
        bv.Parent = soundPart
        return pallet
    end
    local KickGroup = Tabs.Target:AddLeftGroupbox("kick", "zap")
    KickGroup:AddToggle("SpamKickNormal", {
        Text = "Spam Kick (Normal)", Default = false,
        Callback = function(enabled)
            if enabled and #GetSelectedTargetsKick() == 0 then
                task.spawn(function()
                    pcall(function() Library.Toggles.SpamKickNormal:SetValue(false) end)
                end)
                return
            end
            NormalConfig.aa6 = enabled
            local targetData = {}
            local sharedPallet = nil
            local processingIndex = 1
            if enabled then
                task.spawn(function()
                    while NormalConfig.aa6 do
                        local targets = GetSelectedTargetsKick()
                        local myChar  = plr.Character
                        local myHRP   = myChar and myChar:FindFirstChild("HumanoidRootPart")
                        if not myHRP or #targets == 0 then task.wait(0.05); continue end
                        for t, data in pairs(targetData) do
                            if not t.Parent or not table.find(targets, t) then
                                if data.BP and data.BP.Parent then data.BP:Destroy() end
                                targetData[t] = nil
                            end
                        end
                        local n = #targets
                        if processingIndex > n then processingIndex = 1 end
                        local target = targets[processingIndex]
                        if not target then processingIndex = 1; task.wait(0.05); continue end
                        local tChar = target.Character
                        local tHRP  = tChar and tChar:FindFirstChild("HumanoidRootPart")
                        local tHum  = tChar and tChar:FindFirstChild("Humanoid")
                        if not tHRP or not tHum or tHum.Health <= 0 then
                            processingIndex = processingIndex + 1; task.wait(0.02); continue
                        end
                        local dist = (myHRP.Position - tHRP.Position).Magnitude
                        if dist > NormalConfig.aa9 then aa25(target, myHRP) end
                        pcall(function()
                            SetNetworkOwner:FireServer(tHRP, tHRP.CFrame)
                            if DestroyGrabLine then DestroyGrabLine:FireServer(tHRP) end
                        end)
                        local data = targetData[target]
                        if not data then data = {}; targetData[target] = data end
                        if not data.BP or not data.BP.Parent then
                            local bp = Instance.new("BodyPosition")
                            bp.Name = "ControlBP"
                            bp.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
                            bp.P = 800000
                            bp.Parent = tHRP
                            data.BP = bp
                        end
                        tHRP.AssemblyLinearVelocity  = Vector3.zero
                        tHRP.AssemblyAngularVelocity = Vector3.zero
                        local freshHRP = plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")
                        if freshHRP and data.BP then
                            data.BP.Position = freshHRP.Position + GetCircleOffset(processingIndex, n, 15, 7.5)
                        end
                        if not sharedPallet or not sharedPallet:IsDescendantOf(workspace) then
                            sharedPallet = SpawnNormalPallet("Shared")
                        end
                        if sharedPallet and sharedPallet:FindFirstChild("SoundPart") then
                            local ragdolled = tHum:FindFirstChild("Ragdolled")
                            if ragdolled and not ragdolled.Value then
                                sharedPallet.SoundPart.Position = tHRP.Position
                            end
                        end
                        local curHRP = plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")
                        if curHRP then
                            for j, tj in ipairs(targets) do
                                local d = targetData[tj]
                                if d and d.BP and d.BP.Parent then
                                    d.BP.Position = curHRP.Position + GetCircleOffset(j, n, 15, 7.5)
                                end
                            end
                        end
                        processingIndex = processingIndex + 1
                        if processingIndex > n then processingIndex = 1 end
                        task.wait(0.1)
                    end
                    for _, d in pairs(targetData) do
                        if d.BP and d.BP.Parent then d.BP:Destroy() end
                    end
                    targetData = {}
                    if sharedPallet and sharedPallet:IsDescendantOf(workspace) then
                        pcall(function() sharedPallet:Destroy() end)
                    end
                    sharedPallet = nil
                end)
            end
            if enabled then
                if bool.AutoLag then startLag() end
            else
                if not bool.GrabKick then stopLag() end
            end
        end,
    })
    KickGroup:AddToggle("SpamKickStronger", {
        Text = "Spam Kick (Stronger)", Default = false,
        Callback = function(Value)
            bool.GrabKick = Value
            if not bool.GrabKick then
                if not NormalConfig.aa6 then stopLag() end
                return
            end
            if bool.AutoLag then startLag() end
            task.spawn(function()
                local targetPlr = GetSelectedTarget()
                if not targetPlr then
                    pcall(function()
                        StarterGui:SetCore("SendNotification", {
                            Title = "Spam Kick", Text = "ターゲットが選択されていません", Duration = 3,
                        })
                    end)
                    return
                end
                etc.TargetPLR = targetPlr
                etc.Head = etc.TargetPLR.Character and etc.TargetPLR.Character:FindFirstChild("Head")
                etc.Root = etc.TargetPLR.Character and etc.TargetPLR.Character:FindFirstChild("HumanoidRootPart")
                local function SpawnPallete()
                    local Pallete = SpawnToy("PalletLightBrown")
                    if not Pallete then return nil end
                    local SoundPart = FWD(Pallete, "SoundPart")
                    if not SoundPart then return nil end
                    repeat sno(SoundPart); task.wait(0.05) until CFP(SoundPart, "PartOwner") or not bool.GrabKick
                    for _, v in pairs(Pallete:GetDescendants()) do
                        if v:IsA("BasePart") then v.CanCollide = false; v.Transparency = 0.8 end
                    end
                    Pallete.Name = "RagdollPalete"
                    task.delay(1, RenameInShop, Pallete, "PalletLightBrown", "Ragdoll")
                    local bv = Instance.new("BodyVelocity")
                    bv.MaxForce = Vector3.new(0, math.huge, 0)
                    bv.Velocity = Vector3.new(0, 1e9, 0)
                    bv.Parent = SoundPart
                    return Pallete
                end
                local Pallete = inv:FindFirstChild("RagdollPalete")
                if not Pallete then Pallete = SpawnPallete() end
                local function ApplyZeroGravity(targetChar)
                    if not targetChar then return end
                    local root = targetChar:FindFirstChild("HumanoidRootPart")
                    if not root then return end
                    if root:FindFirstChild("GrabKickAntiGrav") then return end
                    local totalMass = 0
                    for _, v in pairs(targetChar:GetDescendants()) do
                        if v:IsA("BasePart") then totalMass = totalMass + v:GetMass() end
                    end
                    if totalMass <= 0 then totalMass = 1 end
                    local force = Instance.new("BodyForce")
                    force.Name = "GrabKickAntiGrav"
                    force.Force = Vector3.new(0, workspace.Gravity * totalMass, 0)
                    force.Parent = root
                end
                local function RemoveZeroGravity(targetChar)
                    if not targetChar then return end
                    local root = targetChar:FindFirstChild("HumanoidRootPart")
                    if not root then return end
                    local f = root:FindFirstChild("GrabKickAntiGrav")
                    if f then f:Destroy() end
                end
                local UP_ANGLE = math.rad(70)
                local HEAD_HEIGHT = 15
                local function GetDiagonalUpPosition()
                    local backDist = HEAD_HEIGHT / math.tan(UP_ANGLE)
                    return hrp.Position + Vector3.new(0, HEAD_HEIGHT, 0) - hrp.CFrame.LookVector * backDist
                end
                local function GetBodyGyroCFrame(rootPos)
                    return CFrame.new(rootPos) * (hrp.CFrame - hrp.CFrame.Position) * CFrame.Angles(UP_ANGLE, 0, 0)
                end
                while bool.GrabKick and RunService.RenderStepped:Wait() do
                    local curTarget = GetSelectedTarget()
                    if not curTarget then etc.TargetPLR = nil; continue end
                    if curTarget ~= etc.TargetPLR then etc.TargetPLR = curTarget end
                    etc.Head = etc.TargetPLR.Character and etc.TargetPLR.Character:FindFirstChild("Head")
                    etc.Root = etc.TargetPLR.Character and etc.TargetPLR.Character:FindFirstChild("HumanoidRootPart")
                    etc.Hum  = etc.TargetPLR.Character and etc.TargetPLR.Character:FindFirstChild("Humanoid")
                    local BodyPos = etc.Root and etc.Root:FindFirstChild("BodyPosition")
                    local BodyGyro = etc.Root and etc.Root:FindFirstChild("GrabKickGyro")
                    if etc.TargetPLR.Character then
                        ApplyZeroGravity(etc.TargetPLR.Character)
                        StopAllVelocity(etc.TargetPLR.Character)
                    end
                    if (etc.Head and etc.Hum and etc.Root and etc.Hum.Health ~= 0)
                    and GetMagnitude(hrp, etc.Root) <= 30 then
                        if not BodyPos then
                            BodyPos = Instance.new("BodyPosition")
                            BodyPos.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
                            BodyPos.Parent = etc.Root
                            BodyPos.P = 10e10; BodyPos.D = 10e10
                        end
                        BodyPos.Position = GetDiagonalUpPosition()
                        if not BodyGyro then
                            BodyGyro = Instance.new("BodyGyro")
                            BodyGyro.Name = "GrabKickGyro"
                            BodyGyro.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
                            BodyGyro.Parent = etc.Root
                            BodyGyro.P = 10e10; BodyGyro.D = 10e10
                        end
                        BodyGyro.CFrame = GetBodyGyroCFrame(etc.Root.Position)
                        if (etc.Root.Position.Y <= hrp.Position.Y + HEAD_HEIGHT)
                        and etc.TargetPLR:FindFirstChild("IsHeld")
                        and etc.TargetPLR.IsHeld.Value then
                            local targetCF = hrp.CFrame * CFrame.new(0, HEAD_HEIGHT, 0) * CFrame.Angles(UP_ANGLE, 0, 0)
                            for _, v in pairs(etc.TargetPLR.Character:GetChildren()) do
                                if v:IsA("Part") then v.CFrame = targetCF end
                            end
                        end
                        etc.Hum.PlatformStand = true
                        sno(etc.Root)
                        RunService.RenderStepped:Wait()
                        sno(etc.Root)
                        unsno(etc.Root)
                        RunService.RenderStepped:Wait()
                        sno(etc.Root)
                        Pallete = inv:FindFirstChild("RagdollPalete")
                        if not Pallete then Pallete = SpawnPallete() end
                        if Pallete and Pallete:FindFirstChild("SoundPart")
                        and CFP(etc.Hum, "Ragdolled")
                        and not etc.Hum.Ragdolled.Value then
                            Pallete.SoundPart.Position = etc.Root.Position
                        end
                    else
                        if not etc.Head or not etc.Hum or etc.Hum.Health == 0 then
                            local newChar = etc.TargetPLR.CharacterAdded:Wait()
                            etc.Head = FWD(newChar, "Head", 5)
                            etc.Hum  = FWD(newChar, "Humanoid", 5)
                            etc.Root = FWD(newChar, "HumanoidRootPart", 5)
                            BodyPos = Instance.new("BodyPosition")
                            BodyPos.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
                            BodyPos.Parent = etc.Root
                            BodyPos.P = 10e10; BodyPos.D = 10e10
                            BodyPos.Position = GetDiagonalUpPosition()
                            BodyGyro = Instance.new("BodyGyro")
                            BodyGyro.Name = "GrabKickGyro"
                            BodyGyro.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
                            BodyGyro.Parent = etc.Root
                            BodyGyro.P = 10e10; BodyGyro.D = 10e10
                            BodyGyro.CFrame = GetBodyGyroCFrame(etc.Root.Position)
                        end
                        local oldCF = hrp.CFrame
                        while (etc.Head and etc.Hum and etc.Hum.Health ~= 0)
                        and task.wait(0.01) and bool.GrabKick do
                            local curT = GetSelectedTarget()
                            if not curT then break end
                            etc.TargetPLR = curT
                            if etc.TargetPLR:FindFirstChild("InPlot") and etc.TargetPLR.InPlot.Value then continue end
                            etc.Head = etc.TargetPLR.Character and etc.TargetPLR.Character:FindFirstChild("Head")
                            etc.Hum  = etc.TargetPLR.Character and etc.TargetPLR.Character:FindFirstChild("Humanoid")
                            if not etc.Head or not etc.Hum then break end
                            local tpChar = plr.Character
                            if tpChar then tpChar:PivotTo(etc.Head.CFrame * CFrame.new(0, 10, 0)) end
                            sno(etc.Head)
                            if CheckForPartOwner(etc.Head) then break end
                        end
                        hrp.CFrame = oldCF
                        if etc.Head and CheckForPartOwner(etc.Head) then
                            local targetCF = hrp.CFrame * CFrame.new(0, HEAD_HEIGHT, 0) * CFrame.Angles(UP_ANGLE, 0, 0)
                            for _, v in pairs(etc.TargetPLR.Character:GetChildren()) do
                                if v:IsA("BasePart") then v.CFrame = targetCF end
                            end
                        end
                    end
                end
                if etc.Root then
                    for _, v in pairs(etc.Root:GetChildren()) do
                        if v.Name == "BodyPosition" or v.Name == "GrabKickGyro" then v:Destroy() end
                    end
                end
                if etc.TargetPLR and etc.TargetPLR.Character then RemoveZeroGravity(etc.TargetPLR.Character) end
                if not NormalConfig.aa6 then stopLag() end
            end)
        end,
    })
    KickGroup:AddToggle("SpamKickLag", {
        Text = "Lag (Auto)", Default = false,
        Callback = function(Value)
            bool.AutoLag = Value
            if Value then
                if bool.GrabKick or NormalConfig.aa6 then startLag() end
            else
                stopLag()
            end
        end,
    })
    KickGroup:AddLabel("enjoy")
    if plr.Character then OnCharAdded(plr.Character) end
    plr.CharacterAdded:Connect(OnCharAdded)
    pcall(function() game:BindToClose(function() stopLag() end) end)
end)
if not okKick then warn("[Kick] 初期化失敗: " .. tostring(errKick)) end

-- ============================================================
-- Server（Rejoin / Server-Hop / Ultimate Packet Lag v3 8MB対応）
-- ============================================================
local ServerBox = Tabs.Server:AddLeftGroupbox("Server", "server")
ServerBox:AddButton({
    Text = "Rejoin", DoubleClick = false,
    Callback = function()
        task.spawn(function()
            local jobId = game.JobId
            local ok, err
            if jobId and jobId ~= "" then
                ok, err = pcall(function()
                    TeleportService:TeleportToPlaceInstance(game.PlaceId, jobId, localPlayer)
                end)
            end
            if not ok then
                if err then warn("[Rejoin] 失敗: " .. tostring(err)) end
                pcall(function() TeleportService:Teleport(game.PlaceId, localPlayer) end)
            end
        end)
    end,
})
ServerBox:AddButton({
    Text = "Server-Hop", DoubleClick = false,
    Callback = function()
        task.spawn(function()
            local success, servers = pcall(function()
                local url = string.format("https://games.roblox.com/v1/games/%d/servers/Public?sortOrder=Asc&limit=100", game.PlaceId)
                local raw = game:HttpGet(url)
                return HttpService:JSONDecode(raw)
            end)
            if not success or not servers or not servers.data then
                warn("[Server-Hop] サーバー一覧の取得に失敗しました")
                return
            end
            local candidates = {}
            for _, srv in ipairs(servers.data) do
                if srv.id ~= game.JobId and srv.playing < srv.maxPlayers then
                    table.insert(candidates, srv.id)
                end
            end
            if #candidates == 0 then
                warn("[Server-Hop] 空きのあるサーバーが見つかりませんでした")
                return
            end
            local hopOk, hopErr = pcall(function()
                TeleportService:TeleportToPlaceInstance(game.PlaceId, candidates[math.random(1, #candidates)], localPlayer)
            end)
            if not hopOk then warn("[Server-Hop] テレポートに失敗しました: " .. tostring(hopErr)) end
        end)
    end,
})

-- Ultimate Packet Lag v3 (8MB対応 / Bandwidth-Safe / Server-Heavy)
do
    local PacketLag = {
        Enabled = false,
        PacketSizeMB = 0.35,
        TargetBandwidthKBps = 40,
        Prefix = "RSC | ",
        AdaptiveMode = true,
        PacketLossChance = 0.05,
        PingThreshold = 250,
        StruggleFrameTime = 1 / 45,
        MaxSendRate = 450,
        MaxChunkBytes = 800,
        LoopToken = 0,
        FrameTimeAvg = 1 / 60,
        PingAvg = 0,
        LastHB = tick(),
        LastStatusAt = 0,
        LastPingUpdate = 0,
        TotalSent = 0,
        TotalSkipped = 0,
        TotalBytes = 0,
        RecentSends = {},
        StatusLabel = nil,
        PayloadString = nil,
    }

    local function rebuildPayload()
        local totalBytes = math.floor(PacketLag.PacketSizeMB * 1_000_000)
        local prefixLen = #PacketLag.Prefix
        local dataBytes = math.max(0, totalBytes - prefixLen)
        PacketLag.PayloadString = PacketLag.Prefix .. string.rep("0", dataBytes)
    end
    rebuildPayload()

    local function getPacketRemote()
        local grab = ReplicatedStorage:FindFirstChild("GrabEvents")
        return grab and grab:FindFirstChild("ExtendGrabLine")
    end

    local function getRecentBytes()
        local now = tick()
        local total = 0
        local recent = PacketLag.RecentSends
        for i = #recent, 1, -1 do
            if now - recent[i].t > 1 then
                table.remove(recent, i)
            else
                total = total + recent[i].b
            end
        end
        return total
    end

    local function getRecentCount()
        local now = tick()
        local count = 0
        for i = #PacketLag.RecentSends, 1, -1 do
            if now - PacketLag.RecentSends[i].t <= 1 then
                count = count + 1
            end
        end
        return count
    end

    local function getChunkSize()
        local logicalBytes = math.floor(PacketLag.PacketSizeMB * 1_000_000)
        return math.min(logicalBytes, PacketLag.MaxChunkBytes)
    end

    local function canSend(chunkBytes)
        local recentBytes = getRecentBytes()
        if recentBytes + chunkBytes > PacketLag.TargetBandwidthKBps * 1000 then
            return false
        end
        if getRecentCount() >= PacketLag.MaxSendRate then
            return false
        end
        return true
    end

    local function sendChunk(chunkBytes)
        local remote = getPacketRemote()
        if not remote then return false end
        local payload
        if chunkBytes >= #PacketLag.PayloadString then
            payload = PacketLag.PayloadString
        else
            payload = string.sub(PacketLag.PayloadString, 1, chunkBytes)
        end
        local ok = pcall(function() remote:FireServer(payload) end)
        if ok then
            table.insert(PacketLag.RecentSends, { t = tick(), b = chunkBytes })
            PacketLag.TotalSent = PacketLag.TotalSent + 1
            PacketLag.TotalBytes = PacketLag.TotalBytes + chunkBytes
        end
        return ok
    end

    local function updateFrameTime()
        local now = tick()
        local dt = now - PacketLag.LastHB
        PacketLag.LastHB = now
        if dt > 0 and dt < 0.5 then
            PacketLag.FrameTimeAvg = PacketLag.FrameTimeAvg * 0.85 + dt * 0.15
        end
    end

    local function updatePing()
        local now = tick()
        if now - PacketLag.LastPingUpdate < 0.5 then return end
        PacketLag.LastPingUpdate = now
        pcall(function()
            local ping = GetPacketPingMs()
            PacketLag.PingAvg = PacketLag.PingAvg * 0.7 + ping * 0.3
        end)
    end

    local function isStruggling()
        if PacketLag.FrameTimeAvg > PacketLag.StruggleFrameTime then return true end
        if PacketLag.PingAvg > PacketLag.PingThreshold then return true end
        return false
    end

    local function updateStatusText()
        if not PacketLag.StatusLabel then return end
        pcall(function()
            PacketLag.StatusLabel:SetText(string.format(
                "fps≈%.0f | ping≈%.0f | rate=%d/s | bw=%.0fKB/s | size=%.2fMB",
                1 / math.max(PacketLag.FrameTimeAvg, 0.001),
                PacketLag.PingAvg,
                getRecentCount(),
                getRecentBytes() / 1000,
                PacketLag.PacketSizeMB
            ))
        end)
    end

    local function setPacketLagEnabled(v)
        v = v == true
        PacketLag.Enabled = v
        PacketLag.LoopToken = PacketLag.LoopToken + 1
        if not v then return end
        local token = PacketLag.LoopToken
        local nextSendTime = tick()

        task.spawn(function()
            while PacketLag.Enabled and token == PacketLag.LoopToken do
                RunService.Heartbeat:Wait()
                local now = tick()
                updateFrameTime()
                updatePing()
                if now - PacketLag.LastStatusAt >= 0.25 then
                    PacketLag.LastStatusAt = now
                    updateStatusText()
                end
                if now >= nextSendTime then
                    local chunk = getChunkSize()
                    local skipProb = PacketLag.PacketLossChance
                    if PacketLag.AdaptiveMode and isStruggling() then
                        skipProb = 0.7
                    end
                    if math.random() < skipProb then
                        PacketLag.TotalSkipped = PacketLag.TotalSkipped + 1
                    elseif canSend(chunk) then
                        sendChunk(chunk)
                    else
                        PacketLag.TotalSkipped = PacketLag.TotalSkipped + 1
                    end
                    local interval = chunk / (PacketLag.TargetBandwidthKBps * 1000)
                    nextSendTime = now + interval
                end
            end
        end)
    end

    local PacketLagBox = Tabs.Server:AddRightGroupbox("Packet Lag", "wifi")
    PacketLagBox:AddToggle("PacketLagEnabled", {
        Text = "Enable Packet Lag", Default = false,
        Tooltip = "帯域制限50KB/sを超えずにサーバー負荷を最大化（8MBまで対応）",
        Callback = function(v) setPacketLagEnabled(v) end,
    })
    PacketLagBox:AddSlider("PacketSizeMB", {
        Text = "Packet Size", Default = 0.35, Min = 0.1, Max = 8, Rounding = 2,
        Suffix = " MB",
        Tooltip = "論理サイズ。実際の送信は帯域制限内で自動分割されます",
        Callback = function(v) PacketLag.PacketSizeMB = v; rebuildPayload() end,
    })
    PacketLagBox:AddSlider("PacketTargetBW", {
        Text = "Target Bandwidth", Default = 40, Min = 5, Max = 45, Rounding = 0,
        Suffix = " KB/s",
        Tooltip = "50KB/sがRobloxの上限。安全のため45以下推奨",
        Callback = function(v) PacketLag.TargetBandwidthKBps = v end,
    })
    PacketLagBox:AddSlider("PacketLossChance", {
        Text = "Packet Loss Chance", Default = 0.05, Min = 0, Max = 1, Rounding = 2,
        Callback = function(v) PacketLag.PacketLossChance = v end,
    })
    PacketLagBox:AddToggle("PacketAdaptiveMode", {
        Text = "Adaptive Mode", Default = true,
        Tooltip = "Ping/フレームを監視して自動的にスロットル",
        Callback = function(v) PacketLag.AdaptiveMode = v end,
    })
    PacketLagBox:AddSlider("PacketMaxRate", {
        Text = "Max Send Rate", Default = 450, Min = 10, Max = 450, Rounding = 0,
        Suffix = " /s",
        Tooltip = "500/sがRobloxの上限。450以下推奨",
        Callback = function(v) PacketLag.MaxSendRate = v end,
    })
    PacketLagBox:AddDivider()
    PacketLagBox:AddButton({
        Text = "Send One Chunk", DoubleClick = false,
        Callback = function()
            local chunk = getChunkSize()
            if canSend(chunk) then sendChunk(chunk) end
            updateStatusText()
        end,
    })
    PacketLagBox:AddButton({
        Text = "Reset Stats", DoubleClick = false,
        Callback = function()
            PacketLag.TotalSent = 0; PacketLag.TotalSkipped = 0
            PacketLag.TotalBytes = 0; PacketLag.RecentSends = {}
            updateStatusText()
        end,
    })
    do
        local s = PacketLagBox:AddLabel("fps≈60 | ping≈0 | rate=0/s | bw=0KB/s | size=0.35MB")
        PacketLag.StatusLabel = s
    end
    PacketLagBox:AddLabel("Packet Lag Key"):AddKeyPicker("PacketLagKeybind", {
        Default = "X", NoUI = true, Text = "Toggle Packet Lag",
        Callback = function()
            local newVal = not PacketLag.Enabled
            if Library.Toggles and Library.Toggles.PacketLagEnabled then
                Library.Toggles.PacketLagEnabled:SetValue(newVal)
            else
                setPacketLagEnabled(newVal)
            end
        end,
    })
end

-- Player タブ
local okPlayer, errPlayer = pcall(function()
    local PCamera = workspace.CurrentCamera
    local state = {
        TpwalkSpeed  = 1, JumpPower = 100, SpinSpeed = 10, FOV = 70,
        Tpwalk = false, JumpBoost = false, NoClip = false,
        InfiniteJump = false, Spin = false, ThirdPerson = false,
        TP = false, View = false, Camlock = false,
    }
    local tpSelect = { target = nil, tpConn = nil, camlockConn = nil }
    local function getHumanoid()
        local char = localPlayer.Character
        return char and char:FindFirstChildOfClass("Humanoid")
    end
    local function getHRP(player)
        local p = player or localPlayer
        local char = p.Character
        return char and char:FindFirstChild("HumanoidRootPart")
    end
    local tpwalkConn = nil
    local function applyTpwalk()
        if tpwalkConn then tpwalkConn:Disconnect(); tpwalkConn = nil end
        if not state.Tpwalk then return end
        tpwalkConn = RunService.RenderStepped:Connect(function()
            local char = localPlayer.Character
            if not char then return end
            local hrp = char:FindFirstChild("HumanoidRootPart")
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hrp and hum and hum.MoveDirection.Magnitude > 0 then
                hrp.CFrame = hrp.CFrame + (hum.MoveDirection * state.TpwalkSpeed)
            end
        end)
    end
    local function toggleTpwalk(v) state.Tpwalk = v; applyTpwalk() end
    local function applyJump()
        local hum = getHumanoid()
        if not hum then return end
        hum.UseJumpPower = true
        hum.JumpPower = state.JumpBoost and state.JumpPower or 50
    end
    local function toggleJumpBoost(v) state.JumpBoost = v; applyJump() end
    local noclipConn = nil
    local noclipOriginal = {}
    local function toggleNoClip(v)
        state.NoClip = v
        if v then
            if noclipConn then return end
            table.clear(noclipOriginal)
            noclipConn = RunService.Stepped:Connect(function()
                local char = localPlayer.Character
                if not char then return end
                for _, part in ipairs(char:GetDescendants()) do
                    if part:IsA("BasePart") and part.CanCollide then
                        noclipOriginal[part] = true
                        part.CanCollide = false
                    end
                end
            end)
        else
            if noclipConn then noclipConn:Disconnect(); noclipConn = nil end
            for part, _ in pairs(noclipOriginal) do
                if part and part.Parent and part:IsA("BasePart") then
                    pcall(function() part.CanCollide = true end)
                end
            end
            table.clear(noclipOriginal)
        end
    end
    local infJumpConn = nil
    local function toggleInfJump(v)
        state.InfiniteJump = v
        if v then
            if infJumpConn then return end
            infJumpConn = UserInputService.JumpRequest:Connect(function()
                local hum = getHumanoid()
                if hum and hum:GetState() ~= Enum.HumanoidStateType.Jumping then
                    hum:ChangeState(Enum.HumanoidStateType.Jumping)
                end
            end)
        else
            if infJumpConn then infJumpConn:Disconnect(); infJumpConn = nil end
        end
    end
    local spinConn = nil
    local function toggleSpin(v)
        state.Spin = v
        if v then
            if spinConn then return end
            spinConn = RunService.Heartbeat:Connect(function()
                local char = localPlayer.Character
                if not char then return end
                local hrp = char:FindFirstChild("HumanoidRootPart")
                if hrp then hrp.CFrame = hrp.CFrame * CFrame.Angles(0, math.rad(state.SpinSpeed), 0) end
            end)
        else
            if spinConn then spinConn:Disconnect(); spinConn = nil end
        end
    end
    local function toggleThirdPerson(v)
        state.ThirdPerson = v
        if v then
            localPlayer.CameraMode = Enum.CameraMode.Classic
            PCamera.CameraType = Enum.CameraType.Custom
            if localPlayer.Character then PCamera.CameraSubject = localPlayer.Character:WaitForChild("Humanoid") end
            localPlayer.CameraMaxZoomDistance = 16456456546
            localPlayer.CameraMinZoomDistance = 0.5
        else
            localPlayer.CameraMode = Enum.CameraMode.LockFirstPerson
            PCamera.CameraType = Enum.CameraType.Custom
            if localPlayer.Character then PCamera.CameraSubject = localPlayer.Character:WaitForChild("Humanoid") end
            localPlayer.CameraMaxZoomDistance = 0
            localPlayer.CameraMinZoomDistance = 0
        end
    end
    local function setFOV(v) state.FOV = v; PCamera.FieldOfView = v end
    local function getPlayers()
        local list = Players:GetPlayers()
        local idx = table.find(list, localPlayer)
        if idx then table.remove(list, idx) end
        table.sort(list, function(a, b) return a.Name:lower() < b.Name:lower() end)
        return list
    end
    local function FormatPlayerTP(value)
        local player = value
        if type(value) == "string" then player = Players:FindFirstChild(value) end
        if not player then return tostring(value) end
        return string.format("%s (@%s)", player.DisplayName, player.Name)
    end
    local function toggleTP(v)
        state.TP = v
        if tpSelect.tpConn then tpSelect.tpConn:Disconnect(); tpSelect.tpConn = nil end
        if v and tpSelect.target then
            tpSelect.tpConn = RunService.Heartbeat:Connect(function()
                local target = tpSelect.target
                if not target or not target.Parent then return end
                local tHrp = getHRP(target)
                local myHrp = getHRP(localPlayer)
                if tHrp and myHrp then myHrp.CFrame = tHrp.CFrame * CFrame.new(0, 0, 3) end
            end)
        end
    end
    local function toggleView(v)
        state.View = v
        if v and tpSelect.target then
            local char = tpSelect.target.Character
            local hum = char and char:FindFirstChildOfClass("Humanoid")
            if hum then PCamera.CameraSubject = hum; PCamera.CameraType = Enum.CameraType.Custom end
        else
            local char = localPlayer.Character
            if char then PCamera.CameraSubject = char:FindFirstChildOfClass("Humanoid") end
        end
    end
    local function toggleCamlock(v)
        state.Camlock = v
        if tpSelect.camlockConn then tpSelect.camlockConn:Disconnect(); tpSelect.camlockConn = nil end
        if v and tpSelect.target then
            tpSelect.camlockConn = RunService.RenderStepped:Connect(function()
                local target = tpSelect.target
                if not target or not target.Parent then return end
                local tHrp = getHRP(target)
                if tHrp then PCamera.CFrame = CFrame.new(PCamera.CFrame.Position, tHrp.Position) end
            end)
        end
    end
    local function onTargetChange(value)
        local target = value
        if type(value) == "string" then
            local username = string.match(value, "%((.-)%)")
            target = username and Players:FindFirstChild(username) or Players:FindFirstChild(value)
        end
        tpSelect.target = target
        if state.TP then toggleTP(true) end
        if state.View then toggleView(true) end
        if state.Camlock then toggleCamlock(true) end
    end
    localPlayer.CharacterAdded:Connect(function()
        task.wait(0.3)
        if state.JumpBoost then applyJump() end
        if state.ThirdPerson then toggleThirdPerson(true) end
    end)
    Players.PlayerRemoving:Connect(function(p)
        if tpSelect.target == p then
            tpSelect.target = nil
            if tpSelect.tpConn then tpSelect.tpConn:Disconnect(); tpSelect.tpConn = nil end
            if tpSelect.camlockConn then tpSelect.camlockConn:Disconnect(); tpSelect.camlockConn = nil end
            if state.View then toggleView(false) end
        end
    end)
    local Movement = Tabs.Player:AddLeftGroupbox("Movement", "user")
    Movement:AddToggle("Tpwalk", { Text = "Tpwalk", Default = false, Callback = toggleTpwalk })
    Movement:AddToggle("JumpBoost", { Text = "Jump Power", Default = false, Callback = toggleJumpBoost })
    Movement:AddSlider("TpwalkSpeed", { Text = "Tpwalk Speed", Default = 1, Min = 1, Max = 100, Rounding = 0,
        Suffix = "x", Callback = function(v) state.TpwalkSpeed = v end })
    Movement:AddSlider("JumpPowerSlider", { Text = "Jump Power", Default = 100, Min = 50, Max = 500, Rounding = 0,
        Callback = function(v) state.JumpPower = v; if state.JumpBoost then applyJump() end end })
    local Extra = Tabs.Player:AddLeftGroupbox("Extra", "zap")
    Extra:AddToggle("NoClip", { Text = "NoClip", Default = false, Callback = toggleNoClip })
    Extra:AddToggle("InfiniteJump", { Text = "Infinite Jump", Default = false, Callback = toggleInfJump })
    local Spin = Tabs.Player:AddLeftGroupbox("Spin", "rotate-cw")
    Spin:AddToggle("SpinToggle", { Text = "Spin", Default = false, Callback = toggleSpin })
    Spin:AddSlider("SpinSpeed", { Text = "Spin Speed", Default = 10, Min = 1, Max = 90, Rounding = 0,
        Suffix = "°", Callback = function(v) state.SpinSpeed = v end })
    local Camera = Tabs.Player:AddRightGroupbox("Camera", "video")
    Camera:AddToggle("ThirdPerson", { Text = "Third Person", Default = false, Callback = toggleThirdPerson })
    Camera:AddSlider("FOV", { Text = "Field of View", Default = 70, Min = 30, Max = 120, Rounding = 0,
        Callback = setFOV })
    local TPGroup = Tabs.Player:AddRightGroupbox("TP Select", "crosshair")
    TPGroup:AddDropdown("TPSelDropdown", {
        Text = "Target Player", Values = getPlayers(),
        Multi = false, AllowNull = true, Searchable = true,
        FormatListValue = FormatPlayerTP, FormatDisplayValue = FormatPlayerTP,
        Callback = onTargetChange,
    })
    TPGroup:AddDivider()
    TPGroup:AddToggle("TPToggle", { Text = "TP", Default = false, Callback = toggleTP })
    TPGroup:AddToggle("ViewToggle", { Text = "View", Default = false, Callback = toggleView })
    TPGroup:AddToggle("CamlockToggle", { Text = "Camlock", Default = false, Callback = toggleCamlock })
    local function refreshTPDropdown()
        local dd = Library.Options and Library.Options.TPSelDropdown
        if dd and dd.SetValues then pcall(function() dd:SetValues(getPlayers()) end) end
    end
    Players.PlayerAdded:Connect(function() task.wait(0.5); refreshTPDropdown() end)
    Players.PlayerRemoving:Connect(function() task.wait(0.5); refreshTPDropdown() end)
    task.spawn(function()
        while true do task.wait(3); refreshTPDropdown() end
    end)
end)
if not okPlayer then warn("[Player] 初期化失敗: " .. tostring(errPlayer)) end

-- Keybinds タブ（Click TP / Bring / Spawn Pallet）
local KeybindScreenGui = nil
local okKey, errKey = pcall(function()
    local service = setmetatable({}, {
        __index = function(self, k)
            local s = game:GetService(k); rawset(self, k, s); return s
        end,
    })
    local PlayerGui = localPlayer:WaitForChild("PlayerGui")
    local menuToys = ReplicatedStorage:WaitForChild("MenuToys", 5)
    local grabEvents = ReplicatedStorage:WaitForChild("GrabEvents", 5)
    local SpawnToyRemoteFunction = menuToys and menuToys:WaitForChild("SpawnToyRemoteFunction", 5)
    local SetNetworkOwner        = grabEvents and grabEvents:WaitForChild("SetNetworkOwner", 5)
    local DestroyGrabLine        = grabEvents and grabEvents:WaitForChild("DestroyGrabLine", 5)
    if not (SpawnToyRemoteFunction and SetNetworkOwner and DestroyGrabLine) then
        warn("[Keybinds] 必要なリモートが見つかりません")
        return
    end
    local CharacterEvents = ReplicatedStorage:FindFirstChild("CharacterEvents")
    local StruggleEvent = CharacterEvents and CharacterEvents:FindFirstChild("Struggle")

    Config.ClickTPKey       = Config.ClickTPKey       or Enum.KeyCode.Z
    Config.BringKey         = Config.BringKey         or Enum.KeyCode.G
    Config.TPMode           = Config.TPMode           or "ClickTP"
    Config.ClickTPfutuu     = Config.ClickTPfutuu     or false
    Config.BringToggleValue = Config.BringToggleValue or false
    Config.palletConn       = Config.palletConn       or nil
    Config.TPZcon           = Config.TPZcon           or nil
    Config.TPZconall        = Config.TPZconall        or nil
    Config.TPZholdCn        = Config.TPZholdCn        or nil
    Config.holdtoggletp     = Config.holdtoggletp     or false
    Config.TPZContro        = Config.TPZContro        or nil
    Config.MobileTPDownCon  = Config.MobileTPDownCon  or nil
    Config.MobileTPUpCon    = Config.MobileTPUpCon    or nil
    Config.MobileTPLeaveCon = Config.MobileTPLeaveCon or nil
    Config.MobileTPClickCon = Config.MobileTPClickCon or nil

    local function GetCharacter() return localPlayer.Character end
    local function spawntoy(name, cframe, vector3)
        if not SpawnToyRemoteFunction then return nil end
        local folder = service.Workspace:FindFirstChild(localPlayer.Name .. "SpawnedInToys")
        if not folder then return nil end
        local spawned
        local conn
        conn = folder.ChildAdded:Connect(function(child)
            if child.Name == name then spawned = child; conn:Disconnect() end
        end)
        task.spawn(function()
            pcall(function() SpawnToyRemoteFunction:InvokeServer(name, cframe, vector3 or Vector3.zero) end)
        end)
        local t = tick()
        repeat task.wait(0.05) until spawned or (tick() - t) > 2
        if conn then pcall(function() conn:Disconnect() end) end
        return spawned
    end

    local mainUI = Instance.new("ScreenGui")
    mainUI.Name = "ui"; mainUI.ResetOnSpawn = false
    mainUI.IgnoreGuiInset = false; mainUI.DisplayOrder = 0
    KeybindScreenGui = mainUI

    local tpButton = Instance.new("ImageButton")
    tpButton.Name = "tpButton"
    tpButton.Position = UDim2.new(1, -267, 1, -90)
    tpButton.Size = UDim2.new(0, 70, 0, 70)
    tpButton.BackgroundTransparency = 1
    tpButton.Image = "rbxassetid://97166444"
    tpButton.ScaleType = Enum.ScaleType.Stretch
    tpButton.ImageColor3 = Color3.fromRGB(148, 148, 148)
    tpButton.ImageTransparency = 0.2
    tpButton.Visible = false
    tpButton.Parent = mainUI

    local tpLabel = Instance.new("ImageLabel")
    tpLabel.Size = UDim2.new(1, 0, 1, 0)
    tpLabel.BackgroundTransparency = 1
    tpLabel.Image = "rbxassetid://126631801334895"
    tpLabel.ScaleType = Enum.ScaleType.Stretch
    tpLabel.ImageColor3 = Color3.fromRGB(198, 198, 198)
    tpLabel.ImageTransparency = 0.2
    tpLabel.Parent = tpButton

    local palletButton = Instance.new("ImageButton")
    palletButton.Name = "palletButton"
    palletButton.Position = UDim2.new(1, -378, 1, -80)
    palletButton.Size = UDim2.new(0, 50, 0, 50)
    palletButton.BackgroundTransparency = 1
    palletButton.Image = "rbxassetid://97166444"
    palletButton.ScaleType = Enum.ScaleType.Stretch
    palletButton.ImageColor3 = Color3.fromRGB(148, 148, 148)
    palletButton.ImageTransparency = 0.2
    palletButton.Visible = false
    palletButton.Parent = mainUI

    local palletLabel = Instance.new("ImageLabel")
    palletLabel.Size = UDim2.new(1, 0, 1, 0)
    palletLabel.BackgroundTransparency = 1
    palletLabel.Image = "rbxassetid://77142072031982"
    palletLabel.ScaleType = Enum.ScaleType.Stretch
    palletLabel.ImageColor3 = Color3.fromRGB(198, 198, 198)
    palletLabel.ImageTransparency = 0.2
    palletLabel.Parent = palletButton

    local bringButton = Instance.new("ImageButton")
    bringButton.Name = "bringButton"
    bringButton.Position = UDim2.new(1, -325, 1, -80)
    bringButton.Size = UDim2.new(0, 50, 0, 50)
    bringButton.BackgroundTransparency = 1
    bringButton.Image = "rbxassetid://97166444"
    bringButton.ScaleType = Enum.ScaleType.Stretch
    bringButton.ImageColor3 = Color3.fromRGB(148, 148, 148)
    bringButton.ImageTransparency = 0.2
    bringButton.Visible = false
    bringButton.Parent = mainUI

    local bringLabel = Instance.new("ImageLabel")
    bringLabel.Position = UDim2.new(0.1, 0, 0.14, 0)
    bringLabel.Size = UDim2.new(0.8, 0, 0.65, 2)
    bringLabel.BackgroundTransparency = 1
    bringLabel.Image = "rbxassetid://130703864968637"
    bringLabel.ScaleType = Enum.ScaleType.Stretch
    bringLabel.ImageColor3 = Color3.fromRGB(198, 198, 198)
    bringLabel.ImageTransparency = 0.2
    bringLabel.Parent = bringButton

    mainUI.Parent = PlayerGui
    local Playa = Tabs.Keybinds:AddLeftGroupbox("keybinds", "keyboard")

    Playa:AddDropdown("TPmode", {
        Text = "TP Mode", Default = "ClickTP",
        Values = {"ClickTP", "ClickTP (Hold)"},
        Callback = function(Value)
            Config.TPMode = Value
            Config.holdtoggletp = false
            if Config.TPZholdCn then Config.TPZholdCn:Disconnect(); Config.TPZholdCn = nil end
        end
    })

    Playa:AddToggle("ClickTPZ", {
        Text = "Click TP (Z)", Default = false,
        Callback = function(Value)
            Config.ClickTPfutuu = Value
            local isMobile = service.UserInputService.TouchEnabled
            if Config.TPZcon then Config.TPZcon:Disconnect(); Config.TPZcon = nil end
            if Config.TPZconall then Config.TPZconall:Disconnect(); Config.TPZconall = nil end
            if Config.TPZholdCn then Config.TPZholdCn:Disconnect(); Config.TPZholdCn = nil end
            if Config.MobileTPDownCon then Config.MobileTPDownCon:Disconnect(); Config.MobileTPDownCon = nil end
            if Config.MobileTPUpCon then Config.MobileTPUpCon:Disconnect(); Config.MobileTPUpCon = nil end
            if Config.MobileTPLeaveCon then Config.MobileTPLeaveCon:Disconnect(); Config.MobileTPLeaveCon = nil end
            if Config.MobileTPClickCon then Config.MobileTPClickCon:Disconnect(); Config.MobileTPClickCon = nil end
            Config.holdtoggletp = false
            tpButton.Visible = Config.ClickTPfutuu
            if Config.ClickTPfutuu then
                Config.MobileTPDownCon = tpButton.MouseButton1Down:Connect(function()
                    if Config.TPMode == "ClickTP (Hold)" and Config.ClickTPfutuu then
                        Config.holdtoggletp = true
                        if not Config.TPZholdCn then
                            Config.TPZholdCn = service.RunService.Heartbeat:Connect(function()
                                if Config.holdtoggletp and Config.ClickTPfutuu then
                                    local CharacterTP = Config.TPZContro or localPlayer.Character
                                    if CharacterTP then
                                        local originPartName = Config.TPZContro and "Head" or (localPlayer.Character and "CamPart" or nil)
                                        if originPartName and CharacterTP:FindFirstChild(originPartName) then
                                            local _, hitPosition = service.Workspace:FindPartOnRayWithIgnoreList(
                                                Ray.new(CharacterTP[originPartName].Position, localPlayer.Character.CamPart.CFrame.lookVector * 5000),
                                                { CharacterTP })
                                            if CharacterTP:FindFirstChild("HumanoidRootPart") then
                                                CharacterTP.HumanoidRootPart.CFrame = CFrame.new(hitPosition.X, hitPosition.Y + 3, hitPosition.Z)
                                            end
                                        end
                                    end
                                else
                                    if Config.TPZholdCn then Config.TPZholdCn:Disconnect(); Config.TPZholdCn = nil end
                                end
                            end)
                        end
                    end
                end)
                Config.MobileTPUpCon = tpButton.MouseButton1Up:Connect(function()
                    if Config.TPMode == "ClickTP (Hold)" then
                        Config.holdtoggletp = false
                        if Config.TPZholdCn then Config.TPZholdCn:Disconnect(); Config.TPZholdCn = nil end
                    end
                end)
                Config.MobileTPLeaveCon = tpButton.MouseLeave:Connect(function()
                    if Config.TPMode == "ClickTP (Hold)" then
                        Config.holdtoggletp = false
                        if Config.TPZholdCn then Config.TPZholdCn:Disconnect(); Config.TPZholdCn = nil end
                    end
                end)
                Config.MobileTPClickCon = tpButton.MouseButton1Click:Connect(function()
                    if Config.TPMode == "ClickTP" and Config.ClickTPfutuu then
                        local CharacterTP = Config.TPZContro or localPlayer.Character
                        if CharacterTP then
                            local originPartName = Config.TPZContro and "Head" or (localPlayer.Character and "CamPart" or nil)
                            if originPartName and CharacterTP:FindFirstChild(originPartName) then
                                local _, hitPosition = service.Workspace:FindPartOnRayWithIgnoreList(
                                    Ray.new(CharacterTP[originPartName].Position, localPlayer.Character.CamPart.CFrame.lookVector * 5000),
                                    { CharacterTP })
                                if CharacterTP:FindFirstChild("HumanoidRootPart") then
                                    CharacterTP.HumanoidRootPart.CFrame = CFrame.new(hitPosition.X, hitPosition.Y + 3, hitPosition.Z)
                                end
                            end
                        end
                    end
                end)
                if not isMobile then
                    Config.TPZcon = service.UserInputService.InputBegan:Connect(function(input, gp)
                        if gp then return end
                        if input.KeyCode == Config.ClickTPKey and Config.ClickTPfutuu then
                            if Config.TPMode == "ClickTP" then
                                local CharacterTP = Config.TPZContro or localPlayer.Character
                                if CharacterTP then
                                    local originPartName = Config.TPZContro and "Head" or (localPlayer.Character and "CamPart" or nil)
                                    if originPartName and CharacterTP:FindFirstChild(originPartName) then
                                        local _, hitPosition = service.Workspace:FindPartOnRayWithIgnoreList(
                                            Ray.new(CharacterTP[originPartName].Position, localPlayer.Character.CamPart.CFrame.lookVector * 5000),
                                            { CharacterTP })
                                        if CharacterTP:FindFirstChild("HumanoidRootPart") then
                                            CharacterTP.HumanoidRootPart.CFrame = CFrame.new(hitPosition.X, hitPosition.Y + 3, hitPosition.Z)
                                        end
                                    end
                                end
                            elseif Config.TPMode == "ClickTP (Hold)" then
                                Config.holdtoggletp = true
                                if not Config.TPZholdCn then
                                    Config.TPZholdCn = service.RunService.Heartbeat:Connect(function()
                                        if Config.holdtoggletp and Config.ClickTPfutuu then
                                            local CharacterTP = Config.TPZContro or localPlayer.Character
                                            if CharacterTP then
                                                local originPartName = Config.TPZContro and "Head" or (localPlayer.Character and "CamPart" or nil)
                                                if originPartName and CharacterTP:FindFirstChild(originPartName) then
                                                    local _, hitPosition = service.Workspace:FindPartOnRayWithIgnoreList(
                                                        Ray.new(CharacterTP[originPartName].Position, localPlayer.Character.CamPart.CFrame.lookVector * 5000),
                                                        { CharacterTP })
                                                    if CharacterTP:FindFirstChild("HumanoidRootPart") then
                                                        CharacterTP.HumanoidRootPart.CFrame = CFrame.new(hitPosition.X, hitPosition.Y + 3, hitPosition.Z)
                                                    end
                                                end
                                            end
                                        else
                                            if Config.TPZholdCn then Config.TPZholdCn:Disconnect(); Config.TPZholdCn = nil end
                                        end
                                    end)
                                end
                            end
                        end
                    end)
                    Config.TPZconall = service.UserInputService.InputEnded:Connect(function(input, gp)
                        if input.KeyCode == Config.ClickTPKey then
                            Config.holdtoggletp = false
                            if Config.TPZholdCn then Config.TPZholdCn:Disconnect(); Config.TPZholdCn = nil end
                        end
                    end)
                end
            end
        end
    })

    Playa:AddLabel("Click TP Key"):AddKeyPicker("ClickTPKeybind", {
        Default = "Z", Mode = "Press", Modes = { "Press" }, Text = "Click TP Key",
        ChangedCallback = function(KeyCode, Modifiers)
            if typeof(KeyCode) == "EnumItem" and KeyCode.EnumType == Enum.KeyCode then
                Config.ClickTPKey = KeyCode
                if Config.ClickTPfutuu and Playa.Toggles and Playa.Toggles.ClickTPZ then
                    Playa.Toggles.ClickTPZ:SetValue(true)
                end
            end
        end,
    })

    local BringToggleData = { KeyConnection = nil, ButtonConnection = nil }
    Playa:AddToggle("BringG", {
        Text = "Bring", Default = false,
        Callback = function(Value)
            Config.BringToggleValue = Value
            local data = BringToggleData
            if data.KeyConnection then data.KeyConnection:Disconnect(); data.KeyConnection = nil end
            if data.ButtonConnection then data.ButtonConnection:Disconnect(); data.ButtonConnection = nil end
            bringButton.Visible = Value
            if Value then
                local function doBringLogic()
                    task.spawn(function()
                        local playerGuiObj = localPlayer:FindFirstChild("PlayerGui")
                        if not playerGuiObj then return end
                        local crosshairs = playerGuiObj:FindFirstChild("Crosshairs")
                        if not crosshairs then return end
                        local crosshairsFrame = crosshairs:FindFirstChild("CrosshairsFrame")
                        if not crosshairsFrame then return end
                        local camera = service.Workspace.CurrentCamera
                        local rayOrigin = camera.CFrame.Position
                        local rayDirection = camera.CFrame.LookVector * 1000
                        local rp = RaycastParams.new()
                        rp.FilterType = Enum.RaycastFilterType.Exclude
                        rp.FilterDescendantsInstances = { localPlayer.Character }
                        local rayResult = service.Workspace:Raycast(rayOrigin, rayDirection, rp)
                        if not rayResult then return end
                        local targetPart = rayResult.Instance
                        if not targetPart then return end
                        local ignoredNames = { Map = true, Plots = true, Waypoints = true, Slots = true }
                        local current = targetPart
                        while current and current ~= service.Workspace do
                            if ignoredNames[current.Name] then return end
                            current = current.Parent
                        end
                        local char = GetCharacter()
                        local hrp = char and char:FindFirstChild("HumanoidRootPart")
                        if not hrp then return end
                        local characterModel = targetPart:FindFirstAncestorWhichIsA("Model")
                        local hasHumanoid = false
                        if characterModel then
                            local humanoid = characterModel:FindFirstChildOfClass("Humanoid")
                            if humanoid then hasHumanoid = true end
                        end
                        if characterModel and hasHumanoid then
                            local playerModel = characterModel
                            local torso = playerModel:FindFirstChild("Torso") or playerModel:FindFirstChild("UpperTorso")
                            local head = playerModel:FindFirstChild("Head")
                            if not torso or not hrp then return end
                            if torso and torso.Parent then
                                if StruggleEvent then pcall(function() StruggleEvent:FireServer() end) end
                                local stop = false
                                task.spawn(function()
                                    repeat
                                        task.wait(0.01)
                                        local ownerVal = torso:FindFirstChild("PartOwner")
                                        if ownerVal and ownerVal.Value == localPlayer.Name then
                                            stop = true; break
                                        end
                                    until stop
                                end)
                                local initialDist = (hrp.Position - torso.Position).Magnitude
                                if initialDist <= 24 then
                                    for i = 1, 12 do
                                        if stop then break end
                                        SetNetworkOwner:FireServer(torso, torso.CFrame)
                                        task.wait(0.02)
                                    end
                                    task.spawn(function()
                                        repeat task.wait() until (head and head.AssemblyRootPart and not head:IsGrounded() and head.AssemblyRootPart.ReceiveAge == 0) or not playerModel
                                        if hrp and torso then
                                            torso.CFrame = hrp.CFrame * CFrame.new(0, 0, -4)
                                            local targetHRP = playerModel:FindFirstChild("HumanoidRootPart")
                                            if targetHRP then targetHRP.AssemblyLinearVelocity = Vector3.zero end
                                        end
                                    end)
                                else
                                    local origPos = hrp.CFrame
                                    task.wait(0.03)
                                    for i = 1, 18 do
                                        if stop then break end
                                        local targetPos = torso.Position
                                        local vel = torso.AssemblyLinearVelocity
                                        if vel.Magnitude >= 2 then
                                            local pingMs = service.Stats.Network.ServerStatsItem["Data Ping"]:GetValue()
                                            local predTime = (pingMs / 1000) * 0.8 + 0.05
                                            local gravity = Vector3.new(0, -service.Workspace.Gravity * 0.5, 0)
                                            targetPos = torso.Position + (vel * predTime) + (gravity * predTime * predTime * 0.5)
                                        end
                                        hrp.CFrame = CFrame.new(targetPos) * CFrame.new(0, 10, 0)
                                        task.wait(0.01)
                                        SetNetworkOwner:FireServer(torso, torso.CFrame)
                                    end
                                    task.wait(0.01)
                                    hrp.CFrame = origPos
                                end
                                stop = true
                                DestroyGrabLine:FireServer(torso)
                            end
                        else
                            if targetPart and targetPart.Parent then
                                if StruggleEvent then pcall(function() StruggleEvent:FireServer() end) end
                                local stop = false
                                task.spawn(function()
                                    repeat
                                        task.wait(0.01)
                                        local ownerVal = targetPart:FindFirstChild("PartOwner")
                                        if ownerVal and ownerVal.Value == localPlayer.Name then
                                            stop = true; break
                                        end
                                    until stop
                                end)
                                local initialDist = (hrp.Position - targetPart.Position).Magnitude
                                if initialDist <= 29 then
                                    for i = 1, 12 do
                                        if stop then break end
                                        SetNetworkOwner:FireServer(targetPart, targetPart.CFrame)
                                        task.wait(0.02)
                                    end
                                else
                                    local origPos = hrp.CFrame
                                    task.wait(0.03)
                                    for i = 1, 18 do
                                        if stop then break end
                                        local targetPos = targetPart.Position
                                        local vel = targetPart.AssemblyLinearVelocity
                                        if vel.Magnitude >= 2 then
                                            local pingMs = service.Stats.Network.ServerStatsItem["Data Ping"]:GetValue()
                                            local predTime = (pingMs / 1000) * 0.8 + 0.05
                                            local gravity = Vector3.new(0, -service.Workspace.Gravity * 0.5, 0)
                                            targetPos = targetPart.Position + (vel * predTime) + (gravity * predTime * predTime * 0.5)
                                        end
                                        hrp.CFrame = CFrame.new(targetPos) * CFrame.new(0, 10, 0)
                                        task.wait(0.01)
                                        SetNetworkOwner:FireServer(targetPart, targetPart.CFrame)
                                    end
                                    task.wait(0.01)
                                    hrp.CFrame = origPos
                                end
                                stop = true
                                repeat task.wait() until (function()
                                    local ownerVal = targetPart:FindFirstChild("PartOwner")
                                    return ownerVal and ownerVal.Value == localPlayer.Name
                                end)()
                                if hrp then
                                    local arp = targetPart.AssemblyRootPart
                                    if arp then arp.CFrame = hrp.CFrame + (hrp.CFrame.LookVector * 5) end
                                    DestroyGrabLine:FireServer(arp or targetPart)
                                end
                            end
                        end
                    end)
                end
                data.ButtonConnection = bringButton.MouseButton1Click:Connect(doBringLogic)
                data.KeyConnection = service.UserInputService.InputBegan:Connect(function(input, gp)
                    if not gp and input.KeyCode == Config.BringKey then doBringLogic() end
                end)
            end
        end,
    })

    Playa:AddLabel("Bring Key"):AddKeyPicker("BringKeybind", {
        Default = "G", Mode = "Press", Modes = { "Press" }, Text = "Bring Key",
        ChangedCallback = function(KeyCode, Modifiers)
            if typeof(KeyCode) == "EnumItem" and KeyCode.EnumType == Enum.KeyCode then
                Config.BringKey = KeyCode
                if Config.BringToggleValue and Playa.Toggles and Playa.Toggles.BringG then
                    Playa.Toggles.BringG:SetValue(true)
                end
            end
        end,
    })

    Playa:AddToggle("Spawn", {
        Text = "Spawn Pallet (Tab)", Default = false,
        Callback = function(valuee)
            if Config.palletConn then Config.palletConn:Disconnect(); Config.palletConn = nil end
            service.ContextActionService:UnbindAction("Spawn Pallet (TAB)")
            palletButton.Visible = valuee
            if valuee then
                local function spawnPallet()
                    local char = localPlayer.Character
                    if not char or not char:FindFirstChild("CamPart") then return end
                    local toyName = "PalletLightBrown"
                    local cf = char.CamPart.CFrame
                    local rot = Vector3.new(0, char.CamPart.Orientation.Y, 0)
                    return spawntoy(toyName, cf, rot)
                end
                Config.palletConn = palletButton.MouseButton1Click:Connect(spawnPallet)
                service.ContextActionService:BindAction("Spawn Pallet (TAB)", function(palspawn, palspawn2, _)
                    if palspawn == "Spawn Pallet (TAB)" and palspawn2 == Enum.UserInputState.Begin then
                        spawnPallet()
                    end
                end, false, Enum.KeyCode.Tab)
            end
        end,
    })

    Playa:AddLabel("enjoy")
end)
if not okKey then warn("[Keybinds] 初期化失敗: " .. tostring(errKey)) end

-- Watermark
local okMark, errMark = pcall(function()
local FenrirWatermark = Library:AddDraggableLabel("[ Fenrir ]", WINDOW_ICON_ID)
FenrirWatermark:SetVisible(true)

task.spawn(function()
    local frames, lastTime, currentFps, currentPing = 0, tick(), 0, 0
    RunService.Heartbeat:Connect(function()
        frames = frames + 1
        local now = tick()
        if now - lastTime >= 1 then
            currentFps = frames
            frames = 0
            lastTime = now
            pcall(function() currentPing = GetPacketPingMs() end)
        end
    end)
    while FenrirWatermark and FenrirWatermark.Label and FenrirWatermark.Label.Parent do
        pcall(function()
            FenrirWatermark:SetText(("[ Fenrir ] | %d fps | %d ms"):format(currentFps, currentPing))
        end)
        task.wait(1)
    end
end)
end)
if not okMark then warn("[Watermark] 初期化失敗: " .. tostring(errMark)) end

task.spawn(function()
    task.wait(1)
    if not defenceState.AutoAntiLag then return end
    pcall(function()
        if Library.Toggles and Library.Toggles.AntiLag then
            Library.Toggles.AntiLag:SetValue(true)
        end
    end)
end)

Library:OnUnload(function()
    Defence._unloaded = true
    if KeybindScreenGui then
        pcall(function() KeybindScreenGui:Destroy() end)
        KeybindScreenGui = nil
    end
    pcall(function()
        antiBlobmanKillActive = false
        if antiBlobmanKillTask then pcall(function() task.cancel(antiBlobmanKillTask) end); antiBlobmanKillTask = nil end
        AntiKillStompSys.active = false
        if AntiKillStompSys.task then pcall(function() task.cancel(AntiKillStompSys.task) end); AntiKillStompSys.task = nil end
        for _, c in ipairs(AntiKillStompSys.fastConns or {}) do pcall(function() c:Disconnect() end) end
        AntiKillStompSys.fastConns = {}
        if antiInputV2.hbConn then pcall(function() antiInputV2.hbConn:Disconnect() end); antiInputV2.hbConn = nil end
        if antiInputV2.respawnConn then pcall(function() antiInputV2.respawnConn:Disconnect() end); antiInputV2.respawnConn = nil end
        if DesyncSys.Enabled and DesyncSys.HeartbeatConn then DesyncSys.HeartbeatConn:Disconnect(); DesyncSys.HeartbeatConn = nil end
        if DesyncSys.Enabled then
            if DesyncSys.Root and DesyncSys.Root.Parent then pcall(sethiddenproperty, DesyncSys.Root, "PhysicsRepRootPart", nil) end
            if DesyncSys.OriginalRate then pcall(setfflag, "S2PhysicsSenderRate", tostring(DesyncSys.OriginalRate)) end
        end
        PCLDBreakSys.Running = false
    end)
    for _, conn in ipairs(Defence._conns) do
        pcall(function() conn:Disconnect() end)
    end
    table.clear(Defence._conns)
end)
