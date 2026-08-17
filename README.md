-- 👤 Stalker 4 - Final

local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local Lighting = game:GetService("Lighting")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local Debris = game:GetService("Debris")

local player = Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local hrp = char:WaitForChild("HumanoidRootPart")
local humanoid = char:WaitForChild("Humanoid")
local camera = Workspace.CurrentCamera

local IMAGE1 = "rbxassetid://101139774680573"
local IMAGE2 = "rbxassetid://94733115025990"
local SPAWN_SOUND = "rbxassetid://73171709370707"

local current = nil
local chaseMusic = nil
local shaking = false
local achievementGiven = false
local shakeConnection = nil
local alreadyDamaged = false
local spawnCount = 0
local MAX_SPAWNS = 2

local function caption(text)
	local MainUI = player:WaitForChild("PlayerGui"):WaitForChild("MainUI")
	local func = require(MainUI.Initiator.Main_Game)
	func.caption(text, true)
end

local function giveAchievement()
	if achievementGiven then return end
	achievementGiven = true

	local achievementGiver = loadstring(game:HttpGet(
		"https://raw.githubusercontent.com/RegularVynixu/Utilities/main/Doors/Custom%20Achievements/Source.lua"
	))()

	achievementGiver({
		Title = "Next time, he'll get you.",
		Desc = "You can't hide.",
		Reason = "survive your nightmare...",
		Image = "rbxassetid://128401329091126"
	})
end

local function startShake()
	if shaking then return end
	shaking = true

	shakeConnection = RunService.RenderStepped:Connect(function()
		if not shaking then return end
		camera.CFrame = camera.CFrame * CFrame.new(
			math.random(-10, 10) / 14,
			math.random(-10, 10) / 14,
			math.random(-4, 4) / 20
		)
	end)
end

local function stopShake()
	shaking = false
	if shakeConnection then
		shakeConnection:Disconnect()
		shakeConnection = nil
	end
end

local oldFogEnd, oldFogStart, oldFogColor, oldAmbient, oldBrightness

local function startDarkFog()
	oldFogEnd = Lighting.FogEnd
	oldFogStart = Lighting.FogStart
	oldFogColor = Lighting.FogColor
	oldAmbient = Lighting.Ambient
	oldBrightness = Lighting.Brightness

	Lighting.FogColor = Color3.new(0, 0, 0)
	Lighting.Ambient = Color3.fromRGB(15, 15, 15)

	TweenService:Create(Lighting, TweenInfo.new(1.2, Enum.EasingStyle.Quad), {
		FogEnd = 35,
		FogStart = 0,
		Brightness = 0.15
	}):Play()
end

local function endDarkFog()
	TweenService:Create(Lighting, TweenInfo.new(1.8, Enum.EasingStyle.Quad), {
		FogEnd = oldFogEnd or 1000,
		FogStart = oldFogStart or 0,
		Brightness = oldBrightness or 1,
		Ambient = oldAmbient or Color3.new(1, 1, 1),
		FogColor = oldFogColor or Color3.new(0.75, 0.75, 0.75)
	}):Play()
end

local function cleanup()
	stopShake()
	endDarkFog()

	if current then
		current:Destroy()
		current = nil
	end
	if chaseMusic then
		chaseMusic:Stop()
		chaseMusic:Destroy()
		chaseMusic = nil
	end
end

local function spawn()
	if current then return end
	if spawnCount >= MAX_SPAWNS then
		print("Stalker4 já apareceu 2 vezes nessa partida.")
		return
	end

	spawnCount = spawnCount + 1
	alreadyDamaged = false

	local part = Instance.new("Part")
	part.Name = "Stalker4"
	part.Size = Vector3.new(9, 12, 0.2)
	part.Transparency = 1
	part.Anchored = true
	part.CanCollide = false
	part.Parent = Workspace

	for _, face in pairs(Enum.NormalId:GetEnumItems()) do
		local d = Instance.new("Decal")
		d.Texture = IMAGE1
		d.Face = face
		d.Parent = part
	end

	part.CFrame = hrp.CFrame * CFrame.new(0, 3, 20)
	current = part

	caption("do not hide just run")

	chaseMusic = Instance.new("Sound", Workspace)
	chaseMusic.SoundId = SPAWN_SOUND
	chaseMusic.Volume = 3.5
	chaseMusic.PlaybackSpeed = 0.20
	chaseMusic.Looped = false
	chaseMusic:Play()

	task.spawn(function()
		while chaseMusic and chaseMusic.Parent do
			if not chaseMusic.IsPlaying then
				chaseMusic.TimePosition = 1.1
				chaseMusic:Play()
			end
			task.wait(0.08)
		end
	end)

	print("Stalker4 apareceu! (" .. spawnCount .. "/2)")

	-- Sempre te olhando
	task.spawn(function()
		while part.Parent do
			local root = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
			if root then
				part.CFrame = CFrame.new(part.Position, root.Position)
			end
			task.wait(0.03)
		end
	end)

	-- 4s → troca imagem + névoa + treme + persegue
	task.delay(4, function()
		if not part.Parent then return end

		for _, d in pairs(part:GetChildren()) do
			if d:IsA("Decal") then
				d.Texture = IMAGE2
			end
		end

		startDarkFog()
		startShake()

		local startTime = tick()

		while part.Parent and (tick() - startTime) < 20 do
			local root = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
			local hum = player.Character and player.Character:FindFirstChild("Humanoid")

			if root then
				local dir = (root.Position - part.Position)
				if dir.Magnitude > 0.5 then
					dir = dir.Unit
					local shakeOffset = Vector3.new(
						math.random(-3, 3) / 10,
						math.random(-3, 3) / 10,
						0
					)
					part.CFrame = CFrame.new(part.Position + dir * 10 * 0.05 + shakeOffset, root.Position)
				end

				-- Dano 60 → some na hora
				if not alreadyDamaged and (part.Position - root.Position).Magnitude < 8 then
					alreadyDamaged = true
					if hum then
						hum:TakeDamage(60)
					end
					print("Tomou 60 de dano → sumiu!")
					cleanup()
					giveAchievement()
					return
				end
			end
			task.wait(0.03)
		end

		-- Sobreviveu os 20s
		cleanup()
		giveAchievement()
		print("Stalker4 sumiu + conquista!")
	end)
end

-- Spawn aleatório BEM BEM RARO (mas aparece na partida)
task.spawn(function()
	task.wait(math.random(40, 90)) -- primeira chance depois de 40~90s
	while spawnCount < MAX_SPAWNS do
		if math.random(1, 3) == 1 then -- chance razoável de aparecer
			spawn()
		end
		task.wait(math.random(100, 180)) -- bem espaçado
	end
end)

player.Chatted:Connect(function(msg)
	if msg:lower() == "/stalker4" then
		spawn()
	end
end)

print("✅ Stalker4 Final!")
print("Máximo 2 vezes por partida | Use /stalker4")
