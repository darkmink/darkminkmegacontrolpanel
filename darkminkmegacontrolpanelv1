--==============================================================
-- DARKMINK MEGA CONTROL PANEL - FULL MERGED & UPGRADED
-- CHARACTER | LOCATION | FIX LAG | SERVER | SETTING | QUICK KEY | PLAYER | AUTO CLICK | ZOOM
-- RightShift toggles the whole panel.
--==============================================================

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local TeleportService = game:GetService("TeleportService")
local HttpService = game:GetService("HttpService")
local TweenService = game:GetService("TweenService")
local GuiService = game:GetService("GuiService")
local Workspace = game:GetService("Workspace")

local VirtualInputManager = nil
pcall(function()
	VirtualInputManager = game:GetService("VirtualInputManager")
end)

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

local oldMaster = PlayerGui:FindFirstChild("MegaControlPanel")
if oldMaster then oldMaster:Destroy() end

local oldQuickKeyGui = PlayerGui:FindFirstChild("DarkminkQuickKeyBarGui")
if oldQuickKeyGui then oldQuickKeyGui:Destroy() end

local oldAutoClickOverlayGui = PlayerGui:FindFirstChild("DarkminkAutoClickOverlayGui")
if oldAutoClickOverlayGui then oldAutoClickOverlayGui:Destroy() end

local oldZoomStandalone = PlayerGui:FindFirstChild("ZoomRespawnControlGui")
if oldZoomStandalone then oldZoomStandalone:Destroy() end

local oldMarkerFolder = Workspace:FindFirstChild("DarkminkRespawnMarkers")
if oldMarkerFolder then oldMarkerFolder:Destroy() end

local oldBlur = Lighting:FindFirstChild("DarkminkBackgroundBlur")
if oldBlur then oldBlur:Destroy() end

--==============================================================
-- PERSISTENT CONFIG STORE (AUTO SAVE / LOAD)
--==============================================================
local SAVE_FILE = "darkmink_mega_panel_config_v2.json"

local DefaultConfig = {
	menuScale = 100,
	quickKeyScale = 100,
	transparentMenuPercent = 100,
	espSystemEnabled = true,
	espAllEnabled = true,
	speedValue = 32,
	jumpValue = 70,
	flySpeedValue = 50,
	followDistance = 5,
	zoomStepDistance = 100,
	tpMode = "HOTKEY", -- "HOTKEY" or "DOUBLE_CLICK"
	tpModifierKey = "LeftControl",
	hotkeys = {
		WALK_SPEED = "Q",
		JUMP_POWER = "J",
		FLY = "F",
		INFINITY_JUMP = "NONE",
		INVISIBILITY = "NONE",
		NO_CLIP = "NONE",
		HOTKEY_CLICK_TP = "NONE",
		CHANGE_PLAYER_TP = "NONE",
		START_STOP = "NONE",
		FPS_BOOST = "NONE",
		WHITE_SCREEN = "NONE",
		AUTO_CLICK = "NONE",
		RESPAM_IN_DIE_PLACE = "NONE",
		RESPAM_IN_CHOOSE_PLACE = "NONE",
		ZOOM_CAMERA = "NONE",
	},
	quickKeyActive = {
		WALK_SPEED = false,
		JUMP_POWER = false,
		FLY = false,
		INFINITY_JUMP = false,
		INVISIBILITY = false,
		NO_CLIP = false,
		HOTKEY_CLICK_TP = false,
		CHANGE_PLAYER_TP = false,
		START_STOP = false,
		FPS_BOOST = false,
		WHITE_SCREEN = false,
		AUTO_CLICK = false,
		RESPAM_IN_DIE_PLACE = false,
		RESPAM_IN_CHOOSE_PLACE = false,
		ZOOM_CAMERA = false,
	},
	quickKeyOrder = {},
	quickBarPos = { xScale = 0.84, xOffset = 0, yScale = 0.25, yOffset = 0 },
	quickBarMinimized = false,
}

local function deepCopy(tbl)
	if type(tbl) ~= "table" then return tbl end
	local copy = {}
	for k, v in pairs(tbl) do
		copy[k] = deepCopy(v)
	end
	return copy
end

local Config = deepCopy(DefaultConfig)

local function sanitizeKeyName(val)
	if type(val) ~= "string" then return "NONE" end
	local trimmed = string.upper(val:gsub("^%s*(.-)%s*$", "%1"))
	if trimmed == "" or trimmed == "NONE" or trimmed == "UNKNOWN" then
		return "NONE"
	end
	return trimmed
end

local function normalizeConfig(raw)
	local out = deepCopy(DefaultConfig)
	if type(raw) ~= "table" then return out end

	if type(raw.menuScale) == "number" then
		out.menuScale = math.clamp(math.floor(raw.menuScale + 0.5), 1, 200)
	end
	if type(raw.quickKeyScale) == "number" then
		out.quickKeyScale = math.clamp(math.floor(raw.quickKeyScale + 0.5), 25, 250)
	end
	if type(raw.transparentMenuPercent) == "number" then
		out.transparentMenuPercent = math.clamp(math.floor(raw.transparentMenuPercent + 0.5), 0, 100)
	elseif type(raw.blurPercent) == "number" then
		out.transparentMenuPercent = math.clamp(math.floor(raw.blurPercent + 0.5), 0, 100)
	end
	if type(raw.espSystemEnabled) == "boolean" then
		out.espSystemEnabled = raw.espSystemEnabled
	end
	if type(raw.espAllEnabled) == "boolean" then
		out.espAllEnabled = raw.espAllEnabled
	end
	if type(raw.speedValue) == "number" then
		out.speedValue = math.clamp(raw.speedValue, 1, 1000)
	end
	if type(raw.jumpValue) == "number" then
		out.jumpValue = math.clamp(raw.jumpValue, 1, 500)
	end
	if type(raw.flySpeedValue) == "number" then
		out.flySpeedValue = math.clamp(raw.flySpeedValue, 1, 1000)
	end
	if type(raw.followDistance) == "number" then
		out.followDistance = math.clamp(math.floor(raw.followDistance), 1, 50)
	end
	if type(raw.zoomStepDistance) == "number" then
		out.zoomStepDistance = math.clamp(math.floor(raw.zoomStepDistance + 0.5), 1, 1000)
	end
	if raw.tpMode == "HOTKEY" or raw.tpMode == "DOUBLE_CLICK" then
		out.tpMode = raw.tpMode
	end
	if type(raw.tpModifierKey) == "string" and raw.tpModifierKey ~= "" then
		out.tpModifierKey = raw.tpModifierKey
	end
	if type(raw.quickBarMinimized) == "boolean" then
		out.quickBarMinimized = raw.quickBarMinimized
	end
	if type(raw.quickBarPos) == "table" then
		out.quickBarPos = {
			xScale = tonumber(raw.quickBarPos.xScale) or 0.84,
			xOffset = tonumber(raw.quickBarPos.xOffset) or 0,
			yScale = tonumber(raw.quickBarPos.yScale) or 0.25,
			yOffset = tonumber(raw.quickBarPos.yOffset) or 0,
		}
	end
	if type(raw.hotkeys) == "table" then
		if raw.hotkeys.CTRL_CLICK_TP ~= nil and raw.hotkeys.HOTKEY_CLICK_TP == nil then
			raw.hotkeys.HOTKEY_CLICK_TP = raw.hotkeys.CTRL_CLICK_TP
		end
		for k in pairs(out.hotkeys) do
			if raw.hotkeys[k] ~= nil then
				out.hotkeys[k] = sanitizeKeyName(raw.hotkeys[k])
			end
		end
	end
	if type(raw.quickKeyActive) == "table" then
		if raw.quickKeyActive.CTRL_CLICK_TP ~= nil and raw.quickKeyActive.HOTKEY_CLICK_TP == nil then
			raw.quickKeyActive.HOTKEY_CLICK_TP = raw.quickKeyActive.CTRL_CLICK_TP
		end
		for k in pairs(out.quickKeyActive) do
			if type(raw.quickKeyActive[k]) == "boolean" then
				out.quickKeyActive[k] = raw.quickKeyActive[k]
			end
		end
	end
	if type(raw.quickKeyOrder) == "table" then
		local seen = {}
		local cleanOrder = {}
		for _, id in ipairs(raw.quickKeyOrder) do
			local mappedId = (id == "CTRL_CLICK_TP") and "HOTKEY_CLICK_TP" or id
			if type(mappedId) == "string" and out.quickKeyActive[mappedId] ~= nil and not seen[mappedId] then
				seen[mappedId] = true
				table.insert(cleanOrder, mappedId)
			end
		end
		out.quickKeyOrder = cleanOrder
	end

	local present = {}
	for _, id in ipairs(out.quickKeyOrder) do
		present[id] = out.quickKeyActive[id] == true
	end
	local rebuilt = {}
	for _, id in ipairs(out.quickKeyOrder) do
		if out.quickKeyActive[id] then
			table.insert(rebuilt, id)
		end
	end
	for id, active in pairs(out.quickKeyActive) do
		if active and not present[id] then
			table.insert(rebuilt, id)
		end
	end
	out.quickKeyOrder = rebuilt

	return out
end

local function loadConfig()
	local loaded = nil

	local g = (typeof(getgenv) == "function") and pcall(getgenv) and getgenv() or nil
	if g and type(g._DARKMINK_CONFIG_DATA_V2) == "table" then
		loaded = g._DARKMINK_CONFIG_DATA_V2
	end

	if not loaded and typeof(isfile) == "function" and typeof(readfile) == "function" then
		local okExists, exists = pcall(isfile, SAVE_FILE)
		if okExists and exists then
			local okRead, content = pcall(readfile, SAVE_FILE)
			if okRead and type(content) == "string" and #content > 0 then
				local okDecode, decoded = pcall(function()
					return HttpService:JSONDecode(content)
				end)
				if okDecode and type(decoded) == "table" then
					loaded = decoded
				end
			end
		end
	end

	if not loaded then
		local attr = LocalPlayer:GetAttribute("DarkminkMegaConfigV2")
		if type(attr) == "string" and #attr > 0 then
			local okDecode, decoded = pcall(function()
				return HttpService:JSONDecode(attr)
			end)
			if okDecode and type(decoded) == "table" then
				loaded = decoded
			end
		end
	end

	Config = normalizeConfig(loaded)
end

local function saveConfig()
	Config = normalizeConfig(Config)
	local encoded = nil
	pcall(function()
		encoded = HttpService:JSONEncode(Config)
	end)

	local g = (typeof(getgenv) == "function") and pcall(getgenv) and getgenv() or nil
	if g then
		pcall(function()
			g._DARKMINK_CONFIG_DATA_V2 = deepCopy(Config)
		end)
	end

	if encoded then
		pcall(function()
			LocalPlayer:SetAttribute("DarkminkMegaConfigV2", encoded)
		end)
		if typeof(writefile) == "function" then
			pcall(writefile, SAVE_FILE, encoded)
		end
	end
end

loadConfig()

--==============================================================
-- TRANSPARENT MENU CONTROLLER
--==============================================================
local setTransparentMenuExternal = nil
local menuTransparencyTargets = {}

local function registerMenuTransparencyTarget(obj, baseTransparency)
	if obj then
		menuTransparencyTargets[obj] = baseTransparency or 0
	end
end

local function applyTransparentMenuPercent(pct, silent)
	local clamped = math.clamp(math.floor((tonumber(pct) or 100) + 0.5), 0, 100)
	Config.transparentMenuPercent = clamped

	local extraAlpha = ((100 - clamped) / 100) * 0.9
	for obj, baseAlpha in pairs(menuTransparencyTargets) do
		if obj and obj.Parent then
			pcall(function()
				obj.BackgroundTransparency = math.clamp(baseAlpha + extraAlpha, 0, 0.95)
			end)
		end
	end

	saveConfig()
	if setTransparentMenuExternal and not silent then
		setTransparentMenuExternal(clamped, true)
	end
end

--==============================================================
-- MAIN MASTER GUI
--==============================================================
local MasterGui = Instance.new("ScreenGui")
MasterGui.Name = "MegaControlPanel"
MasterGui.ResetOnSpawn = false
MasterGui.IgnoreGuiInset = true
MasterGui.DisplayOrder = 1000
MasterGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
MasterGui.Parent = PlayerGui

local Window = Instance.new("Frame")
Window.Name = "MainWindow"
Window.Size = UDim2.fromOffset(560, 560)
Window.Position = UDim2.new(0.5, -280, 0.5, -280)
Window.BackgroundColor3 = Color3.fromRGB(12, 19, 33)
Window.BorderSizePixel = 0
Window.Active = true
Window.ZIndex = 10
Window.Parent = MasterGui
Instance.new("UICorner", Window).CornerRadius = UDim.new(0, 12)
local windowStroke = Instance.new("UIStroke", Window)
windowStroke.Color = Color3.fromRGB(55, 135, 235)
windowStroke.Thickness = 2
registerMenuTransparencyTarget(Window, 0)

local MasterScale = Instance.new("UIScale")
MasterScale.Name = "MasterMenuScale"
MasterScale.Scale = Config.menuScale / 100
MasterScale.Parent = Window

local Header = Instance.new("Frame")
Header.Size = UDim2.new(1, 0, 0, 44)
Header.BackgroundColor3 = Color3.fromRGB(20, 34, 57)
Header.BorderSizePixel = 0
Header.ZIndex = 11
Header.Parent = Window
Instance.new("UICorner", Header).CornerRadius = UDim.new(0, 12)
registerMenuTransparencyTarget(Header, 0)

local Title = Instance.new("TextLabel")
Title.BackgroundTransparency = 1
Title.Position = UDim2.fromOffset(16, 0)
Title.Size = UDim2.new(1, -150, 1, 0)
Title.Font = Enum.Font.GothamBold
Title.Text = "DARKMINK MEGA CONTROL PANEL"
Title.TextColor3 = Color3.fromRGB(100, 175, 255)
Title.TextSize = 17
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.ZIndex = 12
Title.Parent = Header

local function shellButton(text, x, color)
	local b = Instance.new("TextButton")
	b.Size = UDim2.fromOffset(32, 28)
	b.Position = UDim2.new(1, x, 0, 8)
	b.BackgroundColor3 = color
	b.Text = text
	b.TextColor3 = Color3.new(1, 1, 1)
	b.Font = Enum.Font.GothamBold
	b.TextSize = 17
	b.BorderSizePixel = 0
	b.ZIndex = 13
	b.Parent = Header
	Instance.new("UICorner", b).CornerRadius = UDim.new(0, 5)
	return b
end
local MinButton = shellButton("—", -112, Color3.fromRGB(45, 70, 105))
local MaxButton = shellButton("□", -74, Color3.fromRGB(45, 70, 105))
local CloseButton = shellButton("X", -36, Color3.fromRGB(155, 48, 58))

local Sidebar = Instance.new("Frame")
Sidebar.Position = UDim2.fromOffset(0, 44)
Sidebar.Size = UDim2.new(0, 155, 1, -44)
Sidebar.BackgroundColor3 = Color3.fromRGB(15, 27, 45)
Sidebar.BorderSizePixel = 0
Sidebar.ZIndex = 11
Sidebar.Parent = Window
registerMenuTransparencyTarget(Sidebar, 0)

local SideLayout = Instance.new("UIListLayout")
SideLayout.Padding = UDim.new(0, 6)
SideLayout.SortOrder = Enum.SortOrder.LayoutOrder
SideLayout.Parent = Sidebar

local SidePadding = Instance.new("UIPadding")
SidePadding.PaddingTop = UDim.new(0, 10)
SidePadding.PaddingLeft = UDim.new(0, 10)
SidePadding.PaddingRight = UDim.new(0, 10)
SidePadding.Parent = Sidebar

local Content = Instance.new("Frame")
Content.Position = UDim2.fromOffset(155, 44)
Content.Size = UDim2.new(1, -155, 1, -44)
Content.BackgroundColor3 = Color3.fromRGB(9, 16, 28)
Content.BorderSizePixel = 0
Content.ClipsDescendants = true
Content.ZIndex = 11
Content.Parent = Window
registerMenuTransparencyTarget(Content, 0)

local function makePage(name)
	local page = Instance.new("Frame")
	page.Name = name
	page.Size = UDim2.fromScale(1, 1)
	page.BackgroundTransparency = 1
	page.Visible = false
	page.ClipsDescendants = true
	page.ZIndex = 12
	page.Parent = Content
	return page
end

local PageCharacter = makePage("CHARACTER")
local PageLocation = makePage("LOCATION")
local PageFPS = makePage("FIX_LAG")
local PageServer = makePage("SERVER")
local PageSettings = makePage("SETTINGS")
local PageQuickKey = makePage("QUICK_KEY")
local PagePlayer = makePage("PLAYER")
local PageAutoClick = makePage("AUTO_CLICK")
local PageZoom = makePage("ZOOM")

local pages = {
	{"CHARACTER", PageCharacter},
	{"LOCATION", PageLocation},
	{"FIX LAG", PageFPS},
	{"SERVER", PageServer},
	{"SETTING", PageSettings},
	{"QUICK KEY", PageQuickKey},
	{"PLAYER", PagePlayer},
	{"AUTO CLICK", PageAutoClick},
	{"ZOOM", PageZoom},
}

local tabButtons = {}
local activePage = nil
local function selectPage(page)
	activePage = page
	for _, entry in ipairs(pages) do
		entry[2].Visible = entry[2] == page
	end
	for _, entry in ipairs(pages) do
		local b = tabButtons[entry[2]]
		if b then
			b.BackgroundColor3 = entry[2] == page and Color3.fromRGB(30, 105, 190) or Color3.fromRGB(25, 43, 67)
			b.TextColor3 = entry[2] == page and Color3.new(1, 1, 1) or Color3.fromRGB(185, 202, 225)
		end
	end
end

for index, entry in ipairs(pages) do
	local b = Instance.new("TextButton")
	b.Name = entry[1] .. "Tab"
	b.Size = UDim2.new(1, 0, 0, 36)
	b.BackgroundColor3 = Color3.fromRGB(25, 43, 67)
	b.Text = entry[1]
	b.TextColor3 = Color3.fromRGB(185, 202, 225)
	b.Font = Enum.Font.GothamBold
	b.TextSize = 12
	b.BorderSizePixel = 0
	b.LayoutOrder = index
	b.ZIndex = 12
	b.Parent = Sidebar
	Instance.new("UICorner", b).CornerRadius = UDim.new(0, 7)
	tabButtons[entry[2]] = b
	b.MouseButton1Click:Connect(function() selectPage(entry[2]) end)
end

local minimized = false
local maximized = false
local normalSize = Window.Size
local normalPosition = Window.Position
MinButton.MouseButton1Click:Connect(function()
	minimized = not minimized
	Sidebar.Visible = not minimized
	Content.Visible = not minimized
	Window.Size = minimized and UDim2.fromOffset(560, 44) or normalSize
	MinButton.Text = minimized and "+" or "—"
end)
MaxButton.MouseButton1Click:Connect(function()
	if minimized then
		minimized = false
		Sidebar.Visible = true
		Content.Visible = true
		MinButton.Text = "—"
	end
	maximized = not maximized
	if maximized then
		normalSize = Window.Size
		normalPosition = Window.Position
		Window.Size = UDim2.new(0.96, 0, 0.92, 0)
		Window.Position = UDim2.new(0.02, 0, 0.04, 0)
	else
		Window.Size = normalSize
		Window.Position = normalPosition
	end
end)
CloseButton.MouseButton1Click:Connect(function()
	MasterGui.Enabled = false
end)
UserInputService.InputBegan:Connect(function(input, processed)
	if not processed and input.KeyCode == Enum.KeyCode.RightShift then
		MasterGui.Enabled = not MasterGui.Enabled
	end
end)

do
	local dragging, dragStart, startPosition = false, nil, nil
	Header.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			dragStart = input.Position
			startPosition = Window.Position
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then dragging = false end
			end)
		end
	end)
	UserInputService.InputChanged:Connect(function(input)
		if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
			local delta = input.Position - dragStart
			Window.Position = UDim2.new(startPosition.X.Scale, startPosition.X.Offset + delta.X, startPosition.Y.Scale, startPosition.Y.Offset + delta.Y)
		end
	end)
end

--==============================================================
-- SHARED FEATURE CONTROLLERS
--==============================================================
local Actions = {}
local FeatureStates = {
	WALK_SPEED = false,
	JUMP_POWER = false,
	FLY = false,
	INFINITY_JUMP = false,
	INVISIBILITY = false,
	NO_CLIP = false,
	HOTKEY_CLICK_TP = true,
	CHANGE_PLAYER_TP = false,
	START_STOP = false,
	FPS_BOOST = false,
	WHITE_SCREEN = false,
	AUTO_CLICK = false,
	RESPAM_IN_DIE_PLACE = false,
	RESPAM_IN_CHOOSE_PLACE = false,
	ZOOM_CAMERA = false,
}
local onFeatureStateChangedCallbacks = {}

local function notifyFeatureState(id, state)
	FeatureStates[id] = state
	for _, fn in ipairs(onFeatureStateChangedCallbacks) do
		pcall(fn, id, state)
	end
end

local function registerFeatureListener(fn)
	table.insert(onFeatureStateChangedCallbacks, fn)
end

local function createSliderSettingCard(parent, layoutOrder, titleText, descText, minVal, maxVal, initialVal, onChanged)
	local card = Instance.new("Frame")
	card.Size = UDim2.new(1, -12, 0, 152)
	card.BackgroundColor3 = Color3.fromRGB(18, 30, 49)
	card.BorderSizePixel = 0
	card.LayoutOrder = layoutOrder
	card.Parent = parent
	Instance.new("UICorner", card).CornerRadius = UDim.new(0, 9)
	registerMenuTransparencyTarget(card, 0)

	local heading = Instance.new("TextLabel")
	heading.BackgroundTransparency = 1
	heading.Position = UDim2.fromOffset(14, 8)
	heading.Size = UDim2.new(1, -28, 0, 24)
	heading.Font = Enum.Font.GothamBold
	heading.Text = titleText
	heading.TextColor3 = Color3.fromRGB(100, 175, 255)
	heading.TextSize = 15
	heading.TextXAlignment = Enum.TextXAlignment.Left
	heading.Parent = card

	local description = Instance.new("TextLabel")
	description.BackgroundTransparency = 1
	description.Position = UDim2.fromOffset(14, 32)
	description.Size = UDim2.new(1, -28, 0, 18)
	description.Font = Enum.Font.Gotham
	description.Text = descText
	description.TextColor3 = Color3.fromRGB(185, 202, 225)
	description.TextSize = 11
	description.TextXAlignment = Enum.TextXAlignment.Left
	description.Parent = card

	local valueBox = Instance.new("TextBox")
	valueBox.Position = UDim2.fromOffset(14, 58)
	valueBox.Size = UDim2.fromOffset(92, 30)
	valueBox.BackgroundColor3 = Color3.fromRGB(38, 52, 73)
	valueBox.BorderSizePixel = 0
	valueBox.Font = Enum.Font.GothamBold
	valueBox.Text = tostring(initialVal)
	valueBox.TextColor3 = Color3.new(1, 1, 1)
	valueBox.TextSize = 14
	valueBox.ClearTextOnFocus = false
	valueBox.Parent = card
	Instance.new("UICorner", valueBox).CornerRadius = UDim.new(0, 5)

	local percent = Instance.new("TextLabel")
	percent.BackgroundTransparency = 1
	percent.Position = UDim2.fromOffset(110, 58)
	percent.Size = UDim2.fromOffset(32, 30)
	percent.Font = Enum.Font.GothamBold
	percent.Text = "%"
	percent.TextColor3 = Color3.fromRGB(210, 220, 240)
	percent.TextSize = 14
	percent.Parent = card

	local track = Instance.new("Frame")
	track.Position = UDim2.new(0, 14, 0, 110)
	track.Size = UDim2.new(1, -28, 0, 8)
	track.BackgroundColor3 = Color3.fromRGB(48, 62, 83)
	track.BorderSizePixel = 0
	track.Active = true
	track.Parent = card
	Instance.new("UICorner", track).CornerRadius = UDim.new(1, 0)

	local span = math.max(maxVal - minVal, 1)
	local initAlpha = math.clamp((initialVal - minVal) / span, 0, 1)

	local fill = Instance.new("Frame")
	fill.Size = UDim2.new(initAlpha, 0, 1, 0)
	fill.BackgroundColor3 = Color3.fromRGB(45, 145, 235)
	fill.BorderSizePixel = 0
	fill.Parent = track
	Instance.new("UICorner", fill).CornerRadius = UDim.new(1, 0)

	local knob = Instance.new("Frame")
	knob.AnchorPoint = Vector2.new(0.5, 0.5)
	knob.Position = UDim2.new(initAlpha, 0, 0.5, 0)
	knob.Size = UDim2.fromOffset(18, 18)
	knob.BackgroundColor3 = Color3.fromRGB(235, 243, 255)
	knob.BorderSizePixel = 0
	knob.ZIndex = 3
	knob.Parent = track
	Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)

	local currentVal = initialVal
	local function setVal(v, silent)
		currentVal = math.clamp(math.floor((tonumber(v) or initialVal) + 0.5), minVal, maxVal)
		valueBox.Text = tostring(currentVal)
		local alpha = (currentVal - minVal) / span
		fill.Size = UDim2.new(alpha, 0, 1, 0)
		knob.Position = UDim2.new(alpha, 0, 0.5, 0)
		if not silent and onChanged then
			onChanged(currentVal)
		end
	end

	local draggingSlider = false
	local dragLeft, dragWidth = 0, 1
	local function updateFromPointer(x)
		local alpha = math.clamp((x - dragLeft) / math.max(dragWidth, 1), 0, 1)
		setVal(minVal + alpha * span, false)
	end

	track.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragLeft = track.AbsolutePosition.X
			dragWidth = math.max(track.AbsoluteSize.X, 1)
			draggingSlider = true
			updateFromPointer(input.Position.X)
		end
	end)

	UserInputService.InputChanged:Connect(function(input)
		if draggingSlider and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
			updateFromPointer(input.Position.X)
		end
	end)

	UserInputService.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			draggingSlider = false
		end
	end)

	valueBox.FocusLost:Connect(function()
		local n = tonumber(valueBox.Text)
		if n then
			setVal(n, false)
		else
			valueBox.Text = tostring(currentVal)
		end
	end)

	setVal(initialVal, true)
	return setVal
end

--================ SETTINGS PAGE ================
local QuickKeyScaleInstance = nil
local setQuickKeyScaleExternal = nil

do
	local scroll = Instance.new("ScrollingFrame")
	scroll.Size = UDim2.fromScale(1, 1)
	scroll.BackgroundTransparency = 1
	scroll.BorderSizePixel = 0
	scroll.ScrollBarThickness = 5
	scroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
	scroll.CanvasSize = UDim2.new()
	scroll.Parent = PageSettings

	local pad = Instance.new("UIPadding", scroll)
	pad.PaddingTop = UDim.new(0, 12)
	pad.PaddingBottom = UDim.new(0, 16)
	pad.PaddingLeft = UDim.new(0, 12)
	pad.PaddingRight = UDim.new(0, 8)

	local listLayout = Instance.new("UIListLayout", scroll)
	listLayout.Padding = UDim.new(0, 12)
	listLayout.SortOrder = Enum.SortOrder.LayoutOrder

	createSliderSettingCard(
		scroll,
		1,
		"MENU SIZE",
		"Drag the slider or enter a value from 1% to 200%.",
		1,
		200,
		Config.menuScale,
		function(val)
			Config.menuScale = val
			MasterScale.Scale = val / 100
			saveConfig()
		end
	)

	setQuickKeyScaleExternal = createSliderSettingCard(
		scroll,
		2,
		"QUICK KEY SIZE",
		"Independent size for floating QUICK KEY bar (25% to 250%).",
		25,
		250,
		Config.quickKeyScale,
		function(val)
			Config.quickKeyScale = val
			if QuickKeyScaleInstance then
				QuickKeyScaleInstance.Scale = val / 100
			end
			saveConfig()
		end
	)

	setTransparentMenuExternal = createSliderSettingCard(
		scroll,
		3,
		"TRANSPARENT MENU",
		"Adjust menu transparency/opacity from 0% to 100% (100% = max opacity).",
		0,
		100,
		Config.transparentMenuPercent,
		function(val)
			applyTransparentMenuPercent(val, false)
		end
	)

	applyTransparentMenuPercent(Config.transparentMenuPercent, true)
end

--================ CHARACTER CONTROLLER ================
local setSpeedUI, setJumpUI, setFlyUI, setInfJumpUI, setInvisibleUI, setNoClipUI, setClickTPUI

do
	local UIS = UserInputService
	local Mouse = LocalPlayer:GetMouse()

	local Character, Humanoid, Root
	local SpeedEnabled = false
	local JumpEnabled = false
	local InfJumpEnabled = false
	local InvisibleEnabled = false
	local NoClipEnabled = false
	local FlyEnabled = false
	local ClickTPEnabled = true

	-- TP Mode: "HOTKEY" or "DOUBLE_CLICK"
	local tpMode = Config.tpMode or "HOTKEY"
	local tpModifierKey = Enum.KeyCode[Config.tpModifierKey] or Enum.KeyCode.LeftControl
	local listeningForTPKey = false
	local tpDropdownOpen = false

	-- Double Click tracking (within 10x10 pixel box -> max |dx| <= 5 and |dy| <= 5)
	local lastClickTime = 0
	local lastClickPos = nil
	local DOUBLE_CLICK_MAX_INTERVAL = 0.35
	local DOUBLE_CLICK_BOX_HALF = 5 -- 10x10 pixel box

	local OriginalCanCollide = {}
	local NoClipCharacter = nil
	local NoClipDescendantConnection = nil

	local SpeedValue = Config.speedValue
	local JumpValue = Config.jumpValue
	local FlySpeedValue = Config.flySpeedValue

	local FlyVelocity, FlyGyro, FlyConnection
	local OriginalLTM = {}

	local function getShortKeyLabel(keyCode)
		if keyCode == Enum.KeyCode.LeftControl or keyCode == Enum.KeyCode.RightControl then
			return "CTRL"
		elseif keyCode == Enum.KeyCode.LeftShift or keyCode == Enum.KeyCode.RightShift then
			return "SHIFT"
		elseif keyCode == Enum.KeyCode.LeftAlt or keyCode == Enum.KeyCode.RightAlt then
			return "ALT"
		end
		return string.upper(keyCode.Name)
	end

	local function isModifierPressed(keyCode)
		if keyCode == Enum.KeyCode.LeftControl or keyCode == Enum.KeyCode.RightControl then
			return UIS:IsKeyDown(Enum.KeyCode.LeftControl) or UIS:IsKeyDown(Enum.KeyCode.RightControl)
		elseif keyCode == Enum.KeyCode.LeftShift or keyCode == Enum.KeyCode.RightShift then
			return UIS:IsKeyDown(Enum.KeyCode.LeftShift) or UIS:IsKeyDown(Enum.KeyCode.RightShift)
		elseif keyCode == Enum.KeyCode.LeftAlt or keyCode == Enum.KeyCode.RightAlt then
			return UIS:IsKeyDown(Enum.KeyCode.LeftAlt) or UIS:IsKeyDown(Enum.KeyCode.RightAlt)
		end
		return UIS:IsKeyDown(keyCode)
	end

	local function getCharacter()
		Character = LocalPlayer.Character
		if not Character then return end
		Humanoid = Character:FindFirstChildOfClass("Humanoid")
		Root = Character:FindFirstChild("HumanoidRootPart")
	end

	local function restoreNoClip()
		for part, originalValue in pairs(OriginalCanCollide) do
			if part and part.Parent then
				part.CanCollide = originalValue
			end
		end
		table.clear(OriginalCanCollide)
	end

	local function applyNoClipPart(part)
		if NoClipEnabled and part and part:IsA("BasePart") then
			if OriginalCanCollide[part] == nil then
				OriginalCanCollide[part] = part.CanCollide
			end
			part.CanCollide = false
		end
	end

	local function bindNoClipCharacter(character)
		if NoClipDescendantConnection then
			NoClipDescendantConnection:Disconnect()
			NoClipDescendantConnection = nil
		end
		restoreNoClip()
		NoClipCharacter = character
		if not character or not NoClipEnabled then return end
		for _, descendant in ipairs(character:GetDescendants()) do
			applyNoClipPart(descendant)
		end
		NoClipDescendantConnection = character.DescendantAdded:Connect(applyNoClipPart)
	end

	local function setNoClip(enabled)
		NoClipEnabled = enabled
		getCharacter()
		if enabled then
			bindNoClipCharacter(Character)
			if Character then
				for _, descendant in ipairs(Character:GetDescendants()) do
					applyNoClipPart(descendant)
				end
			end
		else
			if NoClipDescendantConnection then
				NoClipDescendantConnection:Disconnect()
				NoClipDescendantConnection = nil
			end
			NoClipCharacter = nil
			restoreNoClip()
		end
		if setNoClipUI then setNoClipUI(NoClipEnabled) end
		notifyFeatureState("NO_CLIP", NoClipEnabled)
	end

	local function refreshNoClip()
		if not NoClipEnabled then return end
		getCharacter()
		if not Character then return end
		if NoClipCharacter ~= Character then
			bindNoClipCharacter(Character)
		end
		for _, descendant in ipairs(Character:GetDescendants()) do
			if descendant:IsA("BasePart") and descendant.CanCollide then
				applyNoClipPart(descendant)
			elseif descendant:IsA("BasePart") and OriginalCanCollide[descendant] == nil then
				OriginalCanCollide[descendant] = false
			end
		end
	end

	local function restoreInvisible()
		for object, value in pairs(OriginalLTM) do
			if object and object.Parent then
				object.LocalTransparencyModifier = value
			end
		end
		table.clear(OriginalLTM)
	end

	local function setInvisible(enabled)
		InvisibleEnabled = enabled
		getCharacter()
		if not Character then
			if setInvisibleUI then setInvisibleUI(InvisibleEnabled) end
			notifyFeatureState("INVISIBILITY", InvisibleEnabled)
			return
		end
		if enabled then
			table.clear(OriginalLTM)
			for _, object in ipairs(Character:GetDescendants()) do
				if object:IsA("BasePart") then
					OriginalLTM[object] = object.LocalTransparencyModifier
					object.LocalTransparencyModifier = 1
				end
			end
		else
			restoreInvisible()
		end
		if setInvisibleUI then setInvisibleUI(InvisibleEnabled) end
		notifyFeatureState("INVISIBILITY", InvisibleEnabled)
	end

	local function applySpeed()
		if Humanoid and SpeedEnabled then
			Humanoid.WalkSpeed = SpeedValue
		end
	end

	local function applyJump()
		if not Humanoid or not JumpEnabled then return end
		if Humanoid.UseJumpPower then
			Humanoid.JumpPower = JumpValue
		else
			Humanoid.JumpHeight = math.clamp(JumpValue / 2, 1, 250)
		end
	end

	local function stopFly()
		FlyEnabled = false
		if FlyConnection then
			FlyConnection:Disconnect()
			FlyConnection = nil
		end
		if FlyVelocity then
			FlyVelocity:Destroy()
			FlyVelocity = nil
		end
		if FlyGyro then
			FlyGyro:Destroy()
			FlyGyro = nil
		end
		getCharacter()
		if Humanoid then
			Humanoid:ChangeState(Enum.HumanoidStateType.GettingUp)
		end
		if setFlyUI then setFlyUI(false) end
		notifyFeatureState("FLY", false)
	end

	local function startFly()
		getCharacter()
		if not Root or not Humanoid or Humanoid.Health <= 0 then
			return false
		end
		stopFly()
		getCharacter()
		if not Root or not Humanoid then
			return false
		end
		FlyEnabled = true

		FlyVelocity = Instance.new("BodyVelocity")
		FlyVelocity.Name = "CharacterFlyVelocity"
		FlyVelocity.MaxForce = Vector3.new(1e9, 1e9, 1e9)
		FlyVelocity.P = 1e5
		FlyVelocity.Velocity = Vector3.zero
		FlyVelocity.Parent = Root

		FlyGyro = Instance.new("BodyGyro")
		FlyGyro.Name = "CharacterFlyGyro"
		FlyGyro.MaxTorque = Vector3.new(1e9, 1e9, 1e9)
		FlyGyro.P = 1e5
		FlyGyro.CFrame = Root.CFrame
		FlyGyro.Parent = Root

		Humanoid:ChangeState(Enum.HumanoidStateType.Physics)

		FlyConnection = RunService.RenderStepped:Connect(function()
			if not FlyEnabled or not Root or not Root.Parent or not Humanoid or Humanoid.Health <= 0 then
				stopFly()
				return
			end
			local camera = workspace.CurrentCamera
			if not camera then return end

			local move = Vector3.zero
			local forward = camera.CFrame.LookVector
			local right = camera.CFrame.RightVector

			if UIS:IsKeyDown(Enum.KeyCode.W) then move += forward end
			if UIS:IsKeyDown(Enum.KeyCode.S) then move -= forward end
			if UIS:IsKeyDown(Enum.KeyCode.D) then move += right end
			if UIS:IsKeyDown(Enum.KeyCode.A) then move -= right end
			if UIS:IsKeyDown(Enum.KeyCode.Space) then move += Vector3.yAxis end
			if UIS:IsKeyDown(Enum.KeyCode.LeftControl) or UIS:IsKeyDown(Enum.KeyCode.RightControl) then
				move -= Vector3.yAxis
			end

			if move.Magnitude > 0 then
				move = move.Unit
			end

			FlyVelocity.Velocity = move * FlySpeedValue
			FlyGyro.CFrame = camera.CFrame
		end)

		if setFlyUI then setFlyUI(true) end
		notifyFeatureState("FLY", true)
		return true
	end

	Actions.setWalkSpeed = function(forceState)
		if type(forceState) == "boolean" then
			SpeedEnabled = forceState
		else
			SpeedEnabled = not SpeedEnabled
		end
		getCharacter()
		if SpeedEnabled then
			applySpeed()
		elseif Humanoid then
			Humanoid.WalkSpeed = 16
		end
		if setSpeedUI then setSpeedUI(SpeedEnabled) end
		notifyFeatureState("WALK_SPEED", SpeedEnabled)
	end

	Actions.setJumpPower = function(forceState)
		if type(forceState) == "boolean" then
			JumpEnabled = forceState
		else
			JumpEnabled = not JumpEnabled
		end
		getCharacter()
		if JumpEnabled then
			applyJump()
		elseif Humanoid then
			Humanoid.JumpPower = 50
			Humanoid.JumpHeight = 7.2
		end
		if setJumpUI then setJumpUI(JumpEnabled) end
		notifyFeatureState("JUMP_POWER", JumpEnabled)
	end

	Actions.setFly = function(forceState)
		local target = (type(forceState) == "boolean") and forceState or (not FlyEnabled)
		if target then
			startFly()
		else
			stopFly()
		end
	end

	Actions.setInfJump = function(forceState)
		if type(forceState) == "boolean" then
			InfJumpEnabled = forceState
		else
			InfJumpEnabled = not InfJumpEnabled
		end
		if setInfJumpUI then setInfJumpUI(InfJumpEnabled) end
		notifyFeatureState("INFINITY_JUMP", InfJumpEnabled)
	end

	Actions.setInvisible = function(forceState)
		local target = (type(forceState) == "boolean") and forceState or (not InvisibleEnabled)
		setInvisible(target)
	end

	Actions.setNoClip = function(forceState)
		local target = (type(forceState) == "boolean") and forceState or (not NoClipEnabled)
		setNoClip(target)
	end

	Actions.setCtrlClickTP = function(forceState)
		if type(forceState) == "boolean" then
			ClickTPEnabled = forceState
		else
			ClickTPEnabled = not ClickTPEnabled
		end
		if setClickTPUI then setClickTPUI() end
		notifyFeatureState("HOTKEY_CLICK_TP", ClickTPEnabled)
	end

	LocalPlayer.CharacterAdded:Connect(function()
		task.wait(1)
		getCharacter()
		if SpeedEnabled then applySpeed() end
		if JumpEnabled then applyJump() end
		if InvisibleEnabled then setInvisible(true) end
		if NoClipEnabled then setNoClip(true) end
		if FlyEnabled then
			task.wait(0.2)
			startFly()
		end
	end)

	getCharacter()

	local Main = Instance.new("Frame")
	Main.Size = UDim2.fromOffset(345, 505)
	Main.Position = UDim2.fromOffset(12, 12)
	Main.BackgroundColor3 = Color3.fromRGB(22, 25, 34)
	Main.BorderSizePixel = 0
	Main.Parent = PageCharacter
	Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 10)
	local Outline = Instance.new("UIStroke", Main)
	Outline.Color = Color3.fromRGB(65, 130, 255)
	Outline.Thickness = 1.5
	registerMenuTransparencyTarget(Main, 0)

	local Top = Instance.new("Frame", Main)
	Top.Size = UDim2.new(1, 0, 0, 40)
	Top.BackgroundColor3 = Color3.fromRGB(35, 45, 65)
	Top.BorderSizePixel = 0
	Instance.new("UICorner", Top).CornerRadius = UDim.new(0, 10)

	local topTitle = Instance.new("TextLabel", Top)
	topTitle.Size = UDim2.new(1, -24, 1, 0)
	topTitle.Position = UDim2.fromOffset(12, 0)
	topTitle.BackgroundTransparency = 1
	topTitle.Text = "PLAYER CONTROL PRO"
	topTitle.TextColor3 = Color3.new(1, 1, 1)
	topTitle.Font = Enum.Font.GothamBold
	topTitle.TextSize = 14
	topTitle.TextXAlignment = Enum.TextXAlignment.Left

	local Content = Instance.new("Frame", Main)
	Content.Position = UDim2.fromOffset(12, 48)
	Content.Size = UDim2.new(1, -24, 1, -56)
	Content.BackgroundTransparency = 1

	local function label(text, y)
		local lbl = Instance.new("TextLabel", Content)
		lbl.Position = UDim2.fromOffset(0, y)
		lbl.Size = UDim2.new(1, 0, 0, 18)
		lbl.BackgroundTransparency = 1
		lbl.Text = text
		lbl.TextColor3 = Color3.fromRGB(210, 220, 240)
		lbl.Font = Enum.Font.Gotham
		lbl.TextSize = 11
		lbl.TextXAlignment = Enum.TextXAlignment.Left
		return lbl
	end

	local function input(name, value, y)
		local box = Instance.new("TextBox", Content)
		box.Name = name
		box.Position = UDim2.fromOffset(0, y)
		box.Size = UDim2.new(1, 0, 0, 26)
		box.BackgroundColor3 = Color3.fromRGB(38, 44, 58)
		box.Text = tostring(value)
		box.TextColor3 = Color3.new(1, 1, 1)
		box.Font = Enum.Font.Gotham
		box.TextSize = 13
		box.ClearTextOnFocus = false
		Instance.new("UICorner", box).CornerRadius = UDim.new(0, 5)
		return box
	end

	local function toggle(name, text, y)
		local b = Instance.new("TextButton", Content)
		b.Name = name
		b.Position = UDim2.fromOffset(0, y)
		b.Size = UDim2.new(1, 0, 0, 27)
		b.BackgroundColor3 = Color3.fromRGB(48, 58, 78)
		b.Text = text
		b.TextColor3 = Color3.new(1, 1, 1)
		b.Font = Enum.Font.GothamBold
		b.TextSize = 12
		Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
		return b
	end

	label("WALK SPEED (1 - 1000)", 0)
	local SpeedInput = input("SpeedInput", SpeedValue, 17)
	local SpeedButton = toggle("SpeedButton", "SPEED: OFF", 47)

	label("JUMP POWER (1 - 500)", 79)
	local JumpInput = input("JumpInput", JumpValue, 96)
	local JumpButton = toggle("JumpButton", "JUMP: OFF", 126)

	label("FLY SPEED (1 - 1000 STUDS/S)", 158)
	local FlyInput = input("FlyInput", FlySpeedValue, 175)
	local FlyButton = toggle("FlyButton", "FLY: OFF", 205)

	local InfJumpButton = toggle("InfJumpButton", "INFINITY JUMP: OFF", 238)
	local InvisibleButton = toggle("InvisibleButton", "INVISIBILITY: OFF", 270)
	local NoClipButton = toggle("NoClipButton", "NO CLIP: OFF", 302)

	--==============================================================
	-- HOTKEY + CLICK TO TP / DOUBLE CLICK TO TP ROW + DROPDOWN
	--==============================================================
	local TPRow = Instance.new("Frame", Content)
	TPRow.Name = "ClickTPRow"
	TPRow.Position = UDim2.fromOffset(0, 334)
	TPRow.Size = UDim2.new(1, 0, 0, 30)
	TPRow.BackgroundTransparency = 1

	local TPMainBtn = Instance.new("TextButton", TPRow)
	TPMainBtn.Name = "TPMainBtn"
	TPMainBtn.Position = UDim2.fromOffset(0, 0)
	TPMainBtn.Size = UDim2.new(0.62, -4, 1, 0)
	TPMainBtn.BackgroundColor3 = Color3.fromRGB(25, 135, 85)
	TPMainBtn.Text = "CTRL + CLICK TO TP: ON"
	TPMainBtn.TextColor3 = Color3.new(1, 1, 1)
	TPMainBtn.Font = Enum.Font.GothamBold
	TPMainBtn.TextSize = 11
	Instance.new("UICorner", TPMainBtn).CornerRadius = UDim.new(0, 6)

	local TPKeyBindBtn = Instance.new("TextButton", TPRow)
	TPKeyBindBtn.Name = "TPKeyBindBtn"
	TPKeyBindBtn.Position = UDim2.new(0.62, 0, 0, 0)
	TPKeyBindBtn.Size = UDim2.new(0.25, -4, 1, 0)
	TPKeyBindBtn.BackgroundColor3 = Color3.fromRGB(36, 62, 100)
	TPKeyBindBtn.Text = "[CTRL]"
	TPKeyBindBtn.TextColor3 = Color3.fromRGB(130, 205, 255)
	TPKeyBindBtn.Font = Enum.Font.GothamBold
	TPKeyBindBtn.TextSize = 11
	Instance.new("UICorner", TPKeyBindBtn).CornerRadius = UDim.new(0, 6)

	local TPDropdownArrowBtn = Instance.new("TextButton", TPRow)
	TPDropdownArrowBtn.Name = "TPDropdownArrowBtn"
	TPDropdownArrowBtn.Position = UDim2.new(0.87, 0, 0, 0)
	TPDropdownArrowBtn.Size = UDim2.new(0.13, 0, 1, 0)
	TPDropdownArrowBtn.BackgroundColor3 = Color3.fromRGB(45, 78, 125)
	TPDropdownArrowBtn.Text = "▼"
	TPDropdownArrowBtn.TextColor3 = Color3.new(1, 1, 1)
	TPDropdownArrowBtn.Font = Enum.Font.GothamBold
	TPDropdownArrowBtn.TextSize = 12
	Instance.new("UICorner", TPDropdownArrowBtn).CornerRadius = UDim.new(0, 6)

	local TPDropdownMenu = Instance.new("Frame", Content)
	TPDropdownMenu.Name = "TPDropdownMenu"
	TPDropdownMenu.Position = UDim2.fromOffset(0, 366)
	TPDropdownMenu.Size = UDim2.new(1, 0, 0, 58)
	TPDropdownMenu.BackgroundColor3 = Color3.fromRGB(16, 26, 44)
	TPDropdownMenu.BorderSizePixel = 0
	TPDropdownMenu.Visible = false
	TPDropdownMenu.ZIndex = 25
	Instance.new("UICorner", TPDropdownMenu).CornerRadius = UDim.new(0, 6)
	local ddStroke = Instance.new("UIStroke", TPDropdownMenu)
	ddStroke.Color = Color3.fromRGB(70, 155, 245)
	ddStroke.Thickness = 1.2

	local OptHotkeyMode = Instance.new("TextButton", TPDropdownMenu)
	OptHotkeyMode.Position = UDim2.fromOffset(4, 4)
	OptHotkeyMode.Size = UDim2.new(1, -8, 0, 23)
	OptHotkeyMode.BackgroundColor3 = Color3.fromRGB(32, 95, 175)
	OptHotkeyMode.Text = "HOTKEY + CLICK TO TP"
	OptHotkeyMode.TextColor3 = Color3.new(1, 1, 1)
	OptHotkeyMode.Font = Enum.Font.GothamBold
	OptHotkeyMode.TextSize = 11
	OptHotkeyMode.ZIndex = 26
	Instance.new("UICorner", OptHotkeyMode).CornerRadius = UDim.new(0, 5)

	local OptDoubleClickMode = Instance.new("TextButton", TPDropdownMenu)
	OptDoubleClickMode.Position = UDim2.fromOffset(4, 31)
	OptDoubleClickMode.Size = UDim2.new(1, -8, 0, 23)
	OptDoubleClickMode.BackgroundColor3 = Color3.fromRGB(35, 48, 72)
	OptDoubleClickMode.Text = "DOUBLE CLICK TO TP (10x10)"
	OptDoubleClickMode.TextColor3 = Color3.new(1, 1, 1)
	OptDoubleClickMode.Font = Enum.Font.GothamBold
	OptDoubleClickMode.TextSize = 11
	OptDoubleClickMode.ZIndex = 26
	Instance.new("UICorner", OptDoubleClickMode).CornerRadius = UDim.new(0, 5)

	local TPInfo = Instance.new("TextLabel", Content)
	TPInfo.Position = UDim2.fromOffset(0, 370)
	TPInfo.Size = UDim2.new(1, 0, 0, 48)
	TPInfo.BackgroundTransparency = 1
	TPInfo.Text = "CTRL + CLICK: TELEPORT\nWASD + SPACE / CTRL: FLY"
	TPInfo.TextColor3 = Color3.fromRGB(170, 185, 210)
	TPInfo.Font = Enum.Font.Gotham
	TPInfo.TextSize = 11

	local function setButtonState(btn, enabled, name)
		btn.Text = name .. (enabled and ": ON" or ": OFF")
		btn.BackgroundColor3 = enabled and Color3.fromRGB(25, 135, 85) or Color3.fromRGB(48, 58, 78)
	end

	setClickTPUI = function()
		local keyShort = getShortKeyLabel(tpModifierKey)
		if tpMode == "HOTKEY" then
			TPMainBtn.Size = UDim2.new(0.62, -4, 1, 0)
			TPKeyBindBtn.Visible = true
			TPMainBtn.Text = keyShort .. "+CLICK TO TP: " .. (ClickTPEnabled and "ON" or "OFF")
			if listeningForTPKey then
				TPKeyBindBtn.Text = "..."
				TPKeyBindBtn.BackgroundColor3 = Color3.fromRGB(205, 135, 30)
			else
				TPKeyBindBtn.Text = "[" .. keyShort .. "]"
				TPKeyBindBtn.BackgroundColor3 = Color3.fromRGB(36, 62, 100)
			end
			TPInfo.Text = keyShort .. " + CLICK: TELEPORT (Click [" .. keyShort .. "] to change key)\nWASD + SPACE / CTRL: FLY"
			OptHotkeyMode.BackgroundColor3 = Color3.fromRGB(32, 95, 175)
			OptDoubleClickMode.BackgroundColor3 = Color3.fromRGB(35, 48, 72)
		else
			TPKeyBindBtn.Visible = false
			TPMainBtn.Size = UDim2.new(0.87, -4, 1, 0)
			TPMainBtn.Text = "DOUBLE CLICK TO TP: " .. (ClickTPEnabled and "ON" or "OFF")
			TPInfo.Text = "DOUBLE CLICK (in 10x10 box): TELEPORT\nWASD + SPACE / CTRL: FLY"
			OptHotkeyMode.BackgroundColor3 = Color3.fromRGB(35, 48, 72)
			OptDoubleClickMode.BackgroundColor3 = Color3.fromRGB(32, 95, 175)
		end

		TPMainBtn.BackgroundColor3 = ClickTPEnabled and Color3.fromRGB(25, 135, 85) or Color3.fromRGB(48, 58, 78)
		TPDropdownArrowBtn.Text = tpDropdownOpen and "▲" or "▼"
	end

	setSpeedUI = function(s) setButtonState(SpeedButton, s, "SPEED") end
	setJumpUI = function(s) setButtonState(JumpButton, s, "JUMP") end
	setFlyUI = function(s) setButtonState(FlyButton, s, "FLY") end
	setInfJumpUI = function(s) setButtonState(InfJumpButton, s, "INFINITY JUMP") end
	setInvisibleUI = function(s) setButtonState(InvisibleButton, s, "INVISIBILITY") end
	setNoClipUI = function(s) setButtonState(NoClipButton, s, "NO CLIP") end

	SpeedInput.FocusLost:Connect(function()
		local n = tonumber(SpeedInput.Text)
		if n then
			SpeedValue = math.clamp(n, 1, 1000)
			Config.speedValue = SpeedValue
			saveConfig()
		end
		SpeedInput.Text = tostring(SpeedValue)
	end)

	JumpInput.FocusLost:Connect(function()
		local n = tonumber(JumpInput.Text)
		if n then
			JumpValue = math.clamp(n, 1, 500)
			Config.jumpValue = JumpValue
			saveConfig()
		end
		JumpInput.Text = tostring(JumpValue)
	end)

	FlyInput.FocusLost:Connect(function()
		local n = tonumber(FlyInput.Text)
		if n then
			FlySpeedValue = math.clamp(n, 1, 1000)
			Config.flySpeedValue = FlySpeedValue
			saveConfig()
		end
		FlyInput.Text = tostring(FlySpeedValue)
	end)

	SpeedButton.MouseButton1Click:Connect(function()
		local n = tonumber(SpeedInput.Text)
		if n then
			SpeedValue = math.clamp(n, 1, 1000)
			Config.speedValue = SpeedValue
			saveConfig()
		end
		Actions.setWalkSpeed()
	end)

	JumpButton.MouseButton1Click:Connect(function()
		local n = tonumber(JumpInput.Text)
		if n then
			JumpValue = math.clamp(n, 1, 500)
			Config.jumpValue = JumpValue
			saveConfig()
		end
		Actions.setJumpPower()
	end)

	FlyButton.MouseButton1Click:Connect(function()
		local n = tonumber(FlyInput.Text)
		if n then
			FlySpeedValue = math.clamp(n, 1, 1000)
			FlyInput.Text = tostring(FlySpeedValue)
			Config.flySpeedValue = FlySpeedValue
			saveConfig()
		end
		Actions.setFly()
	end)

	InfJumpButton.MouseButton1Click:Connect(function() Actions.setInfJump() end)
	InvisibleButton.MouseButton1Click:Connect(function() Actions.setInvisible() end)
	NoClipButton.MouseButton1Click:Connect(function() Actions.setNoClip() end)

	TPMainBtn.MouseButton1Click:Connect(function()
		Actions.setCtrlClickTP()
	end)

	TPKeyBindBtn.MouseButton1Click:Connect(function()
		listeningForTPKey = not listeningForTPKey
		setClickTPUI()
	end)

	TPDropdownArrowBtn.MouseButton1Click:Connect(function()
		tpDropdownOpen = not tpDropdownOpen
		TPDropdownMenu.Visible = tpDropdownOpen
		setClickTPUI()
	end)

	OptHotkeyMode.MouseButton1Click:Connect(function()
		tpMode = "HOTKEY"
		Config.tpMode = tpMode
		tpDropdownOpen = false
		TPDropdownMenu.Visible = false
		lastClickTime = 0
		lastClickPos = nil
		saveConfig()
		setClickTPUI()
	end)

	OptDoubleClickMode.MouseButton1Click:Connect(function()
		tpMode = "DOUBLE_CLICK"
		Config.tpMode = tpMode
		listeningForTPKey = false
		tpDropdownOpen = false
		TPDropdownMenu.Visible = false
		lastClickTime = 0
		lastClickPos = nil
		saveConfig()
		setClickTPUI()
	end)

	UIS.JumpRequest:Connect(function()
		if InfJumpEnabled then
			getCharacter()
			if Humanoid then
				Humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
			end
		end
	end)

	local function executeTeleportAtMouse()
		getCharacter()
		if Root and Mouse.Hit then
			Root.CFrame = CFrame.new(Mouse.Hit.Position + Vector3.new(0, 4, 0))
			if NoClipEnabled then
				refreshNoClip()
			end
		end
	end

	UIS.InputBegan:Connect(function(input, processed)
		if listeningForTPKey then
			if input.UserInputType == Enum.UserInputType.Keyboard and input.KeyCode ~= Enum.KeyCode.Unknown then
				tpModifierKey = input.KeyCode
				Config.tpModifierKey = input.KeyCode.Name
				listeningForTPKey = false
				saveConfig()
				setClickTPUI()
			end
			return
		end

		if processed or not ClickTPEnabled then return end

		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			-- Tránh kích hoạt TP khi bấm vào bất kỳ GUI nào
			local guisAtPos = PlayerGui:GetGuiObjectsAtPosition(input.Position.X, input.Position.Y)
			for _, g in ipairs(guisAtPos) do
				if g:IsDescendantOf(MasterGui)
					or g.Name == "DarkminkQuickKeyBarGui"
					or g.Name == "DarkminkAutoClickOverlayGui" then
					return
				end
			end

			if tpMode == "HOTKEY" then
				if isModifierPressed(tpModifierKey) then
					executeTeleportAtMouse()
				end
			elseif tpMode == "DOUBLE_CLICK" then
				local now = tick()
				local curPos = Vector2.new(input.Position.X, input.Position.Y)
				if lastClickPos and (now - lastClickTime) <= DOUBLE_CLICK_MAX_INTERVAL then
					local dx = math.abs(curPos.X - lastClickPos.X)
					local dy = math.abs(curPos.Y - lastClickPos.Y)
					-- Kiểm tra hai lần click nằm trong ô vuông 10x10 pixel (|dx| <= 5 và |dy| <= 5)
					if dx <= DOUBLE_CLICK_BOX_HALF and dy <= DOUBLE_CLICK_BOX_HALF then
						lastClickTime = 0
						lastClickPos = nil
						executeTeleportAtMouse()
						return
					end
				end
				lastClickTime = now
				lastClickPos = curPos
			end
		end
	end)

	RunService.Heartbeat:Connect(function()
		if not Character or not Humanoid or not Root then
			getCharacter()
		end
		if SpeedEnabled then applySpeed() end
		if JumpEnabled then applyJump() end
		if NoClipEnabled then refreshNoClip() end
	end)

	setClickTPUI()
end

--================ LOCATION MANAGER PRO ================
do
	local player = LocalPlayer
	local locations = {}
	local autoTP = false
	local repeatTP = false
	local tpDelay = 0.4
	local autoToken = 0

	local main = Instance.new("Frame")
	main.Size = UDim2.fromOffset(370, 480)
	main.Position = UDim2.fromOffset(12, 12)
	main.BackgroundColor3 = Color3.fromRGB(13, 20, 35)
	main.BorderSizePixel = 0
	main.Parent = PageLocation
	Instance.new("UICorner", main).CornerRadius = UDim.new(0, 10)
	registerMenuTransparencyTarget(main, 0)

	local function makeButton(parent, text, color, size, position)
		local b = Instance.new("TextButton")
		b.Size = size
		b.Position = position
		b.BackgroundColor3 = color
		b.Text = text
		b.TextColor3 = Color3.new(1, 1, 1)
		b.Font = Enum.Font.GothamBold
		b.TextSize = 12
		b.BorderSizePixel = 0
		b.AutoButtonColor = true
		b.Parent = parent
		Instance.new("UICorner", b).CornerRadius = UDim.new(0, 5)
		return b
	end

	local title = Instance.new("TextLabel")
	title.Size = UDim2.new(1, -24, 0, 45)
	title.Position = UDim2.fromOffset(12, 0)
	title.BackgroundTransparency = 1
	title.Text = "LOCATION MANAGER PRO"
	title.TextColor3 = Color3.fromRGB(80, 170, 255)
	title.Font = Enum.Font.GothamBold
	title.TextSize = 16
	title.TextXAlignment = Enum.TextXAlignment.Left
	title.Parent = main

	local list = Instance.new("ScrollingFrame")
	list.Position = UDim2.fromOffset(10, 55)
	list.Size = UDim2.new(1, -20, 1, -245)
	list.BackgroundTransparency = 1
	list.BorderSizePixel = 0
	list.ScrollBarThickness = 5
	list.AutomaticCanvasSize = Enum.AutomaticSize.Y
	list.CanvasSize = UDim2.new()
	list.Parent = main

	local layout = Instance.new("UIListLayout")
	layout.Padding = UDim.new(0, 8)
	layout.Parent = list

	local status = Instance.new("TextLabel")
	status.Size = UDim2.new(1, -20, 0, 22)
	status.Position = UDim2.new(0, 10, 1, -188)
	status.BackgroundTransparency = 1
	status.Text = "STATUS: IDLE"
	status.TextColor3 = Color3.fromRGB(170, 190, 210)
	status.Font = Enum.Font.GothamBold
	status.TextSize = 11
	status.TextXAlignment = Enum.TextXAlignment.Left
	status.Parent = main

	local autoButton = makeButton(main, "AUTO TP: OFF", Color3.fromRGB(20, 110, 65), UDim2.new(0.48, -5, 0, 35), UDim2.new(0, 10, 1, -160))
	local repeatButton = makeButton(main, "REPEAT: OFF", Color3.fromRGB(75, 75, 95), UDim2.new(0.48, -5, 0, 35), UDim2.new(0.52, 0, 1, -160))
	local stopButton = makeButton(main, "STOP AUTO TP", Color3.fromRGB(160, 45, 45), UDim2.new(1, -20, 0, 30), UDim2.new(0, 10, 1, -120))
	local saveFile = makeButton(main, "SAVE FILE", Color3.fromRGB(25, 105, 170), UDim2.new(0.48, -5, 0, 32), UDim2.new(0, 10, 1, -82))
	local openFile = makeButton(main, "OPEN FILE", Color3.fromRGB(25, 135, 90), UDim2.new(0.48, -5, 0, 32), UDim2.new(0.52, 0, 1, -82))
	local save = makeButton(main, "+ SAVE CURRENT LOCATION", Color3.fromRGB(20, 90, 165), UDim2.new(1, -20, 0, 35), UDim2.new(0, 10, 1, -45))

	local function stopAuto()
		autoTP = false
		autoToken += 1
		autoButton.Text = "AUTO TP: OFF"
		autoButton.BackgroundColor3 = Color3.fromRGB(20, 110, 65)
		status.Text = "STATUS: STOPPED"
	end

	local function startAuto()
		if #locations == 0 then
			status.Text = "STATUS: NO LOCATIONS"
			return
		end
		if autoTP then return end
		autoTP = true
		autoToken += 1
		local myToken = autoToken
		autoButton.Text = "AUTO TP: ON"
		autoButton.BackgroundColor3 = Color3.fromRGB(20, 160, 85)
		status.Text = "STATUS: STARTING..."

		task.spawn(function()
			while autoTP and autoToken == myToken do
				local total = #locations
				if total == 0 then
					stopAuto()
					break
				end
				for i = 1, total do
					if not autoTP or autoToken ~= myToken then break end
					local loc = locations[i]
					if loc then
						local character = player.Character
						local humanoid = character and character:FindFirstChildOfClass("Humanoid")
						if character and humanoid and humanoid.Health > 0 then
							character:PivotTo(CFrame.new(loc.position + Vector3.new(0, 3, 0)))
							status.Text = "STATUS: LOCATION " .. i .. " / " .. total
						else
							status.Text = "STATUS: CHARACTER NOT READY"
						end
					end
					task.wait(tpDelay)
				end
				if not repeatTP then
					stopAuto()
					break
				end
				task.wait(0.01)
			end
		end)
	end

	autoButton.MouseButton1Click:Connect(function()
		if autoTP then stopAuto() else startAuto() end
	end)

	repeatButton.MouseButton1Click:Connect(function()
		repeatTP = not repeatTP
		repeatButton.Text = repeatTP and "REPEAT: ON" or "REPEAT: OFF"
		repeatButton.BackgroundColor3 = repeatTP and Color3.fromRGB(20, 130, 85) or Color3.fromRGB(75, 75, 95)
	end)

	stopButton.MouseButton1Click:Connect(function() stopAuto() end)

	local function refresh()
		for _, child in ipairs(list:GetChildren()) do
			if child:IsA("Frame") then child:Destroy() end
		end
		for index, loc in ipairs(locations) do
			local card = Instance.new("Frame")
			card.Size = UDim2.new(1, -8, 0, 110)
			card.BackgroundColor3 = Color3.fromRGB(24, 38, 61)
			card.BorderSizePixel = 0
			card.Parent = list
			Instance.new("UICorner", card).CornerRadius = UDim.new(0, 7)

			local name = Instance.new("TextBox")
			name.Size = UDim2.new(1, -15, 0, 25)
			name.Position = UDim2.fromOffset(8, 5)
			name.BackgroundTransparency = 1
			name.Text = "LOCATION " .. index .. " - " .. loc.name
			name.TextColor3 = Color3.new(1, 1, 1)
			name.Font = Enum.Font.GothamBold
			name.TextSize = 13
			name.TextXAlignment = Enum.TextXAlignment.Left
			name.ClearTextOnFocus = false
			name.Parent = card

			name.FocusLost:Connect(function()
				local newName = name.Text:gsub("^LOCATION %d+ %- ", ""):gsub("^%s*(.-)%s*$", "%1")
				if newName ~= "" then loc.name = newName end
				refresh()
			end)

			local distance = Instance.new("TextLabel")
			distance.Size = UDim2.new(1, -15, 0, 22)
			distance.Position = UDim2.fromOffset(8, 32)
			distance.BackgroundTransparency = 1
			distance.TextColor3 = Color3.fromRGB(255, 190, 55)
			distance.TextXAlignment = Enum.TextXAlignment.Left
			distance.Font = Enum.Font.Gotham
			distance.TextSize = 12
			distance.Text = "Distance: -- studs"
			distance.Parent = card

			local tp = makeButton(card, "TP", Color3.fromRGB(20, 120, 65), UDim2.new(0.47, -5, 0, 30), UDim2.new(0, 7, 1, -35))
			local delete = makeButton(card, "DELETE", Color3.fromRGB(155, 35, 40), UDim2.new(0.47, -5, 0, 30), UDim2.new(0.53, 0, 1, -35))

			tp.MouseButton1Click:Connect(function()
				local character = player.Character
				local humanoid = character and character:FindFirstChildOfClass("Humanoid")
				if not character or not humanoid or humanoid.Health <= 0 then return end
				character:PivotTo(CFrame.new(loc.position + Vector3.new(0, 3, 0)))
			end)

			delete.MouseButton1Click:Connect(function()
				if autoTP then stopAuto() end
				table.remove(locations, index)
				refresh()
			end)

			task.spawn(function()
				while card.Parent do
					task.wait(0.25)
					local character = player.Character
					local root = character and character:FindFirstChild("HumanoidRootPart")
					if root then
						distance.Text = "Distance: " .. math.floor((root.Position - loc.position).Magnitude) .. " studs"
					end
				end
			end)
		end
	end

	save.MouseButton1Click:Connect(function()
		local character = player.Character
		local root = character and character:FindFirstChild("HumanoidRootPart")
		if not root then return end
		table.insert(locations, { name = "New Location", position = root.Position })
		refresh()
		status.Text = "STATUS: SAVED LOCATION " .. #locations
	end)

	local fileFrame = Instance.new("Frame")
	fileFrame.Size = UDim2.fromOffset(330, 340)
	fileFrame.Position = UDim2.new(0.5, -165, 0.5, -170)
	fileFrame.BackgroundColor3 = Color3.fromRGB(15, 25, 42)
	fileFrame.BorderSizePixel = 0
	fileFrame.Visible = false
	fileFrame.ZIndex = 20
	fileFrame.Parent = PageLocation
	Instance.new("UICorner", fileFrame).CornerRadius = UDim.new(0, 10)
	registerMenuTransparencyTarget(fileFrame, 0)

	local fileTitle = Instance.new("TextLabel")
	fileTitle.Size = UDim2.new(1, -20, 0, 35)
	fileTitle.Position = UDim2.fromOffset(10, 5)
	fileTitle.BackgroundTransparency = 1
	fileTitle.Text = "LOCATION FILE MANAGER"
	fileTitle.TextColor3 = Color3.fromRGB(80, 170, 255)
	fileTitle.Font = Enum.Font.GothamBold
	fileTitle.TextSize = 13
	fileTitle.TextWrapped = true
	fileTitle.ZIndex = 21
	fileTitle.Parent = fileFrame

	local fileBox = Instance.new("TextBox")
	fileBox.Size = UDim2.new(1, -20, 1, -132)
	fileBox.Position = UDim2.fromOffset(10, 45)
	fileBox.BackgroundColor3 = Color3.fromRGB(25, 38, 58)
	fileBox.TextColor3 = Color3.new(1, 1, 1)
	fileBox.PlaceholderText = "Paste TXT contents here..."
	fileBox.PlaceholderColor3 = Color3.fromRGB(150, 160, 175)
	fileBox.Text = ""
	fileBox.TextSize = 12
	fileBox.Font = Enum.Font.Code
	fileBox.TextXAlignment = Enum.TextXAlignment.Left
	fileBox.TextYAlignment = Enum.TextYAlignment.Top
	fileBox.TextWrapped = false
	fileBox.MultiLine = true
	fileBox.ClearTextOnFocus = false
	fileBox.ZIndex = 21
	fileBox.Parent = fileFrame
	Instance.new("UICorner", fileBox).CornerRadius = UDim.new(0, 5)

	local selectAllButton = makeButton(fileFrame, "SELECT ALL", Color3.fromRGB(20, 110, 170), UDim2.new(0.48, -5, 0, 32), UDim2.new(0, 10, 1, -74))
	selectAllButton.ZIndex = 22
	local copyButton = makeButton(fileFrame, "COPY", Color3.fromRGB(35, 130, 195), UDim2.new(0.48, -5, 0, 32), UDim2.new(0.52, 0, 1, -74))
	copyButton.ZIndex = 22

	local pasteButton = makeButton(fileFrame, "PASTE", Color3.fromRGB(45, 115, 185), UDim2.new(0.48, -5, 0, 32), UDim2.new(0, 10, 1, -74))
	pasteButton.ZIndex = 22
	local importButton = makeButton(fileFrame, "IMPORT", Color3.fromRGB(20, 130, 75), UDim2.new(0.48, -5, 0, 32), UDim2.new(0.52, 0, 1, -74))
	importButton.ZIndex = 22

	local cancelButton = makeButton(fileFrame, "CLOSE", Color3.fromRGB(145, 40, 45), UDim2.new(1, -20, 0, 26), UDim2.new(0, 10, 1, -34))
	cancelButton.ZIndex = 22

	local function selectAllInBox()
		fileBox:CaptureFocus()
		task.defer(function()
			fileBox.SelectionStart = 1
			fileBox.CursorPosition = #fileBox.Text + 1
		end)
	end

	saveFile.MouseButton1Click:Connect(function()
		local data = { version = 1, locations = {} }
		for _, loc in ipairs(locations) do
			table.insert(data.locations, { name = loc.name, x = loc.position.X, y = loc.position.Y, z = loc.position.Z })
		end
		fileBox.Text = HttpService:JSONEncode(data)
		fileTitle.Text = "EXPORT - SELECT ALL / COPY"
		selectAllButton.Visible = true
		copyButton.Visible = true
		pasteButton.Visible = false
		importButton.Visible = false
		fileFrame.Visible = true
	end)

	openFile.MouseButton1Click:Connect(function()
		fileBox.Text = ""
		fileTitle.Text = "IMPORT - PASTE CONTENTS & CLICK IMPORT"
		selectAllButton.Visible = false
		copyButton.Visible = false
		pasteButton.Visible = true
		importButton.Visible = true
		fileFrame.Visible = true
		fileBox:CaptureFocus()
	end)

	selectAllButton.MouseButton1Click:Connect(function()
		selectAllInBox()
		fileTitle.Text = "ALL TEXT SELECTED - PRESS CTRL+C OR COPY"
	end)

	copyButton.MouseButton1Click:Connect(function()
		selectAllInBox()
		local copiedViaExecutor = false
		if typeof(setclipboard) == "function" then
			copiedViaExecutor = pcall(setclipboard, fileBox.Text)
		end
		if copiedViaExecutor then
			fileTitle.Text = "COPIED TO CLIPBOARD!"
		else
			fileTitle.Text = "SELECTED ALL - PRESS CTRL+C TO COPY"
		end
	end)

	pasteButton.MouseButton1Click:Connect(function()
		local pastedText = nil
		if typeof(getclipboard) == "function" then
			local ok, clip = pcall(getclipboard)
			if ok and type(clip) == "string" and #clip > 0 then
				pastedText = clip
			end
		end
		if pastedText then
			fileBox.Text = pastedText
			fileTitle.Text = "PASTED - CLICK IMPORT TO LOAD"
		else
			fileBox:CaptureFocus()
			fileTitle.Text = "PRESS CTRL+V IN BOX, THEN CLICK IMPORT"
		end
	end)

	importButton.MouseButton1Click:Connect(function()
		local success, data = pcall(function() return HttpService:JSONDecode(fileBox.Text) end)
		if not success or type(data) ~= "table" or type(data.locations) ~= "table" or #data.locations > 500 then
			fileTitle.Text = "INVALID FILE!"
			return
		end
		local imported = {}
		for _, loc in ipairs(data.locations) do
			if type(loc) == "table" and type(loc.name) == "string" and #loc.name <= 100
				and type(loc.x) == "number" and type(loc.y) == "number" and type(loc.z) == "number"
				and loc.x == loc.x and loc.y == loc.y and loc.z == loc.z
				and math.abs(loc.x) < 10000000 and math.abs(loc.y) < 10000000 and math.abs(loc.z) < 10000000 then
				table.insert(imported, { name = loc.name, position = Vector3.new(loc.x, loc.y, loc.z) })
			end
		end
		if #imported == 0 then
			fileTitle.Text = "NO VALID LOCATIONS!"
			return
		end
		if autoTP then stopAuto() end
		locations = imported
		refresh()
		status.Text = "STATUS: IMPORTED " .. #locations .. " LOCATIONS"
		fileTitle.Text = "IMPORT SUCCESSFUL!"
		task.wait(0.5)
		fileFrame.Visible = false
	end)

	cancelButton.MouseButton1Click:Connect(function() fileFrame.Visible = false end)
	refresh()
end

--================ FIX LAG / FPS OPTIMIZER ================
do
	local State = { FPS = false, WHITE = false }
	local Saved = {}
	local OriginalZoom = nil
	local GREY = Color3.fromRGB(125, 125, 125)

	local function Save(obj, property)
		if not Saved[obj] then Saved[obj] = {} end
		if Saved[obj][property] ~= nil then return end
		local ok, val = pcall(function() return obj[property] end)
		if ok then Saved[obj][property] = { value = val } end
	end

	local function Change(obj, property, value)
		Save(obj, property)
		pcall(function() obj[property] = value end)
	end

	local function Restore()
		for obj, properties in pairs(Saved) do
			if obj then
				for property, stored in pairs(properties) do
					pcall(function() obj[property] = stored.value end)
				end
			end
		end
		Saved = {}
		if OriginalZoom ~= nil then
			pcall(function() LocalPlayer.CameraMaxZoomDistance = OriginalZoom end)
			OriginalZoom = nil
		end
	end

	local function GetPlayerCharacterFromObject(obj)
		for _, targetPlayer in ipairs(Players:GetPlayers()) do
			local character = targetPlayer.Character
			if character and (obj == character or obj:IsDescendantOf(character)) then
				return character
			end
		end
		return nil
	end

	local function IsInsideAccessory(obj, character)
		local current = obj
		while current and current ~= character do
			if current:IsA("Accessory") then return true end
			current = current.Parent
		end
		return false
	end

	local function DisableEffect(obj)
		if obj:IsA("PostEffect") or obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Beam")
			or obj:IsA("Fire") or obj:IsA("Smoke") or obj:IsA("Sparkles") or obj:IsA("Highlight")
			or obj:IsA("PointLight") or obj:IsA("SpotLight") or obj:IsA("SurfaceLight") or obj:IsA("Clouds") then
			Change(obj, "Enabled", false)
		end
	end

	local function HideCharacterAppearance(obj, character)
		if obj:IsA("BasePart") and IsInsideAccessory(obj, character) then
			Change(obj, "LocalTransparencyModifier", 1)
		end
		if obj:IsA("Shirt") then
			Change(obj, "ShirtTemplate", "")
		elseif obj:IsA("Pants") then
			Change(obj, "PantsTemplate", "")
		elseif obj:IsA("ShirtGraphic") then
			Change(obj, "Graphic", "")
		end
		if (obj:IsA("Decal") or obj:IsA("Texture")) and obj:IsDescendantOf(character) then
			Change(obj, "Transparency", 1)
		end
		if obj:IsA("BodyColors") then
			for _, prop in ipairs({ "HeadColor3", "TorsoColor3", "LeftArmColor3", "RightArmColor3", "LeftLegColor3", "RightLegColor3" }) do
				Change(obj, prop, GREY)
			end
		end
		if obj:IsA("SurfaceAppearance") then
			Change(obj, "Color", GREY)
			Change(obj, "ColorMap", "")
			Change(obj, "MetalnessMap", "")
			Change(obj, "NormalMap", "")
			Change(obj, "RoughnessMap", "")
		end
	end

	local function FlattenBlock(obj)
		if obj:IsA("BasePart") then
			Change(obj, "Color", GREY)
			Change(obj, "Material", Enum.Material.SmoothPlastic)
			Change(obj, "Reflectance", 0)
			Change(obj, "CastShadow", false)
			if obj:IsA("MeshPart") then
				Change(obj, "RenderFidelity", Enum.RenderFidelity.Performance)
			end
		elseif obj:IsA("Decal") or obj:IsA("Texture") then
			Change(obj, "Transparency", 1)
		elseif obj:IsA("SurfaceAppearance") then
			Change(obj, "Color", GREY)
			Change(obj, "ColorMap", "")
			Change(obj, "MetalnessMap", "")
			Change(obj, "NormalMap", "")
			Change(obj, "RoughnessMap", "")
		end
	end

	local function OptimizeObject(obj)
		if not State.FPS or not obj then return end
		DisableEffect(obj)
		FlattenBlock(obj)
		local character = GetPlayerCharacterFromObject(obj)
		if character then
			HideCharacterAppearance(obj, character)
		end
	end

	local function OptimizeCharacter(character)
		if not State.FPS or not character then return end
		for _, obj in ipairs(character:GetDescendants()) do
			DisableEffect(obj)
			FlattenBlock(obj)
			HideCharacterAppearance(obj, character)
		end
	end

	local function ApplyFPS()
		Change(Lighting, "GlobalShadows", false)
		pcall(function() Change(workspace.Terrain, "Decoration", false) end)
		for _, obj in ipairs(Lighting:GetDescendants()) do OptimizeObject(obj) end
		for _, obj in ipairs(workspace:GetDescendants()) do OptimizeObject(obj) end
		for _, targetPlayer in ipairs(Players:GetPlayers()) do
			if targetPlayer.Character then OptimizeCharacter(targetPlayer.Character) end
		end
		if OriginalZoom == nil then
			OriginalZoom = LocalPlayer.CameraMaxZoomDistance
		end
		pcall(function()
			LocalPlayer.CameraMaxZoomDistance = math.min(OriginalZoom * 10, 10000)
		end)
	end

	local White = Instance.new("Frame")
	White.Name = "WhiteScreen"
	White.Size = UDim2.fromScale(1, 1)
	White.Position = UDim2.fromScale(0, 0)
	White.BackgroundColor3 = Color3.new(1, 1, 1)
	White.BorderSizePixel = 0
	White.Visible = false
	White.Active = false
	White.ZIndex = 1
	White.Parent = MasterGui

	local Main = Instance.new("Frame")
	Main.Name = "Main"
	Main.Size = UDim2.fromOffset(300, 220)
	Main.Position = UDim2.fromOffset(12, 12)
	Main.BackgroundColor3 = Color3.fromRGB(23, 26, 33)
	Main.BorderSizePixel = 0
	Main.Parent = PageFPS
	Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 12)
	local stroke = Instance.new("UIStroke", Main)
	stroke.Color = Color3.fromRGB(80, 145, 220)
	stroke.Thickness = 2
	registerMenuTransparencyTarget(Main, 0)

	local Header = Instance.new("TextLabel")
	Header.Size = UDim2.new(1, 0, 0, 40)
	Header.BackgroundColor3 = Color3.fromRGB(42, 52, 68)
	Header.Text = "  MEGAFIXLAGV6"
	Header.TextColor3 = Color3.new(1, 1, 1)
	Header.Font = Enum.Font.GothamBold
	Header.TextSize = 13
	Header.TextXAlignment = Enum.TextXAlignment.Left
	Header.Parent = Main
	Instance.new("UICorner", Header).CornerRadius = UDim.new(0, 10)

	local ContentContainer = Instance.new("Frame")
	ContentContainer.Size = UDim2.new(1, 0, 1, -40)
	ContentContainer.Position = UDim2.fromOffset(0, 40)
	ContentContainer.BackgroundTransparency = 1
	ContentContainer.Parent = Main

	local function CreateButton(name, y)
		local b = Instance.new("TextButton")
		b.Name = name
		b.Size = UDim2.new(1, -24, 0, 43)
		b.Position = UDim2.fromOffset(12, y)
		b.BackgroundColor3 = Color3.fromRGB(53, 59, 70)
		b.TextColor3 = Color3.new(1, 1, 1)
		b.Text = name .. " : OFF"
		b.Font = Enum.Font.GothamBold
		b.TextSize = 13
		b.Parent = ContentContainer
		Instance.new("UICorner", b).CornerRadius = UDim.new(0, 8)
		return b
	end

	local FPSButton = CreateButton("FPS BOOST + HIDE AVATARS", 15)
	local WhiteButton = CreateButton("WHITE SCREEN", 68)

	local Info = Instance.new("TextLabel")
	Info.Size = UDim2.new(1, -24, 0, 25)
	Info.Position = UDim2.fromOffset(12, 125)
	Info.BackgroundTransparency = 1
	Info.Text = "Hides accessories, clothing and face locally"
	Info.TextColor3 = Color3.fromRGB(175, 190, 210)
	Info.Font = Enum.Font.Gotham
	Info.TextSize = 10
	Info.TextWrapped = true
	Info.Parent = ContentContainer

	local function UpdateButton(button, name, enabled)
		button.Text = name .. (enabled and " : ON" or " : OFF")
		button.BackgroundColor3 = enabled and Color3.fromRGB(25, 135, 85) or Color3.fromRGB(53, 59, 70)
	end

	Actions.setFPSBoost = function(forceState)
		local target = (type(forceState) == "boolean") and forceState or (not State.FPS)
		State.FPS = target
		if State.FPS then ApplyFPS() else Restore() end
		UpdateButton(FPSButton, "FPS BOOST + HIDE AVATARS", State.FPS)
		notifyFeatureState("FPS_BOOST", State.FPS)
	end

	Actions.setWhiteScreen = function(forceState)
		local target = (type(forceState) == "boolean") and forceState or (not State.WHITE)
		State.WHITE = target
		White.Visible = State.WHITE
		UpdateButton(WhiteButton, "WHITE SCREEN", State.WHITE)
		notifyFeatureState("WHITE_SCREEN", State.WHITE)
	end

	FPSButton.MouseButton1Click:Connect(function()
		Actions.setFPSBoost()
	end)

	WhiteButton.MouseButton1Click:Connect(function()
		Actions.setWhiteScreen()
	end)

	workspace.DescendantAdded:Connect(function(obj)
		task.defer(function()
			if State.FPS then OptimizeObject(obj) end
		end)
	end)

	Lighting.DescendantAdded:Connect(function(obj)
		task.defer(function()
			if State.FPS then OptimizeObject(obj) end
		end)
	end)

	local function ConnectPlayer(targetPlayer)
		targetPlayer.CharacterAdded:Connect(function(character)
			task.wait(0.5)
			if State.FPS then OptimizeCharacter(character) end
		end)
		if targetPlayer.Character and State.FPS then
			task.defer(function() OptimizeCharacter(targetPlayer.Character) end)
		end
	end

	for _, targetPlayer in ipairs(Players:GetPlayers()) do ConnectPlayer(targetPlayer) end
	Players.PlayerAdded:Connect(ConnectPlayer)
end

--================ SERVER MANAGER ================
do
	local PlaceId = game.PlaceId
	local CurrentJobId = game.JobId

	local main = Instance.new("Frame")
	main.Size = UDim2.fromOffset(285, 185)
	main.Position = UDim2.fromOffset(12, 12)
	main.BackgroundColor3 = Color3.fromRGB(23, 25, 34)
	main.BorderSizePixel = 0
	main.Parent = PageServer
	Instance.new("UICorner", main).CornerRadius = UDim.new(0, 10)
	local outline = Instance.new("UIStroke", main)
	outline.Color = Color3.fromRGB(75, 95, 125)
	outline.Thickness = 1.5
	registerMenuTransparencyTarget(main, 0)

	local header = Instance.new("Frame")
	header.Size = UDim2.new(1, 0, 0, 38)
	header.BackgroundColor3 = Color3.fromRGB(38, 43, 57)
	header.BorderSizePixel = 0
	header.Parent = main
	Instance.new("UICorner", header).CornerRadius = UDim.new(0, 10)

	local title = Instance.new("TextLabel")
	title.Size = UDim2.new(1, -24, 1, 0)
	title.Position = UDim2.fromOffset(12, 0)
	title.BackgroundTransparency = 1
	title.Text = "SERVER MANAGER"
	title.TextColor3 = Color3.new(1, 1, 1)
	title.Font = Enum.Font.GothamBold
	title.TextSize = 14
	title.TextXAlignment = Enum.TextXAlignment.Left
	title.Parent = header

	local content = Instance.new("Frame")
	content.Position = UDim2.fromOffset(12, 48)
	content.Size = UDim2.new(1, -24, 1, -58)
	content.BackgroundTransparency = 1
	content.Parent = main

	local function createButton(text, y, color)
		local b = Instance.new("TextButton")
		b.Size = UDim2.new(1, 0, 0, 43)
		b.Position = UDim2.fromOffset(0, y)
		b.BackgroundColor3 = color
		b.Text = text
		b.TextColor3 = Color3.new(1, 1, 1)
		b.Font = Enum.Font.GothamBold
		b.TextSize = 13
		b.Parent = content
		Instance.new("UICorner", b).CornerRadius = UDim.new(0, 7)
		return b
	end

	local rejoinButton = createButton("REJOIN  |  SAME SERVER", 0, Color3.fromRGB(45, 105, 185))
	local hopButton = createButton("HOP  |  NEW SERVER", 52, Color3.fromRGB(35, 145, 100))

	local status = Instance.new("TextLabel")
	status.Size = UDim2.new(1, 0, 0, 25)
	status.Position = UDim2.fromOffset(0, 105)
	status.BackgroundTransparency = 1
	status.Text = "STATUS: READY"
	status.TextColor3 = Color3.fromRGB(190, 195, 205)
	status.Font = Enum.Font.Gotham
	status.TextSize = 11
	status.Parent = content

	local busy = false
	local function setStatus(message)
		if status and status.Parent then status.Text = "STATUS: " .. message end
	end
	local function setBusy(value)
		busy = value
		rejoinButton.Active = not value
		hopButton.Active = not value
		rejoinButton.AutoButtonColor = not value
		hopButton.AutoButtonColor = not value
	end

	rejoinButton.MouseButton1Click:Connect(function()
		if busy then return end
		setBusy(true)
		setStatus("REJOINING...")
		local ok, err = pcall(function()
			TeleportService:TeleportToPlaceInstance(PlaceId, CurrentJobId, LocalPlayer)
		end)
		if not ok then
			setStatus("REJOIN FAILED")
			warn("[REJOIN ERROR]", err)
			setBusy(false)
		end
	end)

	local function getServers()
		local cursor = ""
		local servers = {}
		for _ = 1, 5 do
			local url = "https://games.roblox.com/v1/games/" .. PlaceId .. "/servers/Public?sortOrder=Asc&limit=100"
			if cursor ~= "" then
				url = url .. "&cursor=" .. HttpService:UrlEncode(cursor)
			end
			local ok, result = pcall(function() return game:HttpGet(url) end)
			if not ok then error("Không thể truy cập danh sách server") end
			local response = HttpService:JSONDecode(result)
			for _, server in ipairs(response.data or {}) do
				if server.id and server.id ~= CurrentJobId and server.playing < server.maxPlayers then
					table.insert(servers, server)
				end
			end
			cursor = response.nextPageCursor or ""
			if cursor == "" then break end
		end
		return servers
	end

	hopButton.MouseButton1Click:Connect(function()
		if busy then return end
		setBusy(true)
		setStatus("SEARCHING PUBLIC SERVERS...")
		task.spawn(function()
			local ok, result = pcall(getServers)
			if not ok then
				setStatus("SERVER SEARCH FAILED")
				setBusy(false)
				return
			end
			if #result == 0 then
				setStatus("NO OTHER SERVER FOUND")
				setBusy(false)
				return
			end
			local selected = result[math.random(1, #result)]
			setStatus("JOINING NEW SERVER...")
			local tpOk, tpErr = pcall(function()
				TeleportService:TeleportToPlaceInstance(PlaceId, selected.id, LocalPlayer)
			end)
			if not tpOk then
				setStatus("HOP FAILED")
				warn("[TELEPORT ERROR]", tpErr)
				setBusy(false)
			end
		end)
	end)
end

--================ PLAYER MANAGER (AUTO ESP + ESP ALL + DYNAMIC HOTKEYS) ================
local updatePlayerHotkeyHeaderText = nil

do
	local Target = nil
	local Following = false
	local Distance = Config.followDistance
	local SelectedPlayers = {}
	local CurrentIndex = 1

	local ESPEnabled = Config.espSystemEnabled
	local ESPAllEnabled = Config.espAllEnabled
	local ESPTargets = {}
	local ESPObjects = {}
	local Cards = {}

	local main = Instance.new("Frame")
	main.Size = UDim2.fromOffset(370, 490)
	main.Position = UDim2.fromOffset(12, 12)
	main.BackgroundColor3 = Color3.fromRGB(12, 19, 33)
	main.BorderSizePixel = 0
	main.Parent = PagePlayer
	Instance.new("UICorner", main).CornerRadius = UDim.new(0, 10)
	registerMenuTransparencyTarget(main, 0)

	local function button(parent, text, color, size, pos)
		local b = Instance.new("TextButton")
		b.Size = size
		b.Position = pos
		b.BackgroundColor3 = color
		b.Text = text
		b.TextColor3 = Color3.new(1, 1, 1)
		b.Font = Enum.Font.GothamBold
		b.TextSize = 12
		b.Parent = parent
		Instance.new("UICorner", b).CornerRadius = UDim.new(0, 5)
		return b
	end

	local title = Instance.new("TextLabel")
	title.Size = UDim2.new(1, -24, 0, 36)
	title.Position = UDim2.fromOffset(12, 2)
	title.BackgroundTransparency = 1
	title.Text = "PLAYER MANAGER"
	title.TextColor3 = Color3.fromRGB(65, 160, 255)
	title.Font = Enum.Font.GothamBold
	title.TextSize = 17
	title.TextXAlignment = Enum.TextXAlignment.Left
	title.Parent = main

	local count = Instance.new("TextLabel")
	count.Position = UDim2.fromOffset(12, 38)
	count.Size = UDim2.new(1, -24, 0, 28)
	count.BackgroundTransparency = 1
	count.TextColor3 = Color3.fromRGB(180, 195, 215)
	count.Font = Enum.Font.GothamBold
	count.TextXAlignment = Enum.TextXAlignment.Left
	count.TextWrapped = true
	count.TextSize = 11
	count.Parent = main

	local list = Instance.new("ScrollingFrame")
	list.Name = "PlayerListScroll"
	list.Position = UDim2.fromOffset(10, 70)
	list.Size = UDim2.new(1, -20, 1, -242)
	list.BackgroundTransparency = 1
	list.BorderSizePixel = 0
	list.ScrollBarThickness = 6
	list.ScrollBarImageColor3 = Color3.fromRGB(80, 140, 220)
	list.AutomaticCanvasSize = Enum.AutomaticSize.Y
	list.CanvasSize = UDim2.new(0, 0, 0, 0)
	list.ScrollingDirection = Enum.ScrollingDirection.Y
	list.ClipsDescendants = true
	list.Parent = main

	local layout = Instance.new("UIListLayout")
	layout.Padding = UDim.new(0, 6)
	layout.SortOrder = Enum.SortOrder.LayoutOrder
	layout.Parent = list

	local distanceLabel = Instance.new("TextLabel")
	distanceLabel.Position = UDim2.new(0, 12, 1, -166)
	distanceLabel.Size = UDim2.new(1, -24, 0, 22)
	distanceLabel.BackgroundTransparency = 1
	distanceLabel.Text = "FOLLOW DISTANCE: " .. tostring(Distance) .. " STUDS"
	distanceLabel.TextColor3 = Color3.fromRGB(255, 190, 60)
	distanceLabel.Font = Enum.Font.GothamBold
	distanceLabel.TextSize = 12
	distanceLabel.Parent = main

	local slider = Instance.new("TextBox")
	slider.Position = UDim2.new(0, 12, 1, -142)
	slider.Size = UDim2.new(1, -24, 0, 24)
	slider.BackgroundColor3 = Color3.fromRGB(30, 45, 68)
	slider.Text = tostring(Distance)
	slider.TextColor3 = Color3.new(1, 1, 1)
	slider.Font = Enum.Font.GothamBold
	slider.TextSize = 12
	slider.Parent = main
	Instance.new("UICorner", slider).CornerRadius = UDim.new(0, 5)

	local espToggle = button(main, "ESP SYSTEM: ON", Color3.fromRGB(35, 140, 75), UDim2.new(1, -24, 0, 26), UDim2.new(0, 12, 1, -112))
	local reload = button(main, "RELOAD PLAYER LIST", Color3.fromRGB(20, 85, 155), UDim2.new(1, -24, 0, 26), UDim2.new(0, 12, 1, -82))
	local espAllButton = button(main, "ESP ALL: ON", Color3.fromRGB(25, 150, 95), UDim2.new(1, -24, 0, 32), UDim2.new(0, 12, 1, -44))

	local refresh

	local function getHotkeyDisplayLabel()
		local startStopKey = sanitizeKeyName(Config.hotkeys.START_STOP)
		local changeTpKey = sanitizeKeyName(Config.hotkeys.CHANGE_PLAYER_TP)
		return "START/STOP:" .. startStopKey .. " ; CHANGE PLAYER TP:" .. changeTpKey
	end

	updatePlayerHotkeyHeaderText = function()
		local n = 0
		for _ in pairs(Cards) do n += 1 end
		count.Text = getHotkeyDisplayLabel() .. " | " .. n .. " others / " .. #Players:GetPlayers() .. " total"
	end

	local function updateESPButton()
		espToggle.Text = ESPEnabled and "ESP SYSTEM: ON" or "ESP SYSTEM: OFF"
		espToggle.BackgroundColor3 = ESPEnabled and Color3.fromRGB(35, 140, 75) or Color3.fromRGB(130, 45, 50)
	end

	local function updateESPAllButton()
		espAllButton.Text = ESPAllEnabled and "ESP ALL: ON" or "ESP ALL: OFF"
		espAllButton.BackgroundColor3 = ESPAllEnabled and Color3.fromRGB(25, 150, 95) or Color3.fromRGB(135, 45, 55)
	end

	local function removeESP(plr)
		local data = ESPObjects[plr]
		if data then
			if data.highlight then data.highlight:Destroy() end
			if data.billboard then data.billboard:Destroy() end
			ESPObjects[plr] = nil
		end
	end

	local function shouldShowESPFor(plr)
		if not ESPEnabled then return false end
		if not plr or plr == LocalPlayer or plr.Parent ~= Players then return false end
		if ESPAllEnabled then return true end
		return ESPTargets[plr] == true
	end

	local function createESP(plr)
		removeESP(plr)
		if not shouldShowESPFor(plr) then return end

		local character = plr.Character
		if not character then return end
		local head = character:FindFirstChild("Head")
		local root = character:FindFirstChild("HumanoidRootPart")
		if not head or not root then return end

		local highlight = Instance.new("Highlight")
		highlight.Name = "PlayerManagerESP"
		highlight.Adornee = character
		highlight.FillColor = Color3.fromRGB(30, 170, 255)
		highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
		highlight.FillTransparency = 0.65
		highlight.OutlineTransparency = 0
		highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
		highlight.Parent = character

		local billboard = Instance.new("BillboardGui")
		billboard.Name = "PlayerManagerDistance"
		billboard.Adornee = head
		billboard.Size = UDim2.fromOffset(190, 35)
		billboard.StudsOffset = Vector3.new(0, 2.5, 0)
		billboard.AlwaysOnTop = true
		billboard.Parent = MasterGui

		local label = Instance.new("TextLabel")
		label.Size = UDim2.fromScale(1, 1)
		label.BackgroundTransparency = 1
		label.TextColor3 = Color3.fromRGB(80, 200, 255)
		label.TextStrokeTransparency = 0
		label.Font = Enum.Font.GothamBold
		label.TextSize = 14
		label.Parent = billboard

		ESPObjects[plr] = {
			highlight = highlight,
			billboard = billboard,
			label = label,
		}
	end

	local function syncAllESP()
		for _, plr in ipairs(Players:GetPlayers()) do
			if plr ~= LocalPlayer then
				if ESPAllEnabled then
					ESPTargets[plr] = true
				end
				if shouldShowESPFor(plr) then
					if not ESPObjects[plr] then
						createESP(plr)
					end
				else
					removeESP(plr)
				end
			end
		end
		for plr in pairs(ESPObjects) do
			if not shouldShowESPFor(plr) then
				removeESP(plr)
			end
		end
	end

	RunService.RenderStepped:Connect(function()
		for plr, data in pairs(ESPObjects) do
			if not shouldShowESPFor(plr) then
				removeESP(plr)
			else
				local myCharacter = LocalPlayer.Character
				local targetCharacter = plr.Character
				local myRoot = myCharacter and myCharacter:FindFirstChild("HumanoidRootPart")
				local targetRoot = targetCharacter and targetCharacter:FindFirstChild("HumanoidRootPart")
				if myRoot and targetRoot then
					local dist = (myRoot.Position - targetRoot.Position).Magnitude
					local displayName = plr.DisplayName or plr.Name or "?"
					local userName = plr.Name or "?"
					local nameText = (displayName ~= userName) and (displayName .. " (@" .. userName .. ")") or ("@" .. userName)
					data.label.Text = nameText .. " | " .. math.floor(dist) .. " STUDS"
				else
					removeESP(plr)
				end
			end
		end
	end)

	local function togglePlayerESP(plr)
		if ESPAllEnabled then
			ESPAllEnabled = false
			Config.espAllEnabled = false
			saveConfig()
			for _, other in ipairs(Players:GetPlayers()) do
				if other ~= LocalPlayer then
					ESPTargets[other] = (other ~= plr)
				end
			end
		else
			ESPTargets[plr] = not (ESPTargets[plr] == true)
		end
		syncAllESP()
		updateESPAllButton()
	end

	espAllButton.MouseButton1Click:Connect(function()
		ESPAllEnabled = not ESPAllEnabled
		Config.espAllEnabled = ESPAllEnabled
		saveConfig()
		for _, plr in ipairs(Players:GetPlayers()) do
			if plr ~= LocalPlayer then
				ESPTargets[plr] = ESPAllEnabled
			end
		end
		syncAllESP()
		updateESPAllButton()
		if refresh then refresh() end
	end)

	espToggle.MouseButton1Click:Connect(function()
		ESPEnabled = not ESPEnabled
		Config.espSystemEnabled = ESPEnabled
		saveConfig()
		syncAllESP()
		updateESPButton()
		if refresh then refresh() end
	end)

	slider.FocusLost:Connect(function()
		local value = tonumber(slider.Text)
		if value then
			Distance = math.clamp(math.floor(value), 1, 50)
			Config.followDistance = Distance
			saveConfig()
		end
		slider.Text = tostring(Distance)
		distanceLabel.Text = "FOLLOW DISTANCE: " .. Distance .. " STUDS"
	end)

	local function getSelectedIndex(plr)
		for i, p in ipairs(SelectedPlayers) do
			if p == plr then return i end
		end
		return nil
	end

	local function updateTarget()
		if #SelectedPlayers == 0 then
			Target = nil
			CurrentIndex = 1
			return
		end
		CurrentIndex = math.clamp(CurrentIndex, 1, #SelectedPlayers)
		Target = SelectedPlayers[CurrentIndex]
	end

	local function toggleSelection(plr)
		local index = getSelectedIndex(plr)
		if index then
			table.remove(SelectedPlayers, index)
			if index < CurrentIndex then
				CurrentIndex -= 1
			elseif index == CurrentIndex then
				CurrentIndex = math.min(CurrentIndex, #SelectedPlayers)
			end
		else
			table.insert(SelectedPlayers, plr)
		end
		updateTarget()
	end

	local function collectOtherPlayers()
		local all = {}
		for _, plr in ipairs(Players:GetPlayers()) do
			if plr:IsA("Player") and plr ~= LocalPlayer and plr.Parent == Players then
				table.insert(all, plr)
			end
		end
		table.sort(all, function(a, b)
			local an = string.lower(tostring(a.DisplayName or a.Name or ""))
			local bn = string.lower(tostring(b.DisplayName or b.Name or ""))
			if an == bn then
				return string.lower(tostring(a.Name or "")) < string.lower(tostring(b.Name or ""))
			end
			return an < bn
		end)
		return all
	end

	refresh = function()
		for _, v in ipairs(list:GetChildren()) do
			if v:IsA("Frame") then v:Destroy() end
		end
		table.clear(Cards)

		local all = collectOtherPlayers()
		for index, plr in ipairs(all) do
			local card = Instance.new("Frame")
			card.Name = "PlayerCard_" .. tostring(plr.UserId)
			card.Size = UDim2.new(1, -8, 0, 88)
			card.BackgroundColor3 = Color3.fromRGB(24, 38, 61)
			card.BorderSizePixel = 0
			card.LayoutOrder = index
			card.Parent = list
			Instance.new("UICorner", card).CornerRadius = UDim.new(0, 7)

			local name = Instance.new("TextLabel")
			name.Position = UDim2.fromOffset(9, 4)
			name.Size = UDim2.new(1, -18, 0, 18)
			name.BackgroundTransparency = 1
			name.Text = tostring(plr.DisplayName or plr.Name or "?")
			name.TextColor3 = Color3.new(1, 1, 1)
			name.TextXAlignment = Enum.TextXAlignment.Left
			name.Font = Enum.Font.GothamBold
			name.TextSize = 13
			name.Parent = card

			local userLabel = Instance.new("TextLabel")
			userLabel.Position = UDim2.fromOffset(9, 22)
			userLabel.Size = UDim2.new(1, -18, 0, 16)
			userLabel.BackgroundTransparency = 1
			userLabel.Text = "@" .. tostring(plr.Name or "?")
			userLabel.TextColor3 = Color3.fromRGB(140, 185, 230)
			userLabel.TextXAlignment = Enum.TextXAlignment.Left
			userLabel.Font = Enum.Font.Gotham
			userLabel.TextSize = 11
			userLabel.Parent = card

			local idLabel = Instance.new("TextLabel")
			idLabel.Position = UDim2.fromOffset(9, 38)
			idLabel.Size = UDim2.new(1, -18, 0, 14)
			idLabel.BackgroundTransparency = 1
			idLabel.Text = "ID: " .. tostring(plr.UserId)
			idLabel.TextColor3 = Color3.fromRGB(110, 130, 155)
			idLabel.TextXAlignment = Enum.TextXAlignment.Left
			idLabel.Font = Enum.Font.Gotham
			idLabel.TextSize = 10
			idLabel.Parent = card

			local isPlrESPOn = ESPAllEnabled or (ESPTargets[plr] == true)
			local esp = button(
				card,
				isPlrESPOn and "ESP ON" or "ESP OFF",
				isPlrESPOn and Color3.fromRGB(35, 140, 75) or Color3.fromRGB(130, 45, 50),
				UDim2.new(0.5, -7, 0, 24),
				UDim2.new(0, 7, 1, -28)
			)

			local selectedIndex = getSelectedIndex(plr)
			local selectButton = button(
				card,
				selectedIndex and ("SELECTED " .. selectedIndex) or "SELECT",
				selectedIndex and (Target == plr and Color3.fromRGB(35, 150, 85) or Color3.fromRGB(55, 120, 210)) or Color3.fromRGB(20, 85, 155),
				UDim2.new(0.5, -7, 0, 24),
				UDim2.new(0.5, 0, 1, -28)
			)

			local capturedUserId = plr.UserId
			esp.MouseButton1Click:Connect(function()
				local live = Players:GetPlayerByUserId(capturedUserId)
				if live and live.Parent == Players then
					togglePlayerESP(live)
				end
				refresh()
			end)

			selectButton.MouseButton1Click:Connect(function()
				local live = Players:GetPlayerByUserId(capturedUserId)
				if live and live.Parent == Players then
					toggleSelection(live)
				end
				refresh()
			end)

			Cards[plr] = card
		end
		updatePlayerHotkeyHeaderText()
	end

	reload.MouseButton1Click:Connect(function()
		refresh()
	end)

	Actions.toggleStartStopFollow = function(forceState)
		if type(forceState) == "boolean" then
			if forceState then
				if Target and Target.Parent == Players then
					Following = true
				else
					Following = false
				end
			else
				Following = false
			end
		else
			if Following then
				Following = false
			elseif Target and Target.Parent == Players then
				Following = true
			else
				Following = false
			end
		end
		notifyFeatureState("START_STOP", Following)
		refresh()
	end

	Actions.cycleChangePlayerTP = function()
		if #SelectedPlayers == 0 then return end
		CurrentIndex += 1
		if CurrentIndex > #SelectedPlayers then
			CurrentIndex = 1
		end
		updateTarget()
		notifyFeatureState("CHANGE_PLAYER_TP", true)
		task.delay(0.15, function()
			notifyFeatureState("CHANGE_PLAYER_TP", false)
		end)
		refresh()
	end

	RunService.Heartbeat:Connect(function()
		if not Following or not Target then return end
		if Target.Parent ~= Players then
			Following = false
			notifyFeatureState("START_STOP", false)
			updateTarget()
			refresh()
			return
		end
		local targetCharacter = Target.Character
		local myCharacter = LocalPlayer.Character
		if not targetCharacter or not myCharacter then return end
		local targetRoot = targetCharacter:FindFirstChild("HumanoidRootPart")
		local myRoot = myCharacter:FindFirstChild("HumanoidRootPart")
		if not targetRoot or not myRoot then return end
		local destination = targetRoot.CFrame * CFrame.new(0, 0, Distance)
		myCharacter:PivotTo(CFrame.lookAt(destination.Position, targetRoot.Position))
	end)

	local function hookPlayer(plr)
		if plr == LocalPlayer then return end
		if ESPAllEnabled then
			ESPTargets[plr] = true
		end
		plr.CharacterAdded:Connect(function()
			task.wait(0.5)
			if shouldShowESPFor(plr) then
				createESP(plr)
			end
		end)
		if shouldShowESPFor(plr) and plr.Character then
			task.defer(function() createESP(plr) end)
		end
	end

	for _, plr in ipairs(Players:GetPlayers()) do
		hookPlayer(plr)
	end

	Players.PlayerAdded:Connect(function(plr)
		hookPlayer(plr)
		refresh()
		task.delay(0.5, refresh)
	end)

	Players.PlayerRemoving:Connect(function(plr)
		local idx = getSelectedIndex(plr)
		if idx then
			table.remove(SelectedPlayers, idx)
			if idx < CurrentIndex then
				CurrentIndex -= 1
			elseif idx == CurrentIndex then
				CurrentIndex = math.min(CurrentIndex, #SelectedPlayers)
			end
		end
		if Target == plr then
			Following = false
			notifyFeatureState("START_STOP", false)
		end
		ESPTargets[plr] = nil
		removeESP(plr)
		updateTarget()
		refresh()
	end)

	updateESPButton()
	updateESPAllButton()
	syncAllESP()
	refresh()
end

--================ AUTO CLICK MODULE ================
do
	local overlayGui = Instance.new("ScreenGui")
	overlayGui.Name = "DarkminkAutoClickOverlayGui"
	overlayGui.ResetOnSpawn = false
	overlayGui.IgnoreGuiInset = true
	overlayGui.DisplayOrder = 1002
	overlayGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	overlayGui.Parent = PlayerGui

	local displayClickDelay = 0.10
	local markerScalePercent = 25
	local MIN_MARKER_SIZE = 12
	local MAX_MARKER_SIZE = 65
	local CENTER_DOT_SIZE = 10
	local MAX_CLICKS_PER_FRAME = 10

	local customHotkey = Enum.KeyCode.F6
	local listeningForHotkey = false
	local hotkeySlowModeActive = false
	local pooledStopBoostRemaining = 0
	local commandLock = false
	local autoClickMasterActive = false

	local mice = {}
	local mouseCounter = 0

	local function computeMarkerPixelSize(percent)
		local clamped = math.clamp(percent, 10, 100)
		local alpha = (clamped - 10) / 90
		return math.floor(MIN_MARKER_SIZE + (MAX_MARKER_SIZE - MIN_MARKER_SIZE) * alpha + 0.5)
	end

	local function clampCenterToScreen(cx, cy, px)
		local half = px * 0.5
		local screenW = math.max(px, overlayGui.AbsoluteSize.X)
		local screenH = math.max(px, overlayGui.AbsoluteSize.Y)
		local clampedX = math.clamp(cx, half, screenW - half)
		local clampedY = math.clamp(cy, half, screenH - half)
		return clampedX, clampedY
	end

	local function getEffectiveDelay()
		if hotkeySlowModeActive or pooledStopBoostRemaining > 0 then
			return 1
		end
		return displayClickDelay
	end

	local function runExclusiveCommand(fn)
		commandLock = true
		local ok, err = pcall(fn)
		task.defer(function()
			commandLock = false
		end)
		if not ok then
			warn("AutoClicker Command Error:", err)
		end
	end

	local ClickDispatcher = {}

	local function isSelectableGuiButton(obj)
		return obj:IsA("GuiButton") and obj.Active and obj.Visible
	end

	local function fireGuiButtonSignals(guiObj)
		pcall(function()
			if typeof(firesignal) == "function" then
				firesignal(guiObj.MouseButton1Down)
				firesignal(guiObj.MouseButton1Up)
				firesignal(guiObj.MouseButton1Click)
				firesignal(guiObj.Activated)
			end
		end)

		pcall(function()
			if typeof(getconnections) == "function" then
				for _, sig in ipairs({ guiObj.MouseButton1Down, guiObj.MouseButton1Click, guiObj.Activated }) do
					for _, conn in ipairs(getconnections(sig)) do
						if conn.Function then
							task.spawn(conn.Function)
						end
					end
				end
			end
		end)
	end

	function ClickDispatcher.DispatchGuiAt(x, y)
		local inset = GuiService:GetGuiInset()
		local candidates = {
			Vector2.new(x, y),
			Vector2.new(math.max(0, x - inset.X), math.max(0, y - inset.Y)),
		}

		local triggered = {}
		for _, pt in ipairs(candidates) do
			local ok, guis = pcall(function()
				return PlayerGui:GetGuiObjectsAtPosition(pt.X, pt.Y)
			end)
			if ok and type(guis) == "table" then
				for _, guiObj in ipairs(guis) do
					if not triggered[guiObj]
						and not guiObj:IsDescendantOf(MasterGui)
						and not guiObj:IsDescendantOf(overlayGui)
						and guiObj.Name ~= "DarkminkQuickKeyBarGui"
						and isSelectableGuiButton(guiObj) then
						triggered[guiObj] = true
						fireGuiButtonSignals(guiObj)
					end
				end
			end
		end
	end

	function ClickDispatcher.DispatchHardwareInput(x, y)
		if not VirtualInputManager then
			return
		end

		local inset = GuiService:GetGuiInset()
		local targetX = math.max(0, x - inset.X)
		local targetY = math.max(0, y - inset.Y)

		pcall(function()
			VirtualInputManager:SendMouseMoveEvent(targetX, targetY, game)
		end)
		pcall(function()
			VirtualInputManager:SendMouseButtonEvent(targetX, targetY, 0, true, game, 1)
		end)
		task.defer(function()
			if commandLock then
				return
			end
			pcall(function()
				VirtualInputManager:SendMouseButtonEvent(targetX, targetY, 0, false, game, 1)
			end)
		end)
	end

	function ClickDispatcher.DispatchWorldAt(x, y)
		pcall(function()
			local character = LocalPlayer.Character
			if character then
				local tool = character:FindFirstChildOfClass("Tool")
				if tool and tool.Enabled then
					tool:Activate()
				end
			end
		end)

		pcall(function()
			local camera = Workspace.CurrentCamera
			if camera then
				local ray = camera:ViewportPointToRay(x, y)
				local hit = Workspace:Raycast(ray.Origin, ray.Direction * 500)
				if hit and hit.Instance then
					local cd = hit.Instance:FindFirstChildOfClass("ClickDetector")
						or (hit.Instance.Parent and hit.Instance.Parent:FindFirstChildOfClass("ClickDetector"))
					if cd and typeof(fireclickdetector) == "function" then
						fireclickdetector(cd, 0, LocalPlayer)
					end
				end
			end
		end)
	end

	function ClickDispatcher.ClickAt(x, y)
		if commandLock or not autoClickMasterActive then
			return
		end
		ClickDispatcher.DispatchGuiAt(x, y)
		ClickDispatcher.DispatchHardwareInput(x, y)
		ClickDispatcher.DispatchWorldAt(x, y)
	end

	local panelFrame = Instance.new("Frame")
	panelFrame.Name = "AutoClickPanel"
	panelFrame.Size = UDim2.new(1, -20, 1, -20)
	panelFrame.Position = UDim2.fromOffset(10, 10)
	panelFrame.BackgroundColor3 = Color3.fromRGB(16, 25, 42)
	panelFrame.BorderSizePixel = 0
	panelFrame.Parent = PageAutoClick
	Instance.new("UICorner", panelFrame).CornerRadius = UDim.new(0, 10)
	registerMenuTransparencyTarget(panelFrame, 0)

	local speedBar = Instance.new("Frame")
	speedBar.Name = "SpeedBar"
	speedBar.Size = UDim2.new(1, -16, 0, 36)
	speedBar.Position = UDim2.fromOffset(8, 8)
	speedBar.BackgroundColor3 = Color3.fromRGB(26, 39, 62)
	speedBar.BorderSizePixel = 0
	speedBar.Parent = panelFrame
	Instance.new("UICorner", speedBar).CornerRadius = UDim.new(0, 7)

	local speedLabel = Instance.new("TextLabel")
	speedLabel.Size = UDim2.new(0.35, 0, 1, 0)
	speedLabel.Position = UDim2.fromOffset(8, 0)
	speedLabel.BackgroundTransparency = 1
	speedLabel.Text = "Delay click:"
	speedLabel.TextColor3 = Color3.fromRGB(235, 238, 245)
	speedLabel.Font = Enum.Font.GothamSemibold
	speedLabel.TextSize = 12
	speedLabel.TextXAlignment = Enum.TextXAlignment.Left
	speedLabel.Parent = speedBar

	local speedBox = Instance.new("TextBox")
	speedBox.Size = UDim2.new(0.20, 0, 1, -8)
	speedBox.Position = UDim2.new(0.35, 0, 0, 4)
	speedBox.BackgroundColor3 = Color3.fromRGB(12, 19, 33)
	speedBox.Text = tostring(displayClickDelay)
	speedBox.TextColor3 = Color3.fromRGB(120, 235, 160)
	speedBox.Font = Enum.Font.GothamBold
	speedBox.TextSize = 12
	speedBox.ClearTextOnFocus = false
	speedBox.Parent = speedBar
	Instance.new("UICorner", speedBox).CornerRadius = UDim.new(0, 5)

	local hotkeyBtn = Instance.new("TextButton")
	hotkeyBtn.Name = "HotkeyBtn"
	hotkeyBtn.Size = UDim2.new(0.42, 0, 1, -8)
	hotkeyBtn.Position = UDim2.new(0.565, 0, 0, 4)
	hotkeyBtn.BackgroundColor3 = Color3.fromRGB(45, 95, 165)
	hotkeyBtn.Text = "Hotkey: " .. customHotkey.Name
	hotkeyBtn.TextColor3 = Color3.new(1, 1, 1)
	hotkeyBtn.Font = Enum.Font.GothamBold
	hotkeyBtn.TextSize = 11
	hotkeyBtn.Parent = speedBar
	Instance.new("UICorner", hotkeyBtn).CornerRadius = UDim.new(0, 5)

	local function refreshHotkeyButtonVisual()
		if listeningForHotkey then
			hotkeyBtn.Text = "Press key..."
			hotkeyBtn.BackgroundColor3 = Color3.fromRGB(220, 155, 30)
		elseif hotkeySlowModeActive then
			hotkeyBtn.Text = customHotkey.Name .. ": 1s (ON)"
			hotkeyBtn.BackgroundColor3 = Color3.fromRGB(210, 110, 35)
		else
			hotkeyBtn.Text = "Hotkey: " .. customHotkey.Name
			hotkeyBtn.BackgroundColor3 = Color3.fromRGB(45, 95, 165)
		end
	end

	local function applySpeed()
		local raw = speedBox.Text:gsub(",", ".")
		local num = tonumber(raw)
		if num and num >= 0.01 and num <= 60 then
			displayClickDelay = num
		end
		speedBox.Text = tostring(displayClickDelay)
	end

	speedBox.FocusLost:Connect(applySpeed)

	hotkeyBtn.MouseButton1Click:Connect(function()
		listeningForHotkey = not listeningForHotkey
		refreshHotkeyButtonVisual()
	end)

	local listScroll = Instance.new("ScrollingFrame")
	listScroll.Name = "MouseList"
	listScroll.Size = UDim2.new(1, -16, 1, -178)
	listScroll.Position = UDim2.fromOffset(8, 50)
	listScroll.BackgroundColor3 = Color3.fromRGB(12, 19, 33)
	listScroll.BorderSizePixel = 0
	listScroll.ScrollBarThickness = 6
	listScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
	listScroll.Parent = panelFrame
	Instance.new("UICorner", listScroll).CornerRadius = UDim.new(0, 8)

	local listLayout = Instance.new("UIListLayout")
	listLayout.Padding = UDim.new(0, 6)
	listLayout.SortOrder = Enum.SortOrder.LayoutOrder
	listLayout.Parent = listScroll

	listLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
		listScroll.CanvasSize = UDim2.new(0, 0, 0, listLayout.AbsoluteContentSize.Y + 12)
	end)

	local bottomArea = Instance.new("Frame")
	bottomArea.Name = "BottomArea"
	bottomArea.Size = UDim2.new(1, -16, 0, 120)
	bottomArea.Position = UDim2.new(0, 8, 1, -124)
	bottomArea.BackgroundTransparency = 1
	bottomArea.Parent = panelFrame

	local sizeBar = Instance.new("Frame")
	sizeBar.Name = "SquareSizeBar"
	sizeBar.Size = UDim2.new(1, 0, 0, 38)
	sizeBar.Position = UDim2.new(0, 0, 0, 0)
	sizeBar.BackgroundColor3 = Color3.fromRGB(26, 39, 62)
	sizeBar.BorderSizePixel = 0
	sizeBar.Parent = bottomArea
	Instance.new("UICorner", sizeBar).CornerRadius = UDim.new(0, 7)

	local sizeTitle = Instance.new("TextLabel")
	sizeTitle.Size = UDim2.new(0.36, 0, 1, 0)
	sizeTitle.Position = UDim2.fromOffset(8, 0)
	sizeTitle.BackgroundTransparency = 1
	sizeTitle.Text = "Khối vuông: " .. markerScalePercent .. "%"
	sizeTitle.TextColor3 = Color3.fromRGB(235, 240, 250)
	sizeTitle.Font = Enum.Font.GothamBold
	sizeTitle.TextSize = 11
	sizeTitle.TextXAlignment = Enum.TextXAlignment.Left
	sizeTitle.Parent = sizeBar

	local sliderTrack = Instance.new("Frame")
	sliderTrack.Name = "SliderTrack"
	sliderTrack.Size = UDim2.new(0.45, 0, 0, 8)
	sliderTrack.Position = UDim2.new(0.37, 0, 0.5, -4)
	sliderTrack.BackgroundColor3 = Color3.fromRGB(12, 19, 33)
	sliderTrack.BorderSizePixel = 0
	sliderTrack.Active = true
	sliderTrack.Parent = sizeBar
	Instance.new("UICorner", sliderTrack).CornerRadius = UDim.new(1, 0)

	local sliderFill = Instance.new("Frame")
	sliderFill.Size = UDim2.new((markerScalePercent - 10) / 90, 0, 1, 0)
	sliderFill.BackgroundColor3 = Color3.fromRGB(70, 155, 255)
	sliderFill.BorderSizePixel = 0
	sliderFill.Parent = sliderTrack
	Instance.new("UICorner", sliderFill).CornerRadius = UDim.new(1, 0)

	local sliderKnob = Instance.new("Frame")
	sliderKnob.Size = UDim2.fromOffset(14, 14)
	sliderKnob.Position = UDim2.new((markerScalePercent - 10) / 90, -7, 0.5, -7)
	sliderKnob.BackgroundColor3 = Color3.new(1, 1, 1)
	sliderKnob.BorderSizePixel = 0
	sliderKnob.Parent = sliderTrack
	Instance.new("UICorner", sliderKnob).CornerRadius = UDim.new(1, 0)

	local sizeBox = Instance.new("TextBox")
	sizeBox.Size = UDim2.new(0.14, 0, 0, 24)
	sizeBox.Position = UDim2.new(0.84, 0, 0.5, -12)
	sizeBox.BackgroundColor3 = Color3.fromRGB(12, 19, 33)
	sizeBox.Text = tostring(markerScalePercent)
	sizeBox.TextColor3 = Color3.fromRGB(130, 200, 255)
	sizeBox.Font = Enum.Font.GothamBold
	sizeBox.TextSize = 11
	sizeBox.ClearTextOnFocus = false
	sizeBox.Parent = sizeBar
	Instance.new("UICorner", sizeBox).CornerRadius = UDim.new(0, 5)

	local function updateAllMarkersSize()
		local px = computeMarkerPixelSize(markerScalePercent)
		sizeTitle.Text = "Khối vuông: " .. markerScalePercent .. "%"
		sizeBox.Text = tostring(markerScalePercent)

		local alpha = math.clamp((markerScalePercent - 10) / 90, 0, 1)
		sliderFill.Size = UDim2.new(alpha, 0, 1, 0)
		sliderKnob.Position = UDim2.new(alpha, -7, 0.5, -7)

		for _, m in ipairs(mice) do
			if m and m.alive and m.marker then
				local cx, cy = clampCenterToScreen(m.centerX, m.centerY, px)
				m.centerX = cx
				m.centerY = cy
				m.marker.Size = UDim2.fromOffset(px, px)
				m.marker.Position = UDim2.fromOffset(cx - px * 0.5, cy - px * 0.5)
				if m.centerDot then
					m.centerDot.Size = UDim2.fromOffset(CENTER_DOT_SIZE, CENTER_DOT_SIZE)
					m.centerDot.Position = UDim2.new(0.5, -CENTER_DOT_SIZE * 0.5, 0.5, -CENTER_DOT_SIZE * 0.5)
				end
			end
		end
	end

	local function setScaleFromPercent(pct)
		local num = tonumber(pct)
		if not num then
			sizeBox.Text = tostring(markerScalePercent)
			return
		end
		markerScalePercent = math.clamp(math.floor(num + 0.5), 10, 100)
		updateAllMarkersSize()
	end

	do
		local sliding = false
		local function applyPointerToSlider(inputPos)
			local trackAbsPos = sliderTrack.AbsolutePosition.X
			local trackAbsSize = math.max(1, sliderTrack.AbsoluteSize.X)
			local ratio = math.clamp((inputPos.X - trackAbsPos) / trackAbsSize, 0, 1)
			local pct = math.floor(10 + ratio * 90 + 0.5)
			setScaleFromPercent(pct)
		end

		sliderTrack.InputBegan:Connect(function(input)
			if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
				sliding = true
				applyPointerToSlider(input.Position)
			end
		end)

		sliderKnob.InputBegan:Connect(function(input)
			if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
				sliding = true
			end
		end)

		UserInputService.InputChanged:Connect(function(input)
			if sliding and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
				applyPointerToSlider(input.Position)
			end
		end)

		UserInputService.InputEnded:Connect(function(input)
			if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
				sliding = false
			end
		end)
	end

	sizeBox.FocusLost:Connect(function()
		local raw = sizeBox.Text:gsub("%%", ""):gsub(",", ".")
		setScaleFromPercent(raw)
	end)

	local createBtn = Instance.new("TextButton")
	createBtn.Name = "CreateMouseBtn"
	createBtn.Size = UDim2.new(1, 0, 0, 34)
	createBtn.Position = UDim2.new(0, 0, 0, 44)
	createBtn.BackgroundColor3 = Color3.fromRGB(45, 130, 235)
	createBtn.Text = "+ CREATE MOUSE"
	createBtn.TextColor3 = Color3.new(1, 1, 1)
	createBtn.Font = Enum.Font.GothamBold
	createBtn.TextSize = 13
	createBtn.Parent = bottomArea
	Instance.new("UICorner", createBtn).CornerRadius = UDim.new(0, 7)

	local runAllBtn = Instance.new("TextButton")
	runAllBtn.Name = "RunAllBtn"
	runAllBtn.Size = UDim2.new(0.49, 0, 0, 34)
	runAllBtn.Position = UDim2.new(0, 0, 0, 84)
	runAllBtn.BackgroundColor3 = Color3.fromRGB(36, 165, 92)
	runAllBtn.Text = "RUN ALL MOUSE"
	runAllBtn.TextColor3 = Color3.new(1, 1, 1)
	runAllBtn.Font = Enum.Font.GothamBold
	runAllBtn.TextSize = 12
	runAllBtn.Parent = bottomArea
	Instance.new("UICorner", runAllBtn).CornerRadius = UDim.new(0, 7)

	local stopAllBtn = Instance.new("TextButton")
	stopAllBtn.Name = "StopAllBtn"
	stopAllBtn.Size = UDim2.new(0.49, 0, 0, 34)
	stopAllBtn.Position = UDim2.new(0.51, 0, 0, 84)
	stopAllBtn.BackgroundColor3 = Color3.fromRGB(205, 58, 68)
	stopAllBtn.Text = "STOP ALL MOUSE"
	stopAllBtn.TextColor3 = Color3.new(1, 1, 1)
	stopAllBtn.Font = Enum.Font.GothamBold
	stopAllBtn.TextSize = 12
	stopAllBtn.Parent = bottomArea
	Instance.new("UICorner", stopAllBtn).CornerRadius = UDim.new(0, 7)

	local function syncOverlayVisibility()
		overlayGui.Enabled = autoClickMasterActive
	end

	local function createMouse()
		mouseCounter += 1
		local fixedNumber = mouseCounter
		local defaultName = "Mouse " .. fixedNumber
		local initSize = computeMarkerPixelSize(markerScalePercent)
		local initTopLeftX = 120 + ((fixedNumber - 1) * 26) % 280
		local initTopLeftY = 140 + ((fixedNumber - 1) * 26) % 220
		local initCx, initCy = clampCenterToScreen(
			initTopLeftX + initSize * 0.5,
			initTopLeftY + initSize * 0.5,
			initSize
		)

		local mouseData = {
			number = fixedNumber,
			name = defaultName,
			running = false,
			alive = true,
			timer = 0,
			centerX = initCx,
			centerY = initCy,
			marker = nil,
			centerDot = nil,
			row = nil,
			setRunning = nil,
			destroy = nil,
		}

		local marker = Instance.new("Frame")
		marker.Name = "MouseMarker_" .. fixedNumber
		marker.Size = UDim2.fromOffset(initSize, initSize)
		marker.Position = UDim2.fromOffset(initCx - initSize * 0.5, initCy - initSize * 0.5)
		marker.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
		marker.BackgroundTransparency = 0.75
		marker.BorderSizePixel = 0
		marker.Active = true
		marker.Parent = overlayGui
		Instance.new("UICorner", marker).CornerRadius = UDim.new(0, 8)

		local centerDot = Instance.new("Frame")
		centerDot.Name = "RedCenter"
		centerDot.Size = UDim2.fromOffset(CENTER_DOT_SIZE, CENTER_DOT_SIZE)
		centerDot.Position = UDim2.new(0.5, -CENTER_DOT_SIZE * 0.5, 0.5, -CENTER_DOT_SIZE * 0.5)
		centerDot.BackgroundColor3 = Color3.fromRGB(255, 35, 35)
		centerDot.BorderSizePixel = 0
		centerDot.Parent = marker
		Instance.new("UICorner", centerDot).CornerRadius = UDim.new(1, 0)

		local miniTag = Instance.new("TextLabel")
		miniTag.Size = UDim2.new(1, 28, 0, 16)
		miniTag.Position = UDim2.fromOffset(-14, -18)
		miniTag.BackgroundTransparency = 1
		miniTag.Text = defaultName
		miniTag.TextColor3 = Color3.new(1, 1, 1)
		miniTag.TextStrokeTransparency = 0.25
		miniTag.Font = Enum.Font.GothamBold
		miniTag.TextSize = 11
		miniTag.Parent = marker

		do
			local dragging = false
			local dragStart, startCenterX, startCenterY

			marker.InputBegan:Connect(function(input)
				if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
					dragging = true
					dragStart = input.Position
					startCenterX = mouseData.centerX
					startCenterY = mouseData.centerY
				end
			end)

			UserInputService.InputChanged:Connect(function(input)
				if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
					local delta = input.Position - dragStart
					local px = computeMarkerPixelSize(markerScalePercent)
					local cx, cy = clampCenterToScreen(startCenterX + delta.X, startCenterY + delta.Y, px)
					mouseData.centerX = cx
					mouseData.centerY = cy
					marker.Position = UDim2.fromOffset(cx - px * 0.5, cy - px * 0.5)
				end
			end)

			UserInputService.InputEnded:Connect(function(input)
				if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
					dragging = false
				end
			end)
		end

		local row = Instance.new("Frame")
		row.Name = "MouseRow_" .. fixedNumber
		row.Size = UDim2.new(1, -12, 0, 36)
		row.BackgroundColor3 = Color3.fromRGB(26, 39, 62)
		row.BorderSizePixel = 0
		row.LayoutOrder = fixedNumber
		row.Parent = listScroll
		Instance.new("UICorner", row).CornerRadius = UDim.new(0, 6)

		local nameBox = Instance.new("TextBox")
		nameBox.Size = UDim2.new(0.40, 0, 1, -8)
		nameBox.Position = UDim2.fromOffset(6, 4)
		nameBox.BackgroundColor3 = Color3.fromRGB(12, 19, 33)
		nameBox.Text = defaultName
		nameBox.TextColor3 = Color3.new(1, 1, 1)
		nameBox.Font = Enum.Font.GothamSemibold
		nameBox.TextSize = 12
		nameBox.ClearTextOnFocus = false
		nameBox.Parent = row
		Instance.new("UICorner", nameBox).CornerRadius = UDim.new(0, 5)

		nameBox.FocusLost:Connect(function()
			local trimmed = nameBox.Text:match("^%s*(.-)%s*$")
			if trimmed == "" then
				trimmed = defaultName
			end
			mouseData.name = trimmed
			nameBox.Text = trimmed
			miniTag.Text = trimmed
		end)

		local runBtn = Instance.new("TextButton")
		runBtn.Size = UDim2.new(0.22, 0, 1, -8)
		runBtn.Position = UDim2.new(0.42, 0, 0, 4)
		runBtn.BackgroundColor3 = Color3.fromRGB(36, 165, 92)
		runBtn.Text = "Run"
		runBtn.TextColor3 = Color3.new(1, 1, 1)
		runBtn.Font = Enum.Font.GothamBold
		runBtn.TextSize = 11
		runBtn.Parent = row
		Instance.new("UICorner", runBtn).CornerRadius = UDim.new(0, 5)

		local delBtn = Instance.new("TextButton")
		delBtn.Size = UDim2.new(0.16, 0, 1, -8)
		delBtn.Position = UDim2.new(0.655, 0, 0, 4)
		delBtn.BackgroundColor3 = Color3.fromRGB(185, 52, 62)
		delBtn.Text = "Del"
		delBtn.TextColor3 = Color3.new(1, 1, 1)
		delBtn.Font = Enum.Font.GothamBold
		delBtn.TextSize = 11
		delBtn.Parent = row
		Instance.new("UICorner", delBtn).CornerRadius = UDim.new(0, 5)

		local findBtn = Instance.new("TextButton")
		findBtn.Size = UDim2.new(0.155, 0, 1, -8)
		findBtn.Position = UDim2.new(0.83, 0, 0, 4)
		findBtn.BackgroundColor3 = Color3.fromRGB(220, 155, 30)
		findBtn.Text = "Find"
		findBtn.TextColor3 = Color3.new(1, 1, 1)
		findBtn.Font = Enum.Font.GothamBold
		findBtn.TextSize = 11
		findBtn.Parent = row
		Instance.new("UICorner", findBtn).CornerRadius = UDim.new(0, 5)

		local function setRunning(state, countAsStopBoost)
			runExclusiveCommand(function()
				local wantRunning = (state == true)
				local wasRunning = mouseData.running
				mouseData.running = wantRunning
				mouseData.timer = 0

				if wantRunning then
					runBtn.Text = "Stop"
					runBtn.BackgroundColor3 = Color3.fromRGB(210, 120, 30)
				else
					runBtn.Text = "Run"
					runBtn.BackgroundColor3 = Color3.fromRGB(36, 165, 92)
					if countAsStopBoost and wasRunning then
						pooledStopBoostRemaining += 1
					end
				end
			end)
		end

		local function destroyMouse()
			runExclusiveCommand(function()
				if mouseData.running then
					pooledStopBoostRemaining += 1
				end
				mouseData.alive = false
				mouseData.running = false
				for i = #mice, 1, -1 do
					if mice[i] == mouseData then
						table.remove(mice, i)
					end
				end
				if marker then marker:Destroy() end
				if row then row:Destroy() end
			end)
		end

		runBtn.InputBegan:Connect(function(input)
			if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
				commandLock = true
			end
		end)

		runBtn.MouseButton1Click:Connect(function()
			local nextState = not mouseData.running
			if nextState then
				autoClickMasterActive = true
				syncOverlayVisibility()
				notifyFeatureState("AUTO_CLICK", true)
			end
			setRunning(nextState, true)
		end)

		delBtn.InputBegan:Connect(function(input)
			if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
				commandLock = true
			end
		end)

		delBtn.MouseButton1Click:Connect(function()
			destroyMouse()
		end)

		findBtn.MouseButton1Click:Connect(function()
			autoClickMasterActive = true
			syncOverlayVisibility()
			notifyFeatureState("AUTO_CLICK", true)
			marker.Visible = true
			task.spawn(function()
				local elapsed = 0
				local toggle = false
				while elapsed < 2 and mouseData.alive do
					toggle = not toggle
					marker.BackgroundTransparency = toggle and 0.25 or 0.85
					marker.BackgroundColor3 = toggle and Color3.fromRGB(255, 230, 60) or Color3.fromRGB(255, 255, 255)
					centerDot.Size = UDim2.fromOffset(CENTER_DOT_SIZE, CENTER_DOT_SIZE)
					centerDot.Position = UDim2.new(0.5, -CENTER_DOT_SIZE * 0.5, 0.5, -CENTER_DOT_SIZE * 0.5)
					task.wait(0.15)
					elapsed += 0.15
				end
				if mouseData.alive then
					marker.BackgroundTransparency = 0.75
					marker.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
					centerDot.Size = UDim2.fromOffset(CENTER_DOT_SIZE, CENTER_DOT_SIZE)
					centerDot.Position = UDim2.new(0.5, -CENTER_DOT_SIZE * 0.5, 0.5, -CENTER_DOT_SIZE * 0.5)
				end
			end)
		end)

		mouseData.marker = marker
		mouseData.centerDot = centerDot
		mouseData.row = row
		mouseData.setRunning = setRunning
		mouseData.destroy = destroyMouse

		table.insert(mice, mouseData)
		return mouseData
	end

	local function runAllMice()
		runExclusiveCommand(function()
			hotkeySlowModeActive = false
			pooledStopBoostRemaining = 0
			refreshHotkeyButtonVisual()
			for _, m in ipairs(mice) do
				if m and m.alive and m.setRunning then
					m.running = true
					m.timer = 0
					m.setRunning(true, false)
				end
			end
		end)
	end

	local function stopAllMice()
		runExclusiveCommand(function()
			local stoppedCount = 0
			for _, m in ipairs(mice) do
				if m and m.alive and m.running then
					stoppedCount += 1
					m.running = false
					m.timer = 0
					m.setRunning(false, false)
				end
			end
			if stoppedCount > 0 then
				pooledStopBoostRemaining += stoppedCount
			end
		end)
	end

	Actions.setAutoClick = function(forceState)
		local target = (type(forceState) == "boolean") and forceState or (not autoClickMasterActive)
		autoClickMasterActive = target
		syncOverlayVisibility()
		if autoClickMasterActive then
			if #mice == 0 then
				createMouse()
			end
			runAllMice()
		else
			stopAllMice()
		end
		notifyFeatureState("AUTO_CLICK", autoClickMasterActive)
	end

	RunService.Heartbeat:Connect(function(dt)
		local safeDt = math.min(dt, 0.1)

		if pooledStopBoostRemaining > 0 then
			pooledStopBoostRemaining = math.max(0, pooledStopBoostRemaining - safeDt)
		end

		if commandLock or not autoClickMasterActive then
			return
		end

		local effectiveDelay = getEffectiveDelay()
		local clicksThisFrame = 0

		for i = #mice, 1, -1 do
			local m = mice[i]
			if not m or not m.alive then
				table.remove(mice, i)
			elseif m.running and m.marker and m.marker.Visible then
				m.timer += safeDt
				while m.running and m.alive and not commandLock and autoClickMasterActive and m.timer >= effectiveDelay and clicksThisFrame < MAX_CLICKS_PER_FRAME do
					m.timer -= effectiveDelay
					clicksThisFrame += 1
					ClickDispatcher.ClickAt(m.centerX, m.centerY)
				end
				if clicksThisFrame >= MAX_CLICKS_PER_FRAME then
					m.timer = math.min(m.timer, effectiveDelay)
				end
			end
		end
	end)

	createBtn.MouseButton1Click:Connect(function()
		runExclusiveCommand(function()
			autoClickMasterActive = true
			syncOverlayVisibility()
			createMouse()
			notifyFeatureState("AUTO_CLICK", true)
		end)
	end)

	runAllBtn.MouseButton1Click:Connect(function()
		autoClickMasterActive = true
		syncOverlayVisibility()
		runAllMice()
		notifyFeatureState("AUTO_CLICK", true)
	end)

	stopAllBtn.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			commandLock = true
		end
	end)

	stopAllBtn.MouseButton1Click:Connect(function()
		stopAllMice()
		autoClickMasterActive = false
		syncOverlayVisibility()
		notifyFeatureState("AUTO_CLICK", false)
	end)

	UserInputService.InputBegan:Connect(function(input, gameProcessed)
		if listeningForHotkey then
			if input.UserInputType == Enum.UserInputType.Keyboard and input.KeyCode ~= Enum.KeyCode.Unknown then
				customHotkey = input.KeyCode
				listeningForHotkey = false
				refreshHotkeyButtonVisual()
			end
			return
		end

		if not gameProcessed and not UserInputService:GetFocusedTextBox() and input.UserInputType == Enum.UserInputType.Keyboard and input.KeyCode == customHotkey then
			runExclusiveCommand(function()
				hotkeySlowModeActive = not hotkeySlowModeActive
				for _, m in ipairs(mice) do
					if m and m.alive then
						m.timer = 0
					end
				end
				refreshHotkeyButtonVisual()
			end)
		end
	end)

	syncOverlayVisibility()
end

--================ ZOOM & RESPAWN MODULE (UNDER AUTO CLICK) ================
do
	local ZoomState = {
		stepDistance = Config.zoomStepDistance or 100, -- 1 to 1000m per scroll notch & fly speed scale
		zoomEnabled = false,                           -- free-fly zoom camera while character stays put
		zoomDistance = Config.zoomStepDistance or 100, -- forward offset from camera focus point
		yaw = 0,                                       -- horizontal angle (radians)
		pitch = 0,                                     -- vertical angle (radians)
		anchorPos = nil,                               -- free-moving camera focus point
		respawnDieEnabled = false,
		respawnChooseEnabled = false,
		chosenPos = nil,                               -- only latest chosen position
		lastAlivePos = nil,                            -- continuously tracked alive position
		lastDeathPos = nil,                            -- saved position when dying/resetting
		isApplyingRespawn = false,
		previewPos = nil,
	}

	local markerFolder = Instance.new("Folder")
	markerFolder.Name = "DarkminkRespawnMarkers"
	markerFolder.Parent = Workspace

	local function createMarkerPart(name, color3, transparency)
		local part = Instance.new("Part")
		part.Name = name
		part.Size = Vector3.new(4, 4, 4)
		part.Anchored = true
		part.CanCollide = false
		part.CanTouch = false
		part.CanQuery = false
		part.CastShadow = false
		part.Material = Enum.Material.Neon
		part.Color = color3
		part.Transparency = transparency or 0.25
		part.Parent = markerFolder

		local box = Instance.new("SelectionBox")
		box.Name = "Outline"
		box.Adornee = part
		box.Color3 = Color3.new(1, 1, 1)
		box.LineThickness = 0.06
		box.SurfaceTransparency = 0.7
		box.SurfaceColor3 = color3
		box.Parent = part

		local billboard = Instance.new("BillboardGui")
		billboard.Name = "DistTag"
		billboard.Adornee = part
		billboard.Size = UDim2.fromOffset(215, 34)
		billboard.StudsOffset = Vector3.new(0, 3.2, 0)
		billboard.AlwaysOnTop = true
		billboard.Parent = part

		local label = Instance.new("TextLabel")
		label.Size = UDim2.fromScale(1, 1)
		label.BackgroundColor3 = Color3.fromRGB(12, 18, 30)
		label.BackgroundTransparency = 0.25
		label.TextColor3 = Color3.new(1, 1, 1)
		label.TextStrokeTransparency = 0.2
		label.Font = Enum.Font.GothamBold
		label.TextSize = 11
		label.Text = ""
		label.Parent = billboard
		Instance.new("UICorner", label).CornerRadius = UDim.new(0, 6)

		return {
			part = part,
			label = label,
		}
	end

	local chosenMarker = createMarkerPart("ChosenRespawnMarker", Color3.fromRGB(255, 215, 0), 0.2)
	chosenMarker.part.Transparency = 1
	chosenMarker.label.Visible = false

	local zoomPreviewMarker = createMarkerPart("ZoomHoverMarker", Color3.fromRGB(255, 55, 190), 0.3)
	zoomPreviewMarker.part.Transparency = 1
	zoomPreviewMarker.label.Visible = false

	local function getCharacterParts(char)
		char = char or LocalPlayer.Character
		if not char then return nil, nil, nil end
		local hum = char:FindFirstChildOfClass("Humanoid")
		local root = char:FindFirstChild("HumanoidRootPart") or char:FindFirstChildWhichIsA("BasePart")
		return char, root, hum
	end

	local function getCurrentReferencePosition()
		local _, root = getCharacterParts()
		if root then
			return root.Position
		end
		if ZoomState.lastAlivePos then
			return ZoomState.lastAlivePos
		end
		if ZoomState.anchorPos then
			return ZoomState.anchorPos
		end
		local cam = Workspace.CurrentCamera
		return cam and cam.CFrame.Position or Vector3.zero
	end

	local function updateMarkersVisual()
		local refPos = getCurrentReferencePosition()

		if ZoomState.chosenPos then
			chosenMarker.part.Transparency = 0.2
			chosenMarker.part.Position = ZoomState.chosenPos
			chosenMarker.label.Visible = true
			local dist = math.floor((ZoomState.chosenPos - refPos).Magnitude + 0.5)
			chosenMarker.label.Text = "CHOSEN | " .. dist .. "m"
		else
			chosenMarker.part.Transparency = 1
			chosenMarker.label.Visible = false
		end

		if ZoomState.zoomEnabled and ZoomState.previewPos then
			zoomPreviewMarker.part.Transparency = 0.28
			zoomPreviewMarker.part.Position = ZoomState.previewPos
			zoomPreviewMarker.label.Visible = true
			local distToAim = math.floor((ZoomState.previewPos - refPos).Magnitude + 0.5)
			local viewDist = math.floor(ZoomState.zoomDistance + 0.5)
			zoomPreviewMarker.label.Text = "ZOOM: " .. viewDist .. "m | AIM: " .. distToAim .. "m"
		else
			zoomPreviewMarker.part.Transparency = 1
			zoomPreviewMarker.label.Visible = false
		end
	end

	local updateZoomUI = nil
	local getAimWorldPoint

	local function unanchorCharacterRoot()
		local _, root = getCharacterParts()
		if root then
			root.Anchored = false
		end
	end

	local function setZoomEnabled(enabled)
		local cam = Workspace.CurrentCamera
		if enabled then
			local _, root = getCharacterParts()
			ZoomState.anchorPos = root and root.Position or getCurrentReferencePosition()
			ZoomState.zoomDistance = math.clamp(ZoomState.stepDistance, 1, 5000)

			if root then
				root.Anchored = true
				root.AssemblyLinearVelocity = Vector3.zero
				root.AssemblyAngularVelocity = Vector3.zero
			end

			if cam then
				local look = cam.CFrame.LookVector
				ZoomState.yaw = math.atan2(-look.X, -look.Z)
				ZoomState.pitch = math.asin(math.clamp(look.Y, -0.99, 0.99))
				cam.CameraType = Enum.CameraType.Scriptable
			end

			ZoomState.zoomEnabled = true
			if getAimWorldPoint then
				ZoomState.previewPos = getAimWorldPoint()
			end
		else
			ZoomState.zoomEnabled = false
			ZoomState.previewPos = nil
			if zoomPreviewMarker and zoomPreviewMarker.part then
				zoomPreviewMarker.part.Transparency = 1
				zoomPreviewMarker.label.Visible = false
			end
			unanchorCharacterRoot()
			if cam then
				cam.CameraType = Enum.CameraType.Custom
			end
		end

		if updateZoomUI then
			updateZoomUI()
		end
		updateMarkersVisual()
		notifyFeatureState("ZOOM_CAMERA", ZoomState.zoomEnabled)
	end

	local function updateZoomFlight(dt)
		if not ZoomState.zoomEnabled or UserInputService:GetFocusedTextBox() then
			return
		end

		local rotCFrame = CFrame.fromEulerAnglesYXZ(ZoomState.pitch, ZoomState.yaw, 0)
		local forward = rotCFrame.LookVector
		local right = rotCFrame.RightVector
		local moveDir = Vector3.zero

		if UserInputService:IsKeyDown(Enum.KeyCode.W) then
			moveDir += forward
		end
		if UserInputService:IsKeyDown(Enum.KeyCode.S) then
			moveDir -= forward
		end
		if UserInputService:IsKeyDown(Enum.KeyCode.D) then
			moveDir += right
		end
		if UserInputService:IsKeyDown(Enum.KeyCode.A) then
			moveDir -= right
		end
		if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
			moveDir += Vector3.yAxis
		end
		if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) or UserInputService:IsKeyDown(Enum.KeyCode.RightControl) then
			moveDir -= Vector3.yAxis
		end

		if moveDir.Magnitude > 0 then
			moveDir = moveDir.Unit
			local flySpeed = math.max(30, ZoomState.stepDistance * 1.2)
			if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) or UserInputService:IsKeyDown(Enum.KeyCode.RightShift) then
				flySpeed *= 2.2
			end
			local base = ZoomState.anchorPos or getCurrentReferencePosition()
			ZoomState.anchorPos = base + moveDir * flySpeed * dt
		end
	end

	local function computeZoomCameraCFrame()
		local base = ZoomState.anchorPos or getCurrentReferencePosition()
		local rotCFrame = CFrame.fromEulerAnglesYXZ(ZoomState.pitch, ZoomState.yaw, 0)
		local lookDir = rotCFrame.LookVector
		local camPos = base + lookDir * ZoomState.zoomDistance
		return CFrame.lookAt(camPos, camPos + lookDir, Vector3.yAxis)
	end

	getAimWorldPoint = function()
		local cam = Workspace.CurrentCamera
		if not cam then return nil end

		local mouseLoc = UserInputService:GetMouseLocation()
		local ray = cam:ViewportPointToRay(mouseLoc.X, mouseLoc.Y)

		local params = RaycastParams.new()
		params.FilterType = Enum.RaycastFilterType.Exclude
		local exclude = { markerFolder }
		if LocalPlayer.Character then
			table.insert(exclude, LocalPlayer.Character)
		end
		params.FilterDescendantsInstances = exclude

		local result = Workspace:Raycast(ray.Origin, ray.Direction * 3000, params)
		if result then
			return result.Position + Vector3.new(0, 2, 0)
		end

		local dist = math.clamp(ZoomState.zoomDistance, 5, 1000)
		return ray.Origin + ray.Direction * dist
	end

	local function captureDeathPosition(char)
		local _, root = getCharacterParts(char)
		if root then
			ZoomState.lastDeathPos = root.Position
		elseif ZoomState.lastAlivePos then
			ZoomState.lastDeathPos = ZoomState.lastAlivePos
		end
	end

	local function teleportCharacterTo(pos)
		if not pos then return end
		ZoomState.isApplyingRespawn = true
		task.spawn(function()
			for _ = 1, 25 do
				local char, root, hum = getCharacterParts()
				if char and root and hum and hum.Health > 0 then
					root.Anchored = false
					char:PivotTo(CFrame.new(pos + Vector3.new(0, 3, 0)))
					root.AssemblyLinearVelocity = Vector3.zero
					root.AssemblyAngularVelocity = Vector3.zero
				end
				task.wait(0.05)
			end
			ZoomState.isApplyingRespawn = false
			updateMarkersVisual()
		end)
	end

	local function hookCharacter(char)
		if not char then return end
		local _, root, hum = getCharacterParts(char)
		if root then
			ZoomState.lastAlivePos = root.Position
		end

		if hum then
			hum.Died:Connect(function()
				captureDeathPosition(char)
			end)
		end

		char.Destroying:Connect(function()
			captureDeathPosition(char)
		end)
	end

	LocalPlayer.CharacterRemoving:Connect(function(char)
		captureDeathPosition(char)
	end)

	LocalPlayer.CharacterAdded:Connect(function(char)
		if ZoomState.zoomEnabled then
			ZoomState.zoomEnabled = false
			ZoomState.previewPos = nil
			if updateZoomUI then
				updateZoomUI()
			end
			notifyFeatureState("ZOOM_CAMERA", false)
		end

		hookCharacter(char)
		if ZoomState.isApplyingRespawn then return end

		if ZoomState.respawnDieEnabled and ZoomState.lastDeathPos then
			teleportCharacterTo(ZoomState.lastDeathPos)
		elseif ZoomState.respawnChooseEnabled and ZoomState.chosenPos then
			teleportCharacterTo(ZoomState.chosenPos)
		end
	end)

	if LocalPlayer.Character then
		hookCharacter(LocalPlayer.Character)
	end

	-- UI inside PageZoom
	local mainFrame = Instance.new("Frame")
	mainFrame.Name = "ZoomPanelCard"
	mainFrame.Size = UDim2.fromOffset(350, 325)
	mainFrame.Position = UDim2.fromOffset(12, 12)
	mainFrame.BackgroundColor3 = Color3.fromRGB(14, 21, 36)
	mainFrame.BorderSizePixel = 0
	mainFrame.Parent = PageZoom
	Instance.new("UICorner", mainFrame).CornerRadius = UDim.new(0, 10)
	registerMenuTransparencyTarget(mainFrame, 0)

	local stroke = Instance.new("UIStroke", mainFrame)
	stroke.Color = Color3.fromRGB(70, 165, 255)
	stroke.Thickness = 1.6

	local header = Instance.new("Frame")
	header.Size = UDim2.new(1, 0, 0, 38)
	header.BackgroundColor3 = Color3.fromRGB(24, 36, 58)
	header.BorderSizePixel = 0
	header.Parent = mainFrame
	Instance.new("UICorner", header).CornerRadius = UDim.new(0, 10)

	local titleLbl = Instance.new("TextLabel")
	titleLbl.Size = UDim2.new(1, -24, 1, 0)
	titleLbl.Position = UDim2.fromOffset(12, 0)
	titleLbl.BackgroundTransparency = 1
	titleLbl.Text = "ZOOM & RESPAWN PANEL"
	titleLbl.TextColor3 = Color3.fromRGB(115, 195, 255)
	titleLbl.Font = Enum.Font.GothamBold
	titleLbl.TextSize = 13
	titleLbl.TextXAlignment = Enum.TextXAlignment.Left
	titleLbl.Parent = header

	local body = Instance.new("Frame")
	body.Position = UDim2.fromOffset(10, 46)
	body.Size = UDim2.new(1, -20, 1, -56)
	body.BackgroundTransparency = 1
	body.Parent = mainFrame

	local stepCard = Instance.new("Frame")
	stepCard.Size = UDim2.new(1, 0, 0, 82)
	stepCard.Position = UDim2.fromOffset(0, 0)
	stepCard.BackgroundColor3 = Color3.fromRGB(22, 33, 52)
	stepCard.BorderSizePixel = 0
	stepCard.Parent = body
	Instance.new("UICorner", stepCard).CornerRadius = UDim.new(0, 8)

	local stepTitle = Instance.new("TextLabel")
	stepTitle.Size = UDim2.new(0.66, -8, 0, 24)
	stepTitle.Position = UDim2.fromOffset(8, 4)
	stepTitle.BackgroundTransparency = 1
	stepTitle.Text = "SCROLL STEP (1 - 1000m): " .. ZoomState.stepDistance .. "m"
	stepTitle.TextColor3 = Color3.fromRGB(130, 205, 255)
	stepTitle.Font = Enum.Font.GothamBold
	stepTitle.TextSize = 11
	stepTitle.TextXAlignment = Enum.TextXAlignment.Left
	stepTitle.Parent = stepCard

	local stepBox = Instance.new("TextBox")
	stepBox.Size = UDim2.new(0.30, 0, 0, 24)
	stepBox.Position = UDim2.new(0.68, 0, 0, 4)
	stepBox.BackgroundColor3 = Color3.fromRGB(12, 18, 30)
	stepBox.Text = tostring(ZoomState.stepDistance)
	stepBox.TextColor3 = Color3.fromRGB(120, 240, 165)
	stepBox.Font = Enum.Font.GothamBold
	stepBox.TextSize = 12
	stepBox.ClearTextOnFocus = false
	stepBox.Parent = stepCard
	Instance.new("UICorner", stepBox).CornerRadius = UDim.new(0, 5)

	local track = Instance.new("Frame")
	track.Size = UDim2.new(1, -16, 0, 8)
	track.Position = UDim2.fromOffset(8, 46)
	track.BackgroundColor3 = Color3.fromRGB(45, 60, 85)
	track.BorderSizePixel = 0
	track.Active = true
	track.Parent = stepCard
	Instance.new("UICorner", track).CornerRadius = UDim.new(1, 0)

	local initRatio = (ZoomState.stepDistance - 1) / 999
	local fill = Instance.new("Frame")
	fill.Size = UDim2.new(initRatio, 0, 1, 0)
	fill.BackgroundColor3 = Color3.fromRGB(55, 150, 245)
	fill.BorderSizePixel = 0
	fill.Parent = track
	Instance.new("UICorner", fill).CornerRadius = UDim.new(1, 0)

	local knob = Instance.new("Frame")
	knob.AnchorPoint = Vector2.new(0.5, 0.5)
	knob.Size = UDim2.fromOffset(16, 16)
	knob.Position = UDim2.new(initRatio, 0, 0.5, 0)
	knob.BackgroundColor3 = Color3.new(1, 1, 1)
	knob.BorderSizePixel = 0
	knob.Parent = track
	Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)

	local zoomInfoLbl = Instance.new("TextLabel")
	zoomInfoLbl.Size = UDim2.new(1, -16, 0, 16)
	zoomInfoLbl.Position = UDim2.fromOffset(8, 60)
	zoomInfoLbl.BackgroundTransparency = 1
	zoomInfoLbl.Text = "WASD + Space/Ctrl Fly | Drag & Scroll to zoom"
	zoomInfoLbl.TextColor3 = Color3.fromRGB(175, 195, 220)
	zoomInfoLbl.Font = Enum.Font.Gotham
	zoomInfoLbl.TextSize = 10
	zoomInfoLbl.TextXAlignment = Enum.TextXAlignment.Left
	zoomInfoLbl.Parent = stepCard

	local function setStepDistance(val)
		local num = tonumber(val)
		if not num then
			stepBox.Text = tostring(ZoomState.stepDistance)
			return
		end
		local clamped = math.clamp(math.floor(num + 0.5), 1, 1000)
		ZoomState.stepDistance = clamped
		Config.zoomStepDistance = clamped
		saveConfig()
		stepBox.Text = tostring(clamped)
		stepTitle.Text = "SCROLL STEP (1 - 1000m): " .. clamped .. "m"

		local ratio = (clamped - 1) / 999
		fill.Size = UDim2.new(ratio, 0, 1, 0)
		knob.Position = UDim2.new(ratio, 0, 0.5, 0)
	end

	do
		local draggingSlider = false
		local function applyX(x)
			local left = track.AbsolutePosition.X
			local width = math.max(1, track.AbsoluteSize.X)
			local ratio = math.clamp((x - left) / width, 0, 1)
			setStepDistance(1 + ratio * 999)
		end

		track.InputBegan:Connect(function(input)
			if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
				draggingSlider = true
				applyX(input.Position.X)
			end
		end)
		UserInputService.InputChanged:Connect(function(input)
			if draggingSlider and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
				applyX(input.Position.X)
			end
		end)
		UserInputService.InputEnded:Connect(function(input)
			if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
				draggingSlider = false
			end
		end)
	end

	stepBox.FocusLost:Connect(function()
		setStepDistance(stepBox.Text)
	end)

	local function makeToggleBtn(txt, yPos, bgOff)
		local b = Instance.new("TextButton")
		b.Size = UDim2.new(1, 0, 0, 38)
		b.Position = UDim2.fromOffset(0, yPos)
		b.BackgroundColor3 = bgOff or Color3.fromRGB(45, 58, 80)
		b.Text = txt
		b.TextColor3 = Color3.new(1, 1, 1)
		b.Font = Enum.Font.GothamBold
		b.TextSize = 12
		b.BorderSizePixel = 0
		b.Parent = body
		Instance.new("UICorner", b).CornerRadius = UDim.new(0, 7)
		return b
	end

	local zoomToggleBtn = makeToggleBtn("ZOOM CAMERA: OFF", 92, Color3.fromRGB(45, 58, 80))
	local respawnDieBtn = makeToggleBtn("RESPAM IN DIE PLACE: OFF", 138, Color3.fromRGB(45, 58, 80))
	local respawnChooseBtn = makeToggleBtn("RESPAM IN PLACE CHOOSE: OFF", 184, Color3.fromRGB(45, 58, 80))

	local statusLbl = Instance.new("TextLabel")
	statusLbl.Size = UDim2.new(1, 0, 0, 32)
	statusLbl.Position = UDim2.fromOffset(0, 228)
	statusLbl.BackgroundTransparency = 1
	statusLbl.Text = "Priority: RESPAM IN DIE PLACE > PLACE CHOOSE"
	statusLbl.TextColor3 = Color3.fromRGB(255, 200, 80)
	statusLbl.Font = Enum.Font.GothamBold
	statusLbl.TextSize = 10
	statusLbl.TextWrapped = true
	statusLbl.Parent = body

	updateZoomUI = function()
		zoomToggleBtn.Text = ZoomState.zoomEnabled and "ZOOM CAMERA: ON" or "ZOOM CAMERA: OFF"
		zoomToggleBtn.BackgroundColor3 = ZoomState.zoomEnabled and Color3.fromRGB(28, 145, 95) or Color3.fromRGB(45, 58, 80)
	end

	local function updateRespawnButtonsUI()
		respawnDieBtn.Text = ZoomState.respawnDieEnabled and "RESPAM IN DIE PLACE: ON" or "RESPAM IN DIE PLACE: OFF"
		respawnDieBtn.BackgroundColor3 = ZoomState.respawnDieEnabled and Color3.fromRGB(28, 145, 95) or Color3.fromRGB(45, 58, 80)

		respawnChooseBtn.Text = ZoomState.respawnChooseEnabled and "RESPAM IN PLACE CHOOSE: ON" or "RESPAM IN PLACE CHOOSE: OFF"
		respawnChooseBtn.BackgroundColor3 = ZoomState.respawnChooseEnabled and Color3.fromRGB(35, 120, 215) or Color3.fromRGB(45, 58, 80)

		if ZoomState.respawnDieEnabled and ZoomState.respawnChooseEnabled then
			statusLbl.Text = "Active: Both ON -> Priority RESPAM IN DIE PLACE"
		elseif ZoomState.respawnDieEnabled then
			statusLbl.Text = "Active: RESPAM IN DIE PLACE"
		elseif ZoomState.respawnChooseEnabled then
			statusLbl.Text = "Active: RESPAM IN PLACE CHOOSE (Latest click)"
		else
			statusLbl.Text = "Idle: Toggle Respawn options above"
		end
		updateMarkersVisual()
	end

	Actions.setZoomCamera = function(forceState)
		local target = (type(forceState) == "boolean") and forceState or (not ZoomState.zoomEnabled)
		setZoomEnabled(target)
	end

	Actions.setRespawnDiePlace = function(forceState)
		local target = (type(forceState) == "boolean") and forceState or (not ZoomState.respawnDieEnabled)
		ZoomState.respawnDieEnabled = target
		if ZoomState.respawnDieEnabled then
			captureDeathPosition(LocalPlayer.Character)
		end
		updateRespawnButtonsUI()
		notifyFeatureState("RESPAM_IN_DIE_PLACE", ZoomState.respawnDieEnabled)
	end

	Actions.setRespawnChoosePlace = function(forceState)
		local target = (type(forceState) == "boolean") and forceState or (not ZoomState.respawnChooseEnabled)
		ZoomState.respawnChooseEnabled = target
		updateRespawnButtonsUI()
		notifyFeatureState("RESPAM_IN_CHOOSE_PLACE", ZoomState.respawnChooseEnabled)
	end

	zoomToggleBtn.MouseButton1Click:Connect(function()
		Actions.setZoomCamera()
	end)

	respawnDieBtn.MouseButton1Click:Connect(function()
		Actions.setRespawnDiePlace()
	end)

	respawnChooseBtn.MouseButton1Click:Connect(function()
		Actions.setRespawnChoosePlace()
	end)

	local lookingAround = false
	local lastPointerPos = nil

	UserInputService.InputBegan:Connect(function(input, gameProcessed)
		if UserInputService:GetFocusedTextBox() then return end

		if ZoomState.zoomEnabled and (
			input.UserInputType == Enum.UserInputType.MouseButton2
			or input.UserInputType == Enum.UserInputType.MouseButton1
			or input.UserInputType == Enum.UserInputType.Touch
		) then
			lookingAround = true
			lastPointerPos = input.Position
		end

		if not gameProcessed and ZoomState.respawnChooseEnabled and input.UserInputType == Enum.UserInputType.MouseButton1 then
			local guisAtPos = PlayerGui:GetGuiObjectsAtPosition(input.Position.X, input.Position.Y)
			for _, g in ipairs(guisAtPos) do
				if g:IsDescendantOf(MasterGui)
					or g.Name == "DarkminkQuickKeyBarGui"
					or g.Name == "DarkminkAutoClickOverlayGui" then
					return
				end
			end

			local hitPos = getAimWorldPoint()
			if hitPos then
				ZoomState.chosenPos = hitPos
				updateMarkersVisual()
			end
		end
	end)

	UserInputService.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton2
			or input.UserInputType == Enum.UserInputType.MouseButton1
			or input.UserInputType == Enum.UserInputType.Touch then
			lookingAround = false
			lastPointerPos = nil
		end
	end)

	UserInputService.InputChanged:Connect(function(input)
		if not ZoomState.zoomEnabled then return end

		if input.UserInputType == Enum.UserInputType.MouseWheel then
			local deltaSteps = input.Position.Z
			ZoomState.zoomDistance = math.clamp(ZoomState.zoomDistance + (deltaSteps * ZoomState.stepDistance), 0, 5000)
			return
		end

		if lookingAround and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
			if lastPointerPos then
				local delta = input.Position - lastPointerPos
				ZoomState.yaw -= delta.X * 0.005
				ZoomState.pitch = math.clamp(ZoomState.pitch - delta.Y * 0.005, math.rad(-85), math.rad(85))
			end
			lastPointerPos = input.Position
		end
	end)

	RunService.Heartbeat:Connect(function()
		local _, root, hum = getCharacterParts()
		if root and hum and hum.Health > 0 then
			ZoomState.lastAlivePos = root.Position
		end
	end)

	RunService.Stepped:Connect(function()
		if not ZoomState.zoomEnabled then return end
		local _, root, hum = getCharacterParts()
		if root and hum and hum.Health > 0 then
			root.Anchored = true
			root.AssemblyLinearVelocity = Vector3.zero
			root.AssemblyAngularVelocity = Vector3.zero
		end
	end)

	RunService.RenderStepped:Connect(function(dt)
		local cam = Workspace.CurrentCamera
		if ZoomState.zoomEnabled and cam then
			updateZoomFlight(math.min(dt, 0.1))
			cam.CameraType = Enum.CameraType.Scriptable
			cam.CFrame = computeZoomCameraCFrame()
			ZoomState.previewPos = getAimWorldPoint()
			zoomInfoLbl.Text = "WASD+Space/Ctrl Fly | View: " .. math.floor(ZoomState.zoomDistance + 0.5) .. "m"
		else
			ZoomState.previewPos = nil
			zoomInfoLbl.Text = "WASD+Space/Ctrl Fly | Turn on ZOOM CAMERA"
		end

		updateMarkersVisual()
	end)

	updateZoomUI()
	updateRespawnButtonsUI()
end

--================ QUICK KEY PAGE + FLOATING VERTICAL BAR ================
do
	local QUICK_KEY_ITEMS = {
		{ id = "WALK_SPEED", label = "WALK SPEED", short = "SPEED", toggleFn = function() Actions.setWalkSpeed() end },
		{ id = "JUMP_POWER", label = "JUMP POWER", short = "JUMP", toggleFn = function() Actions.setJumpPower() end },
		{ id = "FLY", label = "FLY", short = "FLY", toggleFn = function() Actions.setFly() end },
		{ id = "INFINITY_JUMP", label = "INFINITY JUMP", short = "INF JUMP", toggleFn = function() Actions.setInfJump() end },
		{ id = "INVISIBILITY", label = "INVISIBILITY", short = "INVIS", toggleFn = function() Actions.setInvisible() end },
		{ id = "NO_CLIP", label = "NO CLIP", short = "NOCLIP", toggleFn = function() Actions.setNoClip() end },
		{ id = "HOTKEY_CLICK_TP", label = "HOTKEY+CLICK TO TP", short = "HOTKEY+TP", toggleFn = function() Actions.setCtrlClickTP() end },
		{ id = "CHANGE_PLAYER_TP", label = "CHANGE PLAYER TP", short = "NEXT TP", toggleFn = function() Actions.cycleChangePlayerTP() end },
		{ id = "START_STOP", label = "START/STOP", short = "START/STOP", toggleFn = function() Actions.toggleStartStopFollow() end },
		{ id = "FPS_BOOST", label = "FPS BOOST", short = "FPS BOOST", toggleFn = function() Actions.setFPSBoost() end },
		{ id = "WHITE_SCREEN", label = "WHITE SCREEN", short = "WHITE", toggleFn = function() Actions.setWhiteScreen() end },
		{ id = "AUTO_CLICK", label = "AUTO CLICK", short = "AUTO CLICK", toggleFn = function() Actions.setAutoClick() end },
		{ id = "RESPAM_IN_DIE_PLACE", label = "RESPAM IN DIE PLACE", short = "DIE PLACE", toggleFn = function() Actions.setRespawnDiePlace() end },
		{ id = "RESPAM_IN_CHOOSE_PLACE", label = "RESPAM IN CHOOSE PLACE", short = "CHOOSE PLACE", toggleFn = function() Actions.setRespawnChoosePlace() end },
		{ id = "ZOOM_CAMERA", label = "ZOOM CAMERA", short = "ZOOM CAM", toggleFn = function() Actions.setZoomCamera() end },
	}

	local itemById = {}
	for _, item in ipairs(QUICK_KEY_ITEMS) do
		itemById[item.id] = item
	end

	local QuickBarGui = Instance.new("ScreenGui")
	QuickBarGui.Name = "DarkminkQuickKeyBarGui"
	QuickBarGui.ResetOnSpawn = false
	QuickBarGui.IgnoreGuiInset = true
	QuickBarGui.DisplayOrder = 1005
	QuickBarGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	QuickBarGui.Parent = PlayerGui

	local QuickBarFrame = Instance.new("Frame")
	QuickBarFrame.Name = "QuickKeyVerticalBar"
	QuickBarFrame.Size = UDim2.fromOffset(152, 44)
	QuickBarFrame.Position = UDim2.new(
		Config.quickBarPos.xScale,
		Config.quickBarPos.xOffset,
		Config.quickBarPos.yScale,
		Config.quickBarPos.yOffset
	)
	QuickBarFrame.BackgroundColor3 = Color3.fromRGB(10, 20, 38)
	QuickBarFrame.BackgroundTransparency = 0.45
	QuickBarFrame.BorderSizePixel = 0
	QuickBarFrame.Active = true
	QuickBarFrame.Parent = QuickBarGui
	Instance.new("UICorner", QuickBarFrame).CornerRadius = UDim.new(0, 8)
	registerMenuTransparencyTarget(QuickBarFrame, 0.45)

	local quickStroke = Instance.new("UIStroke", QuickBarFrame)
	quickStroke.Color = Color3.fromRGB(65, 165, 255)
	quickStroke.Transparency = 0.25
	quickStroke.Thickness = 1.5

	QuickKeyScaleInstance = Instance.new("UIScale")
	QuickKeyScaleInstance.Name = "QuickKeyBarScale"
	QuickKeyScaleInstance.Scale = Config.quickKeyScale / 100
	QuickKeyScaleInstance.Parent = QuickBarFrame

	local barHeader = Instance.new("Frame")
	barHeader.Size = UDim2.new(1, 0, 0, 26)
	barHeader.BackgroundColor3 = Color3.fromRGB(16, 32, 58)
	barHeader.BackgroundTransparency = 0.35
	barHeader.BorderSizePixel = 0
	barHeader.Parent = QuickBarFrame
	Instance.new("UICorner", barHeader).CornerRadius = UDim.new(0, 8)

	local barTitle = Instance.new("TextLabel")
	barTitle.Size = UDim2.new(1, -32, 1, 0)
	barTitle.Position = UDim2.fromOffset(8, 0)
	barTitle.BackgroundTransparency = 1
	barTitle.Text = "QUICK KEY"
	barTitle.TextColor3 = Color3.fromRGB(95, 185, 255)
	barTitle.Font = Enum.Font.GothamBold
	barTitle.TextSize = 11
	barTitle.TextXAlignment = Enum.TextXAlignment.Left
	barTitle.Parent = barHeader

	local minusBtn = Instance.new("TextButton")
	minusBtn.Size = UDim2.fromOffset(20, 20)
	minusBtn.Position = UDim2.new(1, -24, 0, 3)
	minusBtn.BackgroundColor3 = Color3.fromRGB(25, 55, 95)
	minusBtn.BackgroundTransparency = 0.25
	minusBtn.Text = Config.quickBarMinimized and "+" or "-"
	minusBtn.TextColor3 = Color3.fromRGB(115, 195, 255)
	minusBtn.Font = Enum.Font.GothamBold
	minusBtn.TextSize = 14
	minusBtn.Parent = barHeader
	Instance.new("UICorner", minusBtn).CornerRadius = UDim.new(0, 4)

	local barItemsContainer = Instance.new("Frame")
	barItemsContainer.Position = UDim2.fromOffset(6, 30)
	barItemsContainer.Size = UDim2.new(1, -12, 0, 0)
	barItemsContainer.BackgroundTransparency = 1
	barItemsContainer.Visible = not Config.quickBarMinimized
	barItemsContainer.Parent = QuickBarFrame

	local barLayout = Instance.new("UIListLayout")
	barLayout.Padding = UDim.new(0, 5)
	barLayout.SortOrder = Enum.SortOrder.LayoutOrder
	barLayout.Parent = barItemsContainer

	do
		local draggingBar, barDragStart, barStartPos = false, nil, nil
		barHeader.InputBegan:Connect(function(input)
			if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
				draggingBar = true
				barDragStart = input.Position
				barStartPos = QuickBarFrame.Position
				input.Changed:Connect(function()
					if input.UserInputState == Enum.UserInputState.End then
						draggingBar = false
						Config.quickBarPos = {
							xScale = QuickBarFrame.Position.X.Scale,
							xOffset = QuickBarFrame.Position.X.Offset,
							yScale = QuickBarFrame.Position.Y.Scale,
							yOffset = QuickBarFrame.Position.Y.Offset,
						}
						saveConfig()
					end
				end)
			end
		end)
		UserInputService.InputChanged:Connect(function(input)
			if draggingBar and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
				local delta = input.Position - barDragStart
				QuickBarFrame.Position = UDim2.new(
					barStartPos.X.Scale,
					barStartPos.X.Offset + delta.X,
					barStartPos.Y.Scale,
					barStartPos.Y.Offset + delta.Y
				)
			end
		end)
	end

	local warningLabel = Instance.new("TextLabel")
	warningLabel.Name = "DuplicateHotkeyWarning"
	warningLabel.Size = UDim2.new(1, -24, 0, 26)
	warningLabel.Position = UDim2.new(0, 12, 1, -30)
	warningLabel.BackgroundTransparency = 1
	warningLabel.RichText = true
	warningLabel.TextColor3 = Color3.fromRGB(235, 75, 85)
	warningLabel.Font = Enum.Font.Gotham
	warningLabel.TextSize = 10
	warningLabel.TextXAlignment = Enum.TextXAlignment.Left
	warningLabel.TextWrapped = true
	warningLabel.TextTransparency = 1
	warningLabel.Visible = false
	warningLabel.ZIndex = 20
	warningLabel.Parent = PageQuickKey

	local fadeTween = nil
	local function showSubtleDuplicateWarning(dupKeysList, affectedLabels)
		if #dupKeysList == 0 then return end
		local titleErr = "Lỗi trùng hotkey ở: " .. table.concat(affectedLabels, ", ") .. " (" .. table.concat(dupKeysList, ", ") .. ")"
		warningLabel.Text = "<u>" .. titleErr .. "</u>"
		warningLabel.Visible = true
		warningLabel.TextTransparency = 0.1

		if fadeTween then
			fadeTween:Cancel()
		end
		task.delay(1.4, function()
			if not warningLabel or not warningLabel.Parent then return end
			fadeTween = TweenService:Create(
				warningLabel,
				TweenInfo.new(1.8, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
				{ TextTransparency = 1 }
			)
			fadeTween:Play()
			fadeTween.Completed:Connect(function(playbackState)
				if playbackState == Enum.PlaybackState.Completed then
					warningLabel.Visible = false
				end
			end)
		end)
	end

	local function checkDuplicateHotkeys(triggerFadeIfFound)
		local byKey = {}
		for _, item in ipairs(QUICK_KEY_ITEMS) do
			local hk = sanitizeKeyName(Config.hotkeys[item.id])
			if hk ~= "NONE" then
				byKey[hk] = byKey[hk] or {}
				table.insert(byKey[hk], item.label)
			end
		end

		local dupKeys = {}
		local affected = {}
		for hk, names in pairs(byKey) do
			if #names > 1 then
				table.insert(dupKeys, hk)
				for _, nm in ipairs(names) do
					table.insert(affected, nm)
				end
			end
		end

		if #dupKeys > 0 and triggerFadeIfFound then
			showSubtleDuplicateWarning(dupKeys, affected)
		end
		return #dupKeys > 0
	end

	local qkScroll = Instance.new("ScrollingFrame")
	qkScroll.Size = UDim2.new(1, -16, 1, -44)
	qkScroll.Position = UDim2.fromOffset(8, 8)
	qkScroll.BackgroundTransparency = 1
	qkScroll.BorderSizePixel = 0
	qkScroll.ScrollBarThickness = 5
	qkScroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
	qkScroll.CanvasSize = UDim2.new()
	qkScroll.Parent = PageQuickKey

	local qkLayout = Instance.new("UIListLayout", qkScroll)
	qkLayout.Padding = UDim.new(0, 6)
	qkLayout.SortOrder = Enum.SortOrder.LayoutOrder

	local rowRefs = {}
	local listeningItemId = nil
	local rebuildFloatingBar

	local function updateBarVisibilityAndSize()
		local activeCount = #Config.quickKeyOrder
		local contentHeight = activeCount > 0 and (activeCount * 28 + (activeCount - 1) * 5) or 0
		barItemsContainer.Size = UDim2.new(1, -12, 0, contentHeight)

		if activeCount == 0 then
			QuickBarFrame.Visible = false
			return
		end

		QuickBarFrame.Visible = true
		if Config.quickBarMinimized then
			barItemsContainer.Visible = false
			minusBtn.Text = "+"
			QuickBarFrame.Size = UDim2.fromOffset(152, 26)
		else
			barItemsContainer.Visible = true
			minusBtn.Text = "-"
			QuickBarFrame.Size = UDim2.fromOffset(152, 36 + contentHeight)
		end
	end

	minusBtn.MouseButton1Click:Connect(function()
		Config.quickBarMinimized = not Config.quickBarMinimized
		saveConfig()
		updateBarVisibilityAndSize()
	end)

	rebuildFloatingBar = function()
		for _, child in ipairs(barItemsContainer:GetChildren()) do
			if child:IsA("TextButton") then
				child:Destroy()
			end
		end

		for orderIndex, id in ipairs(Config.quickKeyOrder) do
			local item = itemById[id]
			if item and Config.quickKeyActive[id] then
				local hk = sanitizeKeyName(Config.hotkeys[id])
				local isFeatureOn = (FeatureStates[id] == true)
				local floatingBtn = Instance.new("TextButton")
				floatingBtn.Name = "QuickFloat_" .. id
				floatingBtn.LayoutOrder = orderIndex
				floatingBtn.Size = UDim2.new(1, 0, 0, 28)
				floatingBtn.BackgroundColor3 = isFeatureOn and Color3.fromRGB(22, 65, 115) or Color3.fromRGB(14, 28, 52)
				floatingBtn.BackgroundTransparency = 0.35
				floatingBtn.Text = item.short .. (hk ~= "NONE" and (" [" .. hk .. "]") or "")
				floatingBtn.TextColor3 = isFeatureOn and Color3.fromRGB(135, 215, 255) or Color3.fromRGB(85, 175, 255)
				floatingBtn.Font = Enum.Font.GothamBold
				floatingBtn.TextSize = 11
				floatingBtn.Parent = barItemsContainer
				Instance.new("UICorner", floatingBtn).CornerRadius = UDim.new(0, 6)

				floatingBtn.MouseButton1Click:Connect(function()
					if item.toggleFn then
						item.toggleFn()
					end
				end)
			end
		end

		updateBarVisibilityAndSize()
	end

	local function refreshQuickKeyRows()
		for _, item in ipairs(QUICK_KEY_ITEMS) do
			local refs = rowRefs[item.id]
			if refs then
				local isOn = Config.quickKeyActive[item.id] == true
				refs.stateBtn.Text = isOn and "ON" or "OFF"
				refs.stateBtn.BackgroundColor3 = isOn and Color3.fromRGB(25, 140, 85) or Color3.fromRGB(52, 62, 82)

				if listeningItemId == item.id then
					refs.hotkeyBtn.Text = "hotkey:..."
					refs.hotkeyBtn.BackgroundColor3 = Color3.fromRGB(175, 120, 25)
				else
					local hk = sanitizeKeyName(Config.hotkeys[item.id])
					refs.hotkeyBtn.Text = "hotkey:" .. hk
					refs.hotkeyBtn.BackgroundColor3 = Color3.fromRGB(28, 46, 74)
				end
			end
		end
		if updatePlayerHotkeyHeaderText then
			updatePlayerHotkeyHeaderText()
		end
	end

	local function setQuickKeyItemEnabled(id, enabled)
		Config.quickKeyActive[id] = enabled
		local nextOrder = {}
		for _, existingId in ipairs(Config.quickKeyOrder) do
			if existingId ~= id and Config.quickKeyActive[existingId] then
				table.insert(nextOrder, existingId)
			end
		end
		if enabled then
			table.insert(nextOrder, id)
		end
		Config.quickKeyOrder = nextOrder
		saveConfig()
		refreshQuickKeyRows()
		rebuildFloatingBar()
	end

	for idx, item in ipairs(QUICK_KEY_ITEMS) do
		local row = Instance.new("Frame")
		row.Name = "QuickRow_" .. item.id
		row.LayoutOrder = idx
		row.Size = UDim2.new(1, -6, 0, 34)
		row.BackgroundColor3 = Color3.fromRGB(18, 29, 48)
		row.BorderSizePixel = 0
		row.Parent = qkScroll
		Instance.new("UICorner", row).CornerRadius = UDim.new(0, 6)

		local nameLbl = Instance.new("TextLabel")
		nameLbl.Position = UDim2.fromOffset(10, 0)
		nameLbl.Size = UDim2.new(0.48, -10, 1, 0)
		nameLbl.BackgroundTransparency = 1
		nameLbl.Text = item.label
		nameLbl.TextColor3 = Color3.fromRGB(220, 232, 248)
		nameLbl.Font = Enum.Font.GothamBold
		nameLbl.TextSize = 10
		nameLbl.TextXAlignment = Enum.TextXAlignment.Left
		nameLbl.Parent = row

		local stateBtn = Instance.new("TextButton")
		stateBtn.Position = UDim2.new(0.49, 0, 0.15, 0)
		stateBtn.Size = UDim2.new(0.17, 0, 0.7, 0)
		stateBtn.BackgroundColor3 = Color3.fromRGB(52, 62, 82)
		stateBtn.Text = "OFF"
		stateBtn.TextColor3 = Color3.new(1, 1, 1)
		stateBtn.Font = Enum.Font.GothamBold
		stateBtn.TextSize = 11
		stateBtn.Parent = row
		Instance.new("UICorner", stateBtn).CornerRadius = UDim.new(0, 5)

		local hotkeyBtn = Instance.new("TextButton")
		hotkeyBtn.Position = UDim2.new(0.68, 0, 0.15, 0)
		hotkeyBtn.Size = UDim2.new(0.30, 0, 0.7, 0)
		hotkeyBtn.BackgroundColor3 = Color3.fromRGB(28, 46, 74)
		hotkeyBtn.Text = "hotkey:NONE"
		hotkeyBtn.TextColor3 = Color3.fromRGB(115, 195, 255)
		hotkeyBtn.Font = Enum.Font.GothamBold
		hotkeyBtn.TextSize = 10
		hotkeyBtn.Parent = row
		Instance.new("UICorner", hotkeyBtn).CornerRadius = UDim.new(0, 5)

		rowRefs[item.id] = { stateBtn = stateBtn, hotkeyBtn = hotkeyBtn }

		stateBtn.MouseButton1Click:Connect(function()
			local currentlyOn = Config.quickKeyActive[item.id] == true
			setQuickKeyItemEnabled(item.id, not currentlyOn)
		end)

		hotkeyBtn.MouseButton1Click:Connect(function()
			listeningItemId = item.id
			refreshQuickKeyRows()
		end)
	end

	UserInputService.InputBegan:Connect(function(input, gameProcessed)
		if listeningItemId then
			if input.UserInputType == Enum.UserInputType.Keyboard then
				local targetId = listeningItemId
				listeningItemId = nil
				if input.KeyCode == Enum.KeyCode.Backspace or input.KeyCode == Enum.KeyCode.Delete or input.KeyCode == Enum.KeyCode.Escape then
					Config.hotkeys[targetId] = "NONE"
				else
					local keyName = sanitizeKeyName(input.KeyCode.Name)
					Config.hotkeys[targetId] = keyName
				end
				saveConfig()
				refreshQuickKeyRows()
				rebuildFloatingBar()
				checkDuplicateHotkeys(true)
			end
			return
		end

		if gameProcessed or UserInputService:GetFocusedTextBox() then return end
		if input.UserInputType ~= Enum.UserInputType.Keyboard then return end

		local pressed = sanitizeKeyName(input.KeyCode.Name)
		if pressed == "NONE" then return end

		for _, item in ipairs(QUICK_KEY_ITEMS) do
			if sanitizeKeyName(Config.hotkeys[item.id]) == pressed then
				if item.toggleFn then
					item.toggleFn()
				end
			end
		end
	end)

	registerFeatureListener(function()
		rebuildFloatingBar()
	end)

	refreshQuickKeyRows()
	rebuildFloatingBar()
	checkDuplicateHotkeys(false)
end

-- Apply saved/initial TRANSPARENT MENU state after all menu frames are registered
applyTransparentMenuPercent(Config.transparentMenuPercent, true)

-- Start on CHARACTER tab
selectPage(PageCharacter)
print("[DARKMINK MEGA CONTROL PANEL] Full version with ZOOM & upgraded TP ready.")
