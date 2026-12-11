--[[
    Neymar Hub | TPS Street Soccer
    Reach Fix + Cor da Bola + Cor do Céu
]]

local ok, result = pcall(function()
    return loadstring(game:HttpGet("https://sirius.menu/rayfield"))()
end)
if not ok or not result then return end

local NeymarTheme = {
    TextColor = Color3.fromRGB(230, 255, 230),
    Background = Color3.fromRGB(8, 10, 8),
    Topbar = Color3.fromRGB(12, 20, 12),
    TabBackground = Color3.fromRGB(14, 18, 14),
    ElementBackground = Color3.fromRGB(16, 22, 16),
    SliderProgress = Color3.fromRGB(0, 200, 90),
    ToggleEnabled = Color3.fromRGB(0, 200, 90)
}

local Window = result:CreateWindow({
    Name = "Neymar Hub | Safe",
    Theme = NeymarTheme,
    KeySystem = false
})

local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")

local p = Players.LocalPlayer
local folder = Instance.new("Folder", Workspace)
folder.Name = "NeymarHubVisuals"

local function mkBox(color)
    local pt = Instance.new("Part")
    pt.Shape = Enum.PartType.Ball
    pt.Color = color
    pt.Material = Enum.Material.Neon
    pt.Transparency = 0.5
    pt.CanCollide = false
    pt.Anchored = true
    pt.Parent = folder
    return pt
end

local vLegL = mkBox(Color3.fromRGB(0, 255, 0))
local vLegR = mkBox(Color3.fromRGB(0, 150, 255))
local vHead = mkBox(Color3.fromRGB(255, 0, 255))
local vBall = mkBox(Color3.fromRGB(255, 255, 0))

pcall(function()
    if getgenv then getgenv().SecureMode = true end
    for _, obj in pairs(getgc(true)) do
        if type(obj) == "function" then
            local info = debug.getinfo(obj)
            if info and info.name and (info.name:find("Check") or info.name:find("Anti") or info.name:find("Ban")) then
                pcall(function() hookfunction(obj, function() return true end) end)
            end
        end
    end
end)

local S = {
    FLeg = false, RLeg = false, FHead = false, FBall = false,
    SFLeg = 3, SRLeg = 3, SFHead = 3, SFBall = 3,
    Visual = false,
    ReactDrible = false, ReactZagueiro = false, ReactGK = false,
    TouchOpt = false,
    AutoFollow = false, WalkSpeed = 23,
    MobileShift = false,
    BallSpeed = 1,
    BallShape = "Ball",
    BallColor = nil,
    SkyColor = nil,
    AutoDisable = true,
    AntiAfk = true,
    InfiniteTackle = false,
    SafeMode = true,
    AutoRemoveTextures = false
}

local function getBall()
    local tp = Workspace:FindFirstChild("TPSSystem")
    return tp and tp:FindFirstChild("TPS")
end

local function isBallInside(box, ball)
    if not box or not ball then return false end
    local v3 = box.CFrame:PointToObjectSpace(ball.Position)
    local v4 = box.Size * 0.5
    return math.abs(v3.X) <= v4.X and math.abs(v3.Y) <= v4.Y and math.abs(v3.Z) <= v4.Z
end

local nextTouchTime = 0
local function doKick(part, ball)
    if not part or not ball then return end
    
    if S.SafeMode then
        if tick() < nextTouchTime then return end
        nextTouchTime = tick() + math.random(20, 40) / 100
    else
        local cooldown = S.TouchOpt and 0.05 or 0.15
        if tick() - (nextTouchTime - cooldown) < cooldown then return end
        nextTouchTime = tick() + cooldown
    end

    pcall(firetouchinterest, part, ball, 0)
    pcall(firetouchinterest, part, ball, 1)
    
    if S.BallSpeed > 1 then
        pcall(function()
            local char = p.Character
            local hrp = char and char:FindFirstChild("HumanoidRootPart")
            if hrp then
                if ball:GetNetworkOwner() ~= p then
                    ball:SetNetworkOwner(p)
                end
                local dir = hrp.CFrame.LookVector
                ball.AssemblyLinearVelocity = (dir * 60 * S.BallSpeed) + Vector3.new(0, 20, 0)
            end
        end)
    end
end

local function forceTackle()
    local char = p.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return end

    for _, obj in ipairs(char:GetDescendants()) do
        if obj:IsA("NumberValue") or obj:IsA("IntValue") then
            local name = obj.Name:lower()
            if name:find("cooldown") or name:find("slide") or name:find("tackle") then
                obj.Value = 0
            end
        elseif obj:IsA("BoolValue") then
            local name = obj.Name:lower()
            if name:find("can") and (name:find("slide") or name:find("tackle")) then
                obj.Value = true
            end
        end
    end

    pcall(function()
        hum:ChangeState(Enum.HumanoidStateType.PlatformStanding)
    end)
end

-- FUNÇÕES DE COR
local function updateBallColor()
    if S.BallColor then
        local b = getBall()
        if b then
            b.Color = S.BallColor
            if b:IsA("MeshPart") then
                b.TextureID = "" -- Tira a textura pra cor pegar
            end
        end
    end
end

local function updateSkyColor()
    if S.SkyColor then
        Lighting.OutdoorAmbient = S.SkyColor
        Lighting.Ambient = S.SkyColor * 0.5 -- Um pouco mais escuro
        Lighting.FogColor = S.SkyColor
        
        -- Se tiver Atmosphere, muda a cor tbm
        local atm = Lighting:FindFirstChildOfClass("Atmosphere")
        if atm then
            atm.Color = S.SkyColor
        end
        
        -- Se tiver Sky, tenta limpar
        local sky = Lighting:FindFirstChildOfClass("Sky")
        if sky then
            sky.SkyboxBk = "" sky.SkyboxDn = "" sky.SkyboxFt = ""
            sky.SkyboxLf = "" sky.SkyboxRt = "" sky.SkyboxUp = ""
            sky.StarCount = 0
            sky.Clouds = false
        end
    end
end

-- BOTÃO MOBILE
local mobileGui = Instance.new("ScreenGui")
mobileGui.Name = "NeymarMobileTackle"
mobileGui.Parent = p:WaitForChild("PlayerGui")
mobileGui.ResetOnSpawn = false

local tackleBtn = Instance.new("TextButton")
tackleBtn.Size = UDim2.new(0, 60, 0, 60)
tackleBtn.Position = UDim2.new(1, -80, 0.7, 0)
tackleBtn.BackgroundColor3 = Color3.fromRGB(0, 120, 40)
tackleBtn.Text = "TACKLE"
tackleBtn.TextScaled = true
tackleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
tackleBtn.Font = Enum.Font.GothamBold
tackleBtn.Parent = mobileGui
local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0.5, 0)
corner.Parent = tackleBtn

tackleBtn.MouseButton1Click:Connect(function()
    if S.InfiniteTackle then forceTackle() end
end)

UserInputService.InputBegan:Connect(function(input, gp)
    if gp then return end
    if S.InfiniteTackle then
        if input.KeyCode == Enum.KeyCode.Q or input.KeyCode == Enum.KeyCode.LeftShift or input.KeyCode == Enum.KeyCode.LeftControl or input.KeyCode == Enum.KeyCode.ButtonX then
            forceTackle()
        end
    end
end)

local isMoving = true
local stoppedTime = 0

RunService.PreSimulation:Connect(function()
    local char = p.Character
    if not char then return end
    local b = getBall()
    if not b then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end

    if S.InfiniteTackle then
        for _, obj in ipairs(char:GetDescendants()) do
            if obj:IsA("NumberValue") or obj:IsA("IntValue") then
                local name = obj.Name:lower()
                if name:find("cooldown") or name:find("slide") or name:find("tackle") then
                    obj.Value = 0
                end
            elseif obj:IsA("BoolValue") then
                local name = obj.Name:lower()
                if name:find("can") and (name:find("slide") or name:find("tackle")) then
                    obj.Value = true
                end
            end
        end
    end

    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum then
        local speed = hum.MoveDirection.Magnitude
        if speed > 0.1 then
            isMoving = true
            stoppedTime = 0
        else
            isMoving = false
            stoppedTime = stoppedTime + 0.1
        end
    end

    local reachActive = true
    if S.AutoDisable and not isMoving and stoppedTime > 1.5 then
        reachActive = false
    end

    if reachActive then
        if S.FLeg and isBallInside(vLegL, b) then
            local l = char:FindFirstChild("Left Leg") or char:FindFirstChild("LeftLowerLeg")
            if l then doKick(l, b) end
        end
        if S.RLeg and isBallInside(vLegR, b) then
            local r = char:FindFirstChild("Right Leg") or char:FindFirstChild("RightLowerLeg")
            if r then doKick(r, b) end
        end
        if S.FHead and isBallInside(vHead, b) then
            local h = char:FindFirstChild("Head")
            if h then doKick(h, b) end
        end
        if S.FBall and isBallInside(vBall, b) then
            doKick(hrp, b)
        end
    end

    local dist = (hrp.Position - b.Position).Magnitude

    if S.ReactDrible and dist <= 12 and not (S.AutoDisable and not isMoving) then
        doKick(hrp, b)
    end

    if S.ReactZagueiro and dist <= 18 and not (S.AutoDisable and not isMoving) then
        for _, other in ipairs(Players:GetPlayers()) do
            if other ~= p and other.Character then
                local ohrp = other.Character:FindFirstChild("HumanoidRootPart")
                if ohrp and (other.Team ~= p.Team or p.Team == nil) then
                    local distToOpp = (ohrp.Position - b.Position).Magnitude
                    if distToOpp < dist and distToOpp < 12 then
                        doKick(hrp, b)
                        break
                    end
                end
            end
        end
    end

    if S.ReactGK and dist <= 25 and not (S.AutoDisable and not isMoving) then
        local bVel = b.AssemblyLinearVelocity
        local dirToMe = (hrp.Position - b.Position).Unit
        if bVel.Magnitude > 5 and bVel.Unit:Dot(dirToMe) > 0.3 then
            doKick(hrp, b)
        end
    end
end)

local shiftGui = Instance.new("ScreenGui")
shiftGui.Name = "NeymarShift"
shiftGui.Parent = p:WaitForChild("PlayerGui")
shiftGui.Enabled = false
local dot = Instance.new("Frame")
dot.Size = UDim2.new(0, 10, 0, 10)
dot.Position = UDim2.new(0.5, -5, 0.5, -5)
dot.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
dot.BackgroundTransparency = 0.3
dot.Parent = shiftGui
local dotCorner = Instance.new("UICorner")
dotCorner.CornerRadius = UDim.new(1, 0)
dotCorner.Parent = dot

Workspace.DescendantAdded:Connect(function(obj)
    if S.AutoRemoveTextures then
        task.defer(function()
            if obj and obj.Parent then
                if obj:IsA("Decal") or obj:IsA("Texture") then
                    obj.Transparency = 1
                elseif obj:IsA("MeshPart") then
                    obj.TextureID = ""
                    obj.Material = Enum.Material.SmoothPlastic
                elseif obj:IsA("BasePart") then
                    obj.Material = Enum.Material.SmoothPlastic
                elseif obj:IsA("SurfaceAppearance") then
                    obj:Destroy()
                elseif obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Beam") then
                    obj.Enabled = false
                end
            end
        end)
    end
end)

RunService.Heartbeat:Connect(function()
    local char = p.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hum then return end

    if S.AntiAfk then
        local vu = game:GetService("VirtualUser")
        vu:CaptureController()
        vu:ClickButton2(Vector2.new(0, 0))
    end

    local b = getBall()
    if b then
        if b:IsA("Part") then
            if S.BallShape == "Ball" then b.Shape = Enum.PartType.Ball
            elseif S.BallShape == "Block" then b.Shape = Enum.PartType.Block
            elseif S.BallShape == "Cylinder" then b.Shape = Enum.PartType.Cylinder
            elseif S.BallShape == "Wedge" then b.Shape = Enum.PartType.Wedge end
        end
        if S.BallColor then updateBallColor() end
    end

    if S.SkyColor then updateSkyColor() end

    if S.AutoFollow then
        local b = getBall()
        if b then
            hum:MoveTo(b.Position)
            hum.WalkSpeed = S.WalkSpeed
        end
    end

    if S.MobileShift then
        shiftGui.Enabled = true
        UserInputService.MouseBehavior = Enum.MouseBehavior.LockCenter
        hum.CameraOffset = Vector3.new(1.5, 0, 0)
        hum.AutoRotate = true
    else
        shiftGui.Enabled = false
        UserInputService.MouseBehavior = Enum.MouseBehavior.Default
        hum.CameraOffset = Vector3.new(0, 0, 0)
    end

    local ll = char:FindFirstChild("Left Leg") or char:FindFirstChild("LeftLowerLeg")
    local rl = char:FindFirstChild("Right Leg") or char:FindFirstChild("RightLowerLeg")
    local hd = char:FindFirstChild("Head")
    local hrp = char:FindFirstChild("HumanoidRootPart")

    if ll then
        vLegL.Size = Vector3.new(S.SFLeg, S.SFLeg, S.SFLeg)
        vLegL.CFrame = ll.CFrame
    end
    if rl then
        vLegR.Size = Vector3.new(S.SRLeg, S.SRLeg, S.SRLeg)
        vLegR.CFrame = rl.CFrame
    end
    if hd then
        vHead.Size = Vector3.new(S.SFHead, S.SFHead, S.SFHead)
        vHead.CFrame = hd.CFrame
    end
    if hrp then
        vBall.Size = Vector3.new(S.SFBall, S.SFBall, S.SFBall)
        vBall.CFrame = hrp.CFrame
    end

    if S.Visual then
        vLegL.Transparency = S.FLeg and 0.5 or 1
        vLegR.Transparency = S.RLeg and 0.5 or 1
        vHead.Transparency = S.FHead and 0.5 or 1
        vBall.Transparency = S.FBall and 0.5 or 1
    else
        vLegL.Transparency = 1
        vLegR.Transparency = 1
        vHead.Transparency = 1
        vBall.Transparency = 1
    end
end)

local function stealAvatar(username)
    task.spawn(function()
        local char = p.Character or p.CharacterAdded:Wait()
        local userId = Players:GetUserIdFromNameAsync(username)
        if not userId then return end
        
        for _, child in ipairs(char:GetChildren()) do
            if child:IsA("Accessory") or child:IsA("Shirt") or child:IsA("Pants") or child:IsA("ShirtGraphic") or child:IsA("BodyColors") or child:IsA("WrapLayer") or child:IsA("WrapDeform") or child:IsA("Clothing") or child:IsA("CharacterMesh") then
                child:Destroy()
            end
        end
        
        local success, appearance = pcall(function()
            return Players:GetCharacterAppearanceAsync(userId)
        end)
        
        if success and appearance then
            for _, child in ipairs(appearance:GetChildren()) do
                if child:IsA("Accessory") or child:IsA("Shirt") or child:IsA("Pants") or child:IsA("ShirtGraphic") or child:IsA("BodyColors") or child:IsA("WrapLayer") or child:IsA("WrapDeform") or child:IsA("Clothing") or child:IsA("CharacterMesh") then
                    child:Clone().Parent = char
                elseif child:IsA("Model") then
                    for _, subChild in ipairs(child:GetChildren()) do
                        if subChild:IsA("Accessory") or subChild:IsA("WrapLayer") then
                            subChild:Clone().Parent = char
                        end
                    end
                end
            end
            appearance:Destroy()
            result:Notify({Title = "Avatar Stolen", Content = "Avatar de " .. username .. " aplicado!", Duration = 4})
        end
    end)
end

-- UI
local homeTab = Window:CreateTab("Home", nil)
homeTab:CreateParagraph({Title = "Info", Content = "Neymar Hub (SAFE MODE)"})

local reachTab = Window:CreateTab("Reach", nil)
reachTab:CreateToggle({Name = "Mostrar Visual", CurrentValue = false, Callback = function(v) S.Visual = v end})
reachTab:CreateSection("Pés")
reachTab:CreateToggle({Name = "Pé Esquerdo", Callback = function(v) S.FLeg = v end})
reachTab:CreateSlider({Name = "Tamanho Pé Esquerdo", Range = {1, 20}, Increment = 1, CurrentValue = 3, Callback = function(v) S.SFLeg = v end})
reachTab:CreateToggle({Name = "Pé Direito", Callback = function(v) S.RLeg = v end})
reachTab:CreateSlider({Name = "Tamanho Pé Direito", Range = {1, 20}, Increment = 1, CurrentValue = 3, Callback = function(v) S.SRLeg = v end})
reachTab:CreateSection("Cabeça")
reachTab:CreateToggle({Name = "Cabeça", Callback = function(v) S.FHead = v end})
reachTab:CreateSlider({Name = "Tamanho Cabeça", Range = {1, 20}, Increment = 1, CurrentValue = 3, Callback = function(v) S.SFHead = v end})
reachTab:CreateSection("Raiz (HRP)")
reachTab:CreateToggle({Name = "Raiz", Callback = function(v) S.FBall = v end})
reachTab:CreateSlider({Name = "Tamanho Raiz", Range = {1, 20}, Increment = 1, CurrentValue = 3, Callback = function(v) S.SFBall = v end})

local reactTab = Window:CreateTab("React", nil)
reactTab:CreateToggle({Name = "React Driblar", Callback = function(v) S.ReactDrible = v end})
reactTab:CreateToggle({Name = "React Zagueiro", Callback = function(v) S.ReactZagueiro = v end})
reactTab:CreateToggle({Name = "React Goleiro", Callback = function(v) S.ReactGK = v end})

local ballTab = Window:CreateTab("Ball", nil)
ballTab:CreateSection("Personalização da Bola")
ballTab:CreateDropdown({Name = "Formato", Options = {"Ball", "Block", "Cylinder", "Wedge"}, CurrentOption = {"Ball"}, Callback = function(opt) S.BallShape = opt[1] end})
ballTab:CreateColorPicker({Name = "Cor da Bola", Color = Color3.fromRGB(255, 255, 255), Callback = function(v) S.BallColor = v; updateBallColor() end})
ballTab:CreateSection("Velocidade (Perigoso)")
ballTab:CreateSlider({
    Name = "Velocidade da Bola", 
    Range = {1, 50}, Increment = 1, CurrentValue = 1, 
    Callback = function(v) S.BallSpeed = v end
})
ballTab:CreateParagraph({Title = "Aviso", Content = "Velocidade acima de 3 é quase certo de tomar ban. Vai de você."})

-- ABA VISUAL (COR DO CÉU)
local visualTab = Window:CreateTab("Visual", nil)
visualTab:CreateSection("Alterar Céu")
visualTab:CreateColorPicker({
    Name = "Cor do Céu", 
    Color = Color3.fromRGB(0, 150, 255), 
    Callback = function(v) 
        S.SkyColor = v
        updateSkyColor()
    end
})
visualTab:CreateButton({
    Name = "Resetar Cor do Céu",
    Callback = function()
        S.SkyColor = nil
        Lighting.OutdoorAmbient = Color3.fromRGB(128, 128, 128)
        Lighting.Ambient = Color3.fromRGB(128, 128, 128)
        Lighting.FogColor = Color3.fromRGB(192, 192, 192)
        local atm = Lighting:FindFirstChildOfClass("Atmosphere")
        if atm then atm.Color = Color3.fromRGB(199, 199, 199) end
        result:Notify({Title = "Céu", Content = "Céu restaurado (re-entrar para texturas originais).", Duration = 3})
    end
})

local moveTab = Window:CreateTab("Movement", nil)
moveTab:CreateToggle({Name = "Auto Seguir Bola", Callback = function(v) S.AutoFollow = v end})
moveTab:CreateSlider({Name = "WalkSpeed (Padrão 23)", Range = {16, 40}, Increment = 1, CurrentValue = 23, Callback = function(v) S.WalkSpeed = v end})
moveTab:CreateToggle({Name = "Mobile Shift Lock", Callback = function(v) S.MobileShift = v end})

local tackleTab = Window:CreateTab("Tackle", nil)
tackleTab:CreateSection("Carrinho")
tackleTab:CreateToggle({Name = "Carrinho Infinito", Callback = function(v) S.InfiniteTackle = v end})
tackleTab:CreateButton({Name = "Dar Carrinho (Forçar)", Callback = function() forceTackle() end})
tackleTab:CreateParagraph({Title = "Info", Content = "Botão na tela (Mobile) ou Botão X (Console). PC: Q, Shift ou Ctrl."})

-- ABA OTIMIZAÇÃO
local fpsTab = Window:CreateTab("Otimização", nil)
fpsTab:CreateSection("FPS Boost")
fpsTab:CreateButton({
    Name = "Ativar FPS Boost (Low Graphics)",
    Callback = function()
        if setfflag then
            pcall(function()
                setfflag("DFIntDebugFRMQualityLevelOverride", "1")
                setfflag("FIntRenderShadowIntensity", "0")
                setfflag("FIntRenderLocalShadowIntensity", "0")
                setfflag("FIntRenderShadowmapBias", "-1")
                setfflag("DFIntMaxFrameBufferSize", "1")
                setfflag("FFlagDebugForceLowGraphics", "True")
   
