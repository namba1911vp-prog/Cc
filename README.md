# Cclocal Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local ProximityPromptService = game:GetService("ProximityPromptService")

local player = Players.LocalPlayer
local mouse = player:GetMouse()

local character
local humanoid
local root

local function setupCharacter(char)
	character = char
	humanoid = char:WaitForChild("Humanoid")
	root = char:WaitForChild("HumanoidRootPart")
end

setupCharacter(player.Character or player.CharacterAdded:Wait())

player.CharacterAdded:Connect(setupCharacter)

--==================================================
-- GUI
--==================================================

local gui = Instance.new("ScreenGui")
gui.Name = "TestMenu"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local menuButton = Instance.new("TextButton")
menuButton.Size = UDim2.fromOffset(65, 30)
menuButton.Position = UDim2.fromOffset(15, 15)
menuButton.Text = "MENU"
menuButton.TextSize = 14
menuButton.Parent = gui

local frame = Instance.new("Frame")
frame.Size = UDim2.fromOffset(270, 500)
frame.Position = UDim2.new(0.5, -135, 0.5, -250)
frame.Parent = gui

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 35)
title.Text = "TEST MENU"
title.TextSize = 18
title.Parent = frame

--==================================================
-- HELPER BUTTON
--==================================================

local y = 45

local function makeButton(text)
	local b = Instance.new("TextButton")
	b.Size = UDim2.new(1, -20, 0, 35)
	b.Position = UDim2.fromOffset(10, y)
	b.Text = text .. ": OFF"
	b.TextSize = 14
	b.Parent = frame

	y += 40

	return b
end

--==================================================
-- SPEED
--==================================================

local speedBox = Instance.new("TextBox")
speedBox.Size = UDim2.new(1, -20, 0, 35)
speedBox.Position = UDim2.fromOffset(10, y)
speedBox.Text = "16"
speedBox.PlaceholderText = "Speed"
speedBox.TextSize = 14
speedBox.Parent = frame

y += 40

local speedButton = Instance.new("TextButton")
speedButton.Size = UDim2.new(1, -20, 0, 35)
speedButton.Position = UDim2.fromOffset(10, y)
speedButton.Text = "APPLY SPEED"
speedButton.Parent = frame

y += 40

speedButton.MouseButton1Click:Connect(function()
	local speed = tonumber(speedBox.Text)

	if speed and humanoid then
		humanoid.WalkSpeed = speed
	end
end)

--==================================================
-- LOOP SPEED
--==================================================

local loopSpeedButton = makeButton("LOOP SPEED")
local loopSpeed = false

loopSpeedButton.MouseButton1Click:Connect(function()
	loopSpeed = not loopSpeed

	loopSpeedButton.Text =
		loopSpeed and "LOOP SPEED: ON" or "LOOP SPEED: OFF"
end)

RunService.Heartbeat:Connect(function()
	if loopSpeed and humanoid then
		local speed = tonumber(speedBox.Text)

		if speed then
			humanoid.WalkSpeed = speed
		end
	end
end)

--==================================================
-- RAGDOLL
--==================================================

local ragdollButton = makeButton("RAGDOLL")
local ragdoll = false

ragdollButton.MouseButton1Click:Connect(function()
	ragdoll = not ragdoll

	if humanoid then
		humanoid.PlatformStand = ragdoll
	end

	ragdollButton.Text =
		ragdoll and "RAGDOLL: ON" or "RAGDOLL: OFF"
end)

--==================================================
-- RESET
--==================================================

local resetButton = Instance.new("TextButton")
resetButton.Size = UDim2.new(1, -20, 0, 35)
resetButton.Position = UDim2.fromOffset(10, y)
resetButton.Text = "RESET"
resetButton.Parent = frame

y += 40

resetButton.MouseButton1Click:Connect(function()
	if humanoid then
		humanoid.Health = 0
	end
end)

--==================================================
-- SKIP CHẠM
--==================================================

local skipButton = makeButton("SKIP CHẠM")
local instantInteract = false

skipButton.MouseButton1Click:Connect(function()
	instantInteract = not instantInteract

	skipButton.Text =
		instantInteract and "SKIP CHẠM: ON"
		or "SKIP CHẠM: OFF"
end)

ProximityPromptService.PromptButtonHoldBegan:Connect(function(prompt, triggeringPlayer)
	if instantInteract
		and triggeringPlayer == player
		and typeof(fireproximityprompt) == "function" then

		fireproximityprompt(prompt)
	end
end)

--==================================================
-- INFINITE JUMP
--==================================================

local infJumpButton = makeButton("INF JUMP")
local infJump = false

infJumpButton.MouseButton1Click:Connect(function()
	infJump = not infJump

	infJumpButton.Text =
		infJump and "INF JUMP: ON" or "INF JUMP: OFF"
end)

UIS.JumpRequest:Connect(function()
	if infJump and humanoid then
		humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
	end
end)

--==================================================
-- NOCLIP
--==================================================

local noclipButton = makeButton("NOCLIP")
local noclip = false

noclipButton.MouseButton1Click:Connect(function()
	noclip = not noclip

	noclipButton.Text =
		noclip and "NOCLIP: ON" or "NOCLIP: OFF"
end)

RunService.Stepped:Connect(function()
	if noclip and character then
		for _, v in ipairs(character:GetDescendants()) do
			if v:IsA("BasePart") then
				v.CanCollide = false
			end
		end
	end
end)

--==================================================
-- FLY
--==================================================

local flyButton = makeButton("FLY")
local fly = false
local flySpeed = 60
local flyConnection

local function stopFly()
	fly = false

	if flyConnection then
		flyConnection:Disconnect()
		flyConnection = nil
	end

	if root then
		root.AssemblyLinearVelocity = Vector3.zero
	end
end

local function startFly()
	if not root then return end

	fly = true

	flyConnection = RunService.RenderStepped:Connect(function()
		if not fly or not root or not root.Parent then
			stopFly()
			return
		end

		local camera = workspace.CurrentCamera
		local direction = Vector3.zero

		if UIS:IsKeyDown(Enum.KeyCode.W) then
			direction += camera.CFrame.LookVector
		end

		if UIS:IsKeyDown(Enum.KeyCode.S) then
			direction -= camera.CFrame.LookVector
		end

		if UIS:IsKeyDown(Enum.KeyCode.A) then
			direction -= camera.CFrame.RightVector
		end

		if UIS:IsKeyDown(Enum.KeyCode.D) then
			direction += camera.CFrame.RightVector
		end

		if UIS:IsKeyDown(Enum.KeyCode.Space) then
			direction += Vector3.yAxis
		end

		if UIS:IsKeyDown(Enum.KeyCode.LeftControl) then
			direction -= Vector3.yAxis
		end

		if direction.Magnitude > 0 then
			direction = direction.Unit * flySpeed
		end

		root.AssemblyLinearVelocity = direction
	end)
end

flyButton.MouseButton1Click:Connect(function()
	fly = not fly

	if fly then
		flyButton.Text = "FLY: ON"
		startFly()
	else
		flyButton.Text = "FLY: OFF"
		stopFly()
	end
end)

--==================================================
-- TELEPORT TOOL
--==================================================

local tpButton = makeButton("TELEPORT TOOL")
local tpEnabled = false

tpButton.MouseButton1Click:Connect(function()
	tpEnabled = not tpEnabled

	tpButton.Text =
		tpEnabled
		and "TELEPORT TOOL: ON"
		or "TELEPORT TOOL: OFF"
end)

mouse.Button1Down:Connect(function()
	if not tpEnabled then return end
	if not root then return end

	local hit = mouse.Hit

	if hit then
		root.CFrame = CFrame.new(
			hit.Position + Vector3.new(0, 3, 0)
		)
	end
end)

--==================================================
-- MENU ON/OFF
--==================================================

menuButton.MouseButton1Click:Connect(function()
	frame.Visible = not frame.Visible
end)

--==================================================
-- RESPAWN RESET
--==================================================

player.CharacterAdded:Connect(function(char)
	task.wait(0.2)

	character = char
	humanoid = char:WaitForChild("Humanoid")
	root = char:WaitForChild("HumanoidRootPart")

	ragdoll = false
	noclip = false
	fly = false

	ragdollButton.Text = "RAGDOLL: OFF"
	noclipButton.Text = "NOCLIP: OFF"
	flyButton.Text = "FLY: OFF"
end)
