-- ============================================
--        XENON MOD v20  [OTIMIZADO]
--        UI estilo Index Hub
--        - ESP desaparece ao desativar ✓
--        - Aba "Ferramentas" com Clogs, LojaDeArmasGUI, FardamentosGUI ✓
--        - Chat Logs melhorado (busca por texto E pessoa) ✓
--        - Suporte Mobile completo ✓
--        - Aimbot no mobile (GunUI > MobileButtons > Fire) ✓
--        - Minimizar vira bolinha, clica pra restaurar ✓
-- ============================================

-- ============================================
--  CLEANUP
-- ============================================
do
    if _G.XenonThreads then
        for _, t in ipairs(_G.XenonThreads) do pcall(task.cancel, t) end
    end
    _G.XenonThreads = {}
    if _G.XenonConnections then
        for _, c in ipairs(_G.XenonConnections) do pcall(function() c:Disconnect() end) end
    end
    _G.XenonConnections = {}

    local guiNames = {"XenonGui","XenonChatLogs","XenonMiniBall"}
    local function LimparGuis(parent)
        if not parent then return end
        for _, name in ipairs(guiNames) do
            local old = parent:FindFirstChild(name)
            if old then pcall(function() old:Destroy() end) end
        end
    end
    pcall(function() LimparGuis(game:GetService("CoreGui")) end)
    pcall(function() if typeof(gethui)=="function" then LimparGuis(gethui()) end end)
    pcall(function()
        local pg = game:GetService("Players").LocalPlayer:FindFirstChildOfClass("PlayerGui")
        if pg then LimparGuis(pg) end
    end)

    for _, obj in pairs(workspace:GetChildren()) do
        if obj:IsA("Highlight") and obj.Name == "XenonESP_HL" then pcall(function() obj:Destroy() end) end
        if obj:IsA("SelectionBox") and obj.Name == "XenonBox" then pcall(function() obj:Destroy() end) end
    end
    for _, p in pairs(game:GetService("Players"):GetPlayers()) do
        if p.Character then
            local head = p.Character:FindFirstChild("Head")
            if head then
                local bb = head:FindFirstChild("XenonESP_BB")
                if bb then pcall(function() bb:Destroy() end) end
            end
        end
    end

    _G.Aimbot  = false
    _G.ESP     = false
    _G.Tracer  = false
    if _G._XenonTracerLines then
        for _, ln in pairs(_G._XenonTracerLines) do pcall(function() ln:Remove() end) end
        _G._XenonTracerLines = nil
    end
    _G._XenonTracerExecID = nil
    _G.AntiAFK = true
    _G.Fly     = false
    _G.NoClip  = false
end

local function RegThread(t) table.insert(_G.XenonThreads, t); return t end
local function RegConn(c) table.insert(_G.XenonConnections, c); return c end

-- ============================================
--  SERVIÇOS + DETECÇÃO MOBILE
-- ============================================
local Players    = game:GetService("Players")
local LP         = Players.LocalPlayer
local UIS        = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenSvc   = game:GetService("TweenService")
local Camera     = workspace.CurrentCamera
local Lighting   = game:GetService("Lighting")
local InsertSvc  = game:GetService("InsertService")

local isMobile = UIS.TouchEnabled and not UIS.KeyboardEnabled

local AIMBOT_RADIUS = 250
local AIMBOT_SMOOTH = 0.25
local TOGGLE_KEY    = Enum.KeyCode.K

-- ============================================
--  ANTI-AFK
-- ============================================
local function EnviarAtivo()
    pcall(function()
        local vu = game:GetService("VirtualUser")
        vu:Button2Down(Vector2.new(0,0), Camera.CFrame)
        task.wait(0.05)
        vu:Button2Up(Vector2.new(0,0), Camera.CFrame)
    end)
    pcall(function()
        local afkEv = game:GetService("ReplicatedStorage"):FindFirstChild("AFKEvent")
        if afkEv and afkEv:IsA("RemoteEvent") then afkEv:FireServer(false) end
    end)
end

RegThread(task.spawn(function() task.wait(0.5); EnviarAtivo() end))
RegThread(task.spawn(function()
    while true do task.wait(4); if _G.AntiAFK then EnviarAtivo() end end
end))
RegConn(LP.Idled:Connect(function()
    if not _G.AntiAFK then return end
    for i = 1, 5 do EnviarAtivo(); task.wait(0.2) end
end))
RegConn(UIS.WindowFocusReleased:Connect(function()
    if _G.AntiAFK then EnviarAtivo() end
end))

-- ============================================
--  FORCEFIELD / MATERIAL WATCHER
-- ============================================
local charSpawnTime = 0
local materialConns = {}
local function LimparConexoesMaterial()
    for _, c in pairs(materialConns) do pcall(function() c:Disconnect() end) end
    materialConns = {}
end
local function MonitorarMaterial(part)
    local mat0 = part.Material ~= Enum.Material.ForceField and part.Material or Enum.Material.SmoothPlastic
    local c = part:GetPropertyChangedSignal("Material"):Connect(function()
        if part.Material == Enum.Material.ForceField then pcall(function() part.Material = mat0 end)
        else mat0 = part.Material end
    end)
    table.insert(materialConns, c)
end
local function ConectarCharWatcher(char)
    LimparConexoesMaterial()
    for _, obj in pairs(char:GetDescendants()) do
        if obj:IsA("BasePart") then MonitorarMaterial(obj) end
    end
    local dc = char.DescendantAdded:Connect(function(obj)
        if obj:IsA("BasePart") then task.defer(function() if obj and obj.Parent then MonitorarMaterial(obj) end end) end
        if obj:IsA("ForceField") then
            task.defer(function()
                if tick()-charSpawnTime > 4 then pcall(function() if obj and obj.Parent then obj:Destroy() end end) end
            end)
        end
        task.defer(function()
            if not obj or not obj.Parent then return end
            pcall(function()
                local n = obj.Name:lower()
                if n:find("afk") and not obj:IsA("BasePart") then obj:Destroy()
                elseif obj:IsA("Highlight") and obj.Name ~= "XenonESP_HL" then obj:Destroy() end
            end)
        end)
    end)
    table.insert(materialConns, dc)
end

RegConn(workspace.DescendantAdded:Connect(function(obj)
    local char = LP.Character; if not char then return end
    pcall(function()
        if obj:IsA("SelectionBox") and obj.Name ~= "XenonBox" then
            local ad = obj.Adornee; if not ad then return end
            local root = ad
            for _ = 1, 5 do
                if root == char then obj:Destroy(); return end
                if not root.Parent then break end
                root = root.Parent
            end
        end
    end)
end))

RegThread(task.spawn(function()
    charSpawnTime = tick()
    if LP.Character then ConectarCharWatcher(LP.Character) end
    LP.CharacterAdded:Connect(function(char)
        charSpawnTime = tick(); task.wait(0.3)
        ConectarCharWatcher(char); EnviarAtivo()
    end)
end))

-- ============================================
--  MAPA
-- ============================================
local semSombra  = false
local semTextura = false

local VEGETATION_NAMES = {"arvore","árvore","pinheiro","palmeira","arbusto","mato","grama","galho","folha","tronco","raiz","vegetacao","vegetação","samambaio","cacto","cogumelo","planta","mata","floresta","tree","pine","oak","palm","bush","shrub","leaf","foliage","plant","flower","bamboo","cedar","birch","spruce","trunk","log","grass","branch","fern","weed","hedge","root","bark","stump","mushroom","cactus","ivy","vine","reed","willow","maple"}
local BLACKLIST_NAMES = {"ak","m4","m16","mp5","mp9","awp","sniper","pistol","rifle","shotgun","gun","weapon","arma","faca","knife","grenade","bomb","car","vehicle","carro","moto","bike","truck","plane","helicopter","boat","npc","enemy","inimigo","boss","spawn","door","porta","wall","parede","fence","building","predio","casa","house","shop","lamp","sign","barrel","crate","container","trash","bench","chair","mesa","table","engine","pipe","cable","corpo","body","character","player","humanoid","rig","tool"}

local function NomeContemPalavra(nome, lista)
    local n = nome:lower()
    for _, w in ipairs(lista) do if n:find(w,1,true) then return true end end
    return false
end
local function ContarMeshes(model)
    local count = 0
    for _, obj in pairs(model:GetDescendants()) do
        if obj:IsA("MeshPart") or obj:IsA("SpecialMesh") then
            count = count + 1
            if count >= 2 then return count end
        end
    end
    return count
end
local _vegCharSet = {}
local function EhVegetacao(obj)
    if not obj:IsA("Model") then return false end
    if _vegCharSet[obj] then return false end
    if LP.Character == obj then return false end
    local nome = obj.Name
    if NomeContemPalavra(nome, BLACKLIST_NAMES) then return false end
    if NomeContemPalavra(nome, VEGETATION_NAMES) then return true end
    local nL = nome:lower()
    if nL == "model" or nL == "modelo" or nL == "" then return ContarMeshes(obj) >= 2 end
    return false
end

local function RemoverArvores()
    task.spawn(function()
        _vegCharSet = {}
        for _, p in pairs(Players:GetPlayers()) do if p.Character then _vegCharSet[p.Character] = true end end
        local removed = 0
        local function tentarRemover(obj)
            if EhVegetacao(obj) then pcall(function() obj:Destroy() end); removed = removed + 1; if removed % 20 == 0 then task.wait() end end
        end
        for _, obj in pairs(workspace:GetChildren()) do
            tentarRemover(obj); task.wait()
            if (obj:IsA("Folder") or obj:IsA("Model")) and obj.Parent then
                for _, child in pairs(obj:GetChildren()) do
                    tentarRemover(child)
                    if (child:IsA("Folder") or child:IsA("Model")) and child.Parent then
                        for _, gc in pairs(child:GetChildren()) do tentarRemover(gc) end
                    end
                end
                task.wait()
            end
        end
        print("[Xenon Mapa] Removidos: "..removed)
    end)
end

local function LimparTexturaPart(part)
    for _, d in pairs(part:GetChildren()) do
        if d:IsA("Texture") or d:IsA("Decal") or d:IsA("SpecialMesh") then pcall(function() d:Destroy() end) end
    end
    pcall(function() part.Material = Enum.Material.SmoothPlastic; if semSombra then part.CastShadow = false end end)
end

local function AplicarMapa()
    task.spawn(function()
        local charSet = {}
        for _, p in pairs(Players:GetPlayers()) do if p.Character then charSet[p.Character] = true end end
        local function EhDePlayer(obj)
            local cur = obj.Parent
            while cur and cur ~= workspace do if charSet[cur] then return true end; cur = cur.Parent end
            return false
        end
        local count = 0
        for _, obj in pairs(workspace:GetDescendants()) do
            if obj:IsA("BasePart") or obj:IsA("MeshPart") or obj:IsA("UnionOperation") then
                if not EhDePlayer(obj) then
                    if semTextura then LimparTexturaPart(obj)
                    elseif semSombra then pcall(function() obj.CastShadow = false end) end
                end
            end
            count = count + 1; if count % 150 == 0 then task.wait() end
        end
        if semSombra then pcall(function() Lighting.GlobalShadows=false; Lighting.ShadowSoftness=0 end)
        else pcall(function() Lighting.GlobalShadows=true end) end
    end)
end

-- ============================================
--  COPIAR APARÊNCIA
-- ============================================
local function CopiarAparenciaOnline(srcChar, myChar)
    local copied = {}
    local function CopiarObjeto(className)
        local srcObj = srcChar:FindFirstChildOfClass(className)
        local myObj  = myChar:FindFirstChildOfClass(className)
        if srcObj then
            if myObj then
                for _, prop in pairs({"ShirtTemplate","PantsTemplate","Graphic"}) do
                    pcall(function() myObj[prop] = srcObj[prop] end)
                end
            else srcObj:Clone().Parent = myChar end
            table.insert(copied, className)
        elseif myObj then pcall(function() myObj:Destroy() end) end
    end
    CopiarObjeto("Shirt"); CopiarObjeto("Pants"); CopiarObjeto("ShirtGraphic")
    for _, obj in pairs(myChar:GetChildren()) do
        if obj:IsA("Accessory") or obj:IsA("Hat") then pcall(function() obj:Destroy() end) end
    end
    local accCount = 0
    for _, obj in pairs(srcChar:GetChildren()) do
        if obj:IsA("Accessory") or obj:IsA("Hat") then
            local clone = obj:Clone()
            for _, w in pairs(clone:GetDescendants()) do
                if w:IsA("WeldConstraint") or w:IsA("Weld") then pcall(function() w:Destroy() end) end
            end
            clone.Parent = myChar; accCount = accCount + 1
        end
    end
    if accCount > 0 then table.insert(copied, accCount.."x Acc") end
    local bodyParts = {"Head","Torso","Left Arm","Right Arm","Left Leg","Right Leg","UpperTorso","LowerTorso"}
    for _, pn in pairs(bodyParts) do
        local sp = srcChar:FindFirstChild(pn); local mp = myChar:FindFirstChild(pn)
        if sp and mp then
            pcall(function() mp.Color = sp.Color end)
            for _, d in pairs(sp:GetChildren()) do
                if d:IsA("Decal") then
                    local md = mp:FindFirstChildWhichIsA("Decal") or Instance.new("Decal",mp)
                    pcall(function() md.Texture=d.Texture; md.Face=d.Face end)
                end
            end
        end
    end
    table.insert(copied, "Cores")
    return table.concat(copied, "+")
end

local function CopiarAparenciaOffline(uid, myChar)
    local hum = myChar:FindFirstChildOfClass("Humanoid")
    if not hum then return false, "Sem Humanoid" end
    local ok1, desc = pcall(function() return Players:GetHumanoidDescriptionFromUserId(uid) end)
    if ok1 and desc then
        local dummyModel = Instance.new("Model"); dummyModel.Name = "_XenonDummy"; dummyModel.Parent = workspace
        local dummyRoot = Instance.new("Part", dummyModel)
        dummyRoot.Name = "HumanoidRootPart"; dummyRoot.Size = Vector3.new(2,2,1)
        dummyRoot.Anchored = true; dummyRoot.Position = Vector3.new(0,-500,0); dummyRoot.CanCollide = false
        dummyModel.PrimaryPart = dummyRoot
        local partNames = {"Head","Torso","Left Arm","Right Arm","Left Leg","Right Leg","UpperTorso","LowerTorso","LeftUpperArm","LeftLowerArm","LeftHand","RightUpperArm","RightLowerArm","RightHand","LeftUpperLeg","LeftLowerLeg","LeftFoot","RightUpperLeg","RightLowerLeg","RightFoot"}
        for _, pn in ipairs(partNames) do
            local orig = myChar:FindFirstChild(pn)
            if orig then orig:Clone().Parent = dummyModel end
        end
        local dummyHum = Instance.new("Humanoid", dummyModel); dummyHum.DisplayName = "_xenon_"
        local ok2 = pcall(function() dummyHum:ApplyDescription(desc) end)
        if ok2 then
            task.wait(0.5)
            local prevCount = -1; local stableFor = 0; local maxWait = 5.0; local elapsed = 0
            local function ContarAcc()
                local n = 0
                for _, obj in pairs(dummyModel:GetChildren()) do if obj:IsA("Accessory") or obj:IsA("Hat") then n = n + 1 end end
                return n
            end
            while elapsed < maxWait do
                task.wait(0.2); elapsed = elapsed + 0.2
                local cur = ContarAcc()
                if cur == prevCount then stableFor = stableFor + 0.2; if stableFor >= 0.4 then break end
                else stableFor = 0; prevCount = cur end
            end
            for _, obj in pairs(myChar:GetChildren()) do
                if obj:IsA("Shirt") or obj:IsA("Pants") or obj:IsA("ShirtGraphic") or obj:IsA("Accessory") or obj:IsA("Hat") then
                    pcall(function() obj:Destroy() end)
                end
            end
            for _, obj in pairs(dummyModel:GetChildren()) do
                if obj:IsA("Shirt") or obj:IsA("Pants") or obj:IsA("ShirtGraphic") then obj:Clone().Parent = myChar end
            end
            for _, obj in pairs(dummyModel:GetChildren()) do
                if obj:IsA("Accessory") or obj:IsA("Hat") then
                    local clone = obj:Clone()
                    for _, w in pairs(clone:GetDescendants()) do
                        if w:IsA("WeldConstraint") or w:IsA("Weld") then pcall(function() w:Destroy() end) end
                    end
                    local ok_acc = pcall(function() hum:AddAccessory(clone) end)
                    if not ok_acc then clone.Parent = myChar end
                end
            end
            for _, pn in ipairs(partNames) do
                local src = dummyModel:FindFirstChild(pn); local dst = myChar:FindFirstChild(pn)
                if src and dst then
                    for _, d in pairs(src:GetChildren()) do
                        if d:IsA("Decal") then
                            local existing = dst:FindFirstChildWhichIsA("Decal") or Instance.new("Decal", dst)
                            pcall(function() existing.Texture = d.Texture; existing.Face = d.Face end)
                        end
                        if d:IsA("SpecialMesh") then
                            local sm = dst:FindFirstChildOfClass("SpecialMesh") or Instance.new("SpecialMesh", dst)
                            pcall(function() sm.MeshId=d.MeshId; sm.TextureId=d.TextureId; sm.Scale=d.Scale; sm.MeshType=d.MeshType end)
                        end
                    end
                    pcall(function() dst.Color = src.Color end)
                end
            end
            local copied = 0
            for _, obj in pairs(myChar:GetChildren()) do if obj:IsA("Accessory") or obj:IsA("Hat") then copied = copied + 1 end end
            pcall(function() dummyModel:Destroy() end)
            return true, "Dummy OK (uid="..uid..", acc="..copied..")"
        end
        pcall(function() dummyModel:Destroy() end)
    end
    return false, "Falha ao buscar aparência"
end

local function BuscarPlayer(input)
    local inputLower = input:lower()
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LP then
            if p.Name:lower() == inputLower or p.DisplayName:lower() == inputLower or p.Name:lower():find(inputLower, 1, true) then
                return p, nil
            end
        end
    end
    local uid = tonumber(input)
    if uid and uid > 0 then return nil, uid end
    local ok, uid2 = pcall(function() return Players:GetUserIdFromNameAsync(input) end)
    if ok and uid2 and uid2 > 0 then return nil, uid2 end
    return nil, nil
end

-- ============================================
--  FLY
-- ============================================
local flyConn  = nil
local flySpeed = 40

local function IniciarFly()
    local char = LP.Character; if not char then return end
    local hrp  = char:FindFirstChild("HumanoidRootPart"); if not hrp then return end
    local hum  = char:FindFirstChildOfClass("Humanoid"); if not hum then return end
    hum.PlatformStand = true
    local bv = Instance.new("BodyVelocity", hrp)
    bv.Name="XenonFlyBV"; bv.MaxForce=Vector3.new(1e5,1e5,1e5); bv.Velocity=Vector3.zero
    local bg = Instance.new("BodyGyro", hrp)
    bg.Name="XenonFlyBG"; bg.MaxTorque=Vector3.new(1e5,1e5,1e5); bg.P=1e4; bg.CFrame=hrp.CFrame
    if flyConn then flyConn:Disconnect() end
    flyConn = RunService.Heartbeat:Connect(function()
        if not _G.Fly then return end
        local char2 = LP.Character; if not char2 then return end
        local hrp2  = char2:FindFirstChild("HumanoidRootPart"); if not hrp2 then return end
        local bv2   = hrp2:FindFirstChild("XenonFlyBV")
        local bg2   = hrp2:FindFirstChild("XenonFlyBG")
        if not bv2 or not bg2 then return end
        local camCF = Camera.CFrame
        local dir = Vector3.zero
        if UIS:IsKeyDown(Enum.KeyCode.W) then dir = dir + camCF.LookVector end
        if UIS:IsKeyDown(Enum.KeyCode.S) then dir = dir - camCF.LookVector end
        if UIS:IsKeyDown(Enum.KeyCode.A) then dir = dir - camCF.RightVector end
        if UIS:IsKeyDown(Enum.KeyCode.D) then dir = dir + camCF.RightVector end
        if UIS:IsKeyDown(Enum.KeyCode.Space) then dir = dir + Vector3.new(0,1,0) end
        if UIS:IsKeyDown(Enum.KeyCode.LeftControl) then dir = dir - Vector3.new(0,1,0) end
        if dir.Magnitude > 0 then dir = dir.Unit end
        bv2.Velocity = dir * flySpeed; bg2.CFrame = camCF
    end)
end

local function PararFly()
    if flyConn then flyConn:Disconnect(); flyConn = nil end
    local char = LP.Character; if not char then return end
    local hrp  = char:FindFirstChild("HumanoidRootPart"); if not hrp then return end
    local hum  = char:FindFirstChildOfClass("Humanoid"); if not hum then return end
    pcall(function()
        local bv = hrp:FindFirstChild("XenonFlyBV"); if bv then bv:Destroy() end
        local bg = hrp:FindFirstChild("XenonFlyBG"); if bg then bg:Destroy() end
    end)
    hum.PlatformStand = false
end

RegConn(LP.CharacterAdded:Connect(function()
    if _G.Fly then task.wait(1); IniciarFly() end
end))

-- ============================================
--  NOCLIP
-- ============================================
local noclipConn = nil
local function IniciarNoclip()
    if noclipConn then noclipConn:Disconnect() end
    local nc_t = 0
    noclipConn = RunService.Stepped:Connect(function(_, dt)
        if not _G.NoClip then return end
        nc_t = nc_t - dt; if nc_t > 0 then return end; nc_t = 0.15
        local char = LP.Character; if not char then return end
        for _, obj in pairs(char:GetDescendants()) do
            if obj:IsA("BasePart") and obj.CanCollide then obj.CanCollide = false end
        end
    end)
end
local function PararNoclip()
    if noclipConn then noclipConn:Disconnect(); noclipConn = nil end
    local char = LP.Character; if not char then return end
    for _, obj in pairs(char:GetDescendants()) do
        if obj:IsA("BasePart") then pcall(function() obj.CanCollide = true end) end
    end
end
IniciarNoclip()

-- ============================================
--  CHAT LOGS (melhorado - busca dupla)
-- ============================================
local chatLogs = {}
local MAX_LOGS = 200
local chatLogGui = nil
local chatLogScroll = nil
local chatLogCount = nil

local PLAYER_COLORS = {}
local PALETTE = {Color3.fromRGB(180,120,255),Color3.fromRGB(80,200,255),Color3.fromRGB(255,180,80),Color3.fromRGB(100,255,160),Color3.fromRGB(255,100,150),Color3.fromRGB(140,220,255),Color3.fromRGB(255,220,80),Color3.fromRGB(80,255,200)}
local palIdx = 0
local function GetPlayerColor(name)
    if not PLAYER_COLORS[name] then palIdx = (palIdx % #PALETTE) + 1; PLAYER_COLORS[name] = PALETTE[palIdx] end
    return PLAYER_COLORS[name]
end

local function AdicionarLog(playerName, teamName, msg)
    local ts = os.date("%H:%M:%S")
    local entry = {t=ts, p=playerName, team=teamName or "?", m=msg}
    table.insert(chatLogs, entry)
    if #chatLogs > MAX_LOGS then table.remove(chatLogs, 1) end
    if chatLogScroll and chatLogScroll.Parent then
        local row = Instance.new("Frame", chatLogScroll)
        row.Name="LogRow"; row.Size=UDim2.new(1,-6,0,0); row.AutomaticSize=Enum.AutomaticSize.Y
        row.BackgroundColor3=Color3.fromRGB(22,18,35); row.BorderSizePixel=0
        Instance.new("UICorner",row).CornerRadius=UDim.new(0,4)
        local pad=Instance.new("UIPadding",row)
        pad.PaddingLeft=UDim.new(0,6); pad.PaddingRight=UDim.new(0,6)
        pad.PaddingTop=UDim.new(0,3); pad.PaddingBottom=UDim.new(0,3)
        local lbl=Instance.new("TextLabel",row)
        lbl.Name="LogText"; lbl.Size=UDim2.new(1,0,0,0); lbl.AutomaticSize=Enum.AutomaticSize.Y
        lbl.BackgroundTransparency=1; lbl.TextWrapped=true
        lbl.Font=Enum.Font.Code; lbl.TextSize=isMobile and 13 or 11
        lbl.TextXAlignment=Enum.TextXAlignment.Left
        local col=GetPlayerColor(playerName); lbl.RichText=true
        lbl.Text=string.format('<font color="#888888">[%s]</font> <font color="#%02x%02x%02x"><b>%s</b></font><font color="#aaaaaa">: %s</font>',
            ts,math.floor(col.R*255),math.floor(col.G*255),math.floor(col.B*255),playerName,msg)
        row:SetAttribute("Player", playerName:lower())
        row:SetAttribute("Msg", msg:lower())
        task.defer(function()
            if chatLogScroll and chatLogScroll.Parent then
                chatLogScroll.CanvasPosition=Vector2.new(0, chatLogScroll.AbsoluteCanvasSize.Y)
            end
        end)
        if chatLogCount and chatLogCount.Parent then chatLogCount.Text=#chatLogs.." msgs" end
    end
end

local function ConectarChat(p)
    RegConn(p.Chatted:Connect(function(msg)
        if not msg or msg=="" then return end
        local team = p.Team and p.Team.Name or "Sem Time"
        AdicionarLog(p.Name, team, msg)
    end))
end
for _, p in pairs(Players:GetPlayers()) do ConectarChat(p) end
RegConn(Players.PlayerAdded:Connect(ConectarChat))

local function AbrirChatLogs()
    if chatLogGui and chatLogGui.Parent then
        chatLogGui.Enabled = not chatLogGui.Enabled; return
    end
    chatLogGui = Instance.new("ScreenGui")
    chatLogGui.Name="XenonChatLogs"; chatLogGui.ResetOnSpawn=false
    chatLogGui.ZIndexBehavior=Enum.ZIndexBehavior.Sibling; chatLogGui.IgnoreGuiInset=true
    chatLogGui.Parent=game:GetService("CoreGui")

    local W = isMobile and 380 or 520
    local H = isMobile and 440 or 400

    local cw=Instance.new("Frame",chatLogGui)
    cw.Size=UDim2.new(0,W,0,H); cw.Position=UDim2.new(0.5,-W/2,0.5,-H/2)
    cw.BackgroundColor3=Color3.fromRGB(14,12,22); cw.BorderSizePixel=0
    cw.Active=true; cw.Draggable=true
    Instance.new("UICorner",cw).CornerRadius=UDim.new(0,10)
    local cwSt=Instance.new("UIStroke",cw); cwSt.Color=Color3.fromRGB(100,60,180); cwSt.Thickness=1.2

    -- Mobile drag para chat logs
    if isMobile then
        local ds,dp
        cw.InputBegan:Connect(function(i) if i.UserInputType==Enum.UserInputType.Touch then ds=i.Position; dp=cw.Position end end)
        cw.InputChanged:Connect(function(i) if i.UserInputType==Enum.UserInputType.Touch and ds then local d=i.Position-ds; cw.Position=UDim2.new(dp.X.Scale,dp.X.Offset+d.X,dp.Y.Scale,dp.Y.Offset+d.Y) end end)
        cw.InputEnded:Connect(function(i) if i.UserInputType==Enum.UserInputType.Touch then ds=nil end end)
    end

    local cTitle=Instance.new("Frame",cw)
    cTitle.Size=UDim2.new(1,0,0,44); cTitle.BackgroundColor3=Color3.fromRGB(20,16,32); cTitle.BorderSizePixel=0
    Instance.new("UICorner",cTitle).CornerRadius=UDim.new(0,10)
    local cFix=Instance.new("Frame",cTitle); cFix.Size=UDim2.new(1,0,0,12); cFix.Position=UDim2.new(0,0,1,-12)
    cFix.BackgroundColor3=Color3.fromRGB(20,16,32); cFix.BorderSizePixel=0

    local cTitleLbl=Instance.new("TextLabel",cTitle)
    cTitleLbl.Size=UDim2.new(1,-90,1,0); cTitleLbl.Position=UDim2.new(0,12,0,0)
    cTitleLbl.BackgroundTransparency=1; cTitleLbl.Text="💬  Chat Logs"
    cTitleLbl.TextColor3=Color3.fromRGB(200,170,255); cTitleLbl.Font=Enum.Font.GothamBold; cTitleLbl.TextSize=isMobile and 15 or 13
    cTitleLbl.TextXAlignment=Enum.TextXAlignment.Left

    chatLogCount=Instance.new("TextLabel",cTitle)
    chatLogCount.Size=UDim2.new(0,60,1,0); chatLogCount.Position=UDim2.new(1,-130,0,0)
    chatLogCount.BackgroundTransparency=1; chatLogCount.Text=#chatLogs.." msgs"
    chatLogCount.TextColor3=Color3.fromRGB(120,100,160); chatLogCount.Font=Enum.Font.Code; chatLogCount.TextSize=10

    local cClear=Instance.new("TextButton",cTitle)
    cClear.Size=UDim2.new(0,52,0,28); cClear.Position=UDim2.new(1,-124,0.5,-14)
    cClear.BackgroundColor3=Color3.fromRGB(60,20,80); cClear.TextColor3=Color3.fromRGB(200,160,255)
    cClear.Font=Enum.Font.GothamBold; cClear.TextSize=10; cClear.Text="Limpar"
    cClear.BorderSizePixel=0; cClear.AutoButtonColor=false
    Instance.new("UICorner",cClear).CornerRadius=UDim.new(0,6)
    cClear.MouseButton1Click:Connect(function()
        chatLogs={}
        if chatLogScroll and chatLogScroll.Parent then
            for _, c in pairs(chatLogScroll:GetChildren()) do if c:IsA("Frame") then c:Destroy() end end
        end
        if chatLogCount then chatLogCount.Text="0 msgs" end
    end)

    local cClose=Instance.new("TextButton",cTitle)
    cClose.Size=UDim2.new(0,32,0,32); cClose.Position=UDim2.new(1,-38,0.5,-16)
    cClose.BackgroundColor3=Color3.fromRGB(80,20,20); cClose.TextColor3=Color3.fromRGB(255,100,100)
    cClose.Font=Enum.Font.GothamBold; cClose.TextSize=14; cClose.Text="✕"
    cClose.BorderSizePixel=0; cClose.AutoButtonColor=false
    Instance.new("UICorner",cClose).CornerRadius=UDim.new(0,7)
    cClose.MouseButton1Click:Connect(function() chatLogGui.Enabled=false end)

    -- ── BUSCA DUPLA: por mensagem + por pessoa ──
    local filterRow=Instance.new("Frame",cw)
    filterRow.Size=UDim2.new(1,-16,0,32); filterRow.Position=UDim2.new(0,8,0,50)
    filterRow.BackgroundTransparency=1
    local filterLayout=Instance.new("UIListLayout",filterRow)
    filterLayout.FillDirection=Enum.FillDirection.Horizontal; filterLayout.Padding=UDim.new(0,6); filterLayout.SortOrder=Enum.SortOrder.LayoutOrder

    local function MakeSearchBox(placeholder, lo)
        local box=Instance.new("TextBox",filterRow)
        box.Size=UDim2.new(0.5,-3,1,0); box.LayoutOrder=lo
        box.BackgroundColor3=Color3.fromRGB(22,18,35); box.TextColor3=Color3.fromRGB(200,190,220)
        box.PlaceholderText=placeholder; box.PlaceholderColor3=Color3.fromRGB(80,70,100)
        box.Font=Enum.Font.Code; box.TextSize=isMobile and 13 or 11; box.Text=""
        box.BorderSizePixel=0; box.ClearTextOnFocus=false
        Instance.new("UICorner",box).CornerRadius=UDim.new(0,6)
        Instance.new("UIStroke",box).Color=Color3.fromRGB(60,50,90)
        local p2=Instance.new("UIPadding",box); p2.PaddingLeft=UDim.new(0,8)
        return box
    end
    local searchText   = MakeSearchBox("🔍 Mensagem...", 1)
    local searchPlayer = MakeSearchBox("👤 Pessoa...", 2)

    local function AplicarFiltro()
        local qt=searchText.Text:lower(); local qp=searchPlayer.Text:lower()
        for _, row2 in pairs(chatLogScroll:GetChildren()) do
            if row2:IsA("Frame") and row2.Name=="LogRow" then
                local pA=row2:GetAttribute("Player") or ""; local mA=row2:GetAttribute("Msg") or ""
                row2.Visible=(qt=="" or mA:find(qt,1,true)~=nil) and (qp=="" or pA:find(qp,1,true)~=nil)
            end
        end
    end
    searchText:GetPropertyChangedSignal("Text"):Connect(AplicarFiltro)
    searchPlayer:GetPropertyChangedSignal("Text"):Connect(AplicarFiltro)

    chatLogScroll=Instance.new("ScrollingFrame",cw)
    chatLogScroll.Size=UDim2.new(1,-16,1,-92); chatLogScroll.Position=UDim2.new(0,8,0,88)
    chatLogScroll.BackgroundColor3=Color3.fromRGB(18,14,28); chatLogScroll.BorderSizePixel=0
    chatLogScroll.ScrollBarThickness=isMobile and 6 or 3; chatLogScroll.ScrollBarImageColor3=Color3.fromRGB(100,60,180)
    chatLogScroll.CanvasSize=UDim2.new(0,0,0,0); chatLogScroll.AutomaticCanvasSize=Enum.AutomaticSize.Y
    Instance.new("UICorner",chatLogScroll).CornerRadius=UDim.new(0,6)
    local scrollLayout=Instance.new("UIListLayout",chatLogScroll); scrollLayout.Padding=UDim.new(0,3); scrollLayout.SortOrder=Enum.SortOrder.LayoutOrder
    local scrollPad=Instance.new("UIPadding",chatLogScroll)
    scrollPad.PaddingLeft=UDim.new(0,4); scrollPad.PaddingRight=UDim.new(0,4); scrollPad.PaddingTop=UDim.new(0,4); scrollPad.PaddingBottom=UDim.new(0,4)

    for _, entry in ipairs(chatLogs) do
        local row=Instance.new("Frame",chatLogScroll)
        row.Name="LogRow"; row.Size=UDim2.new(1,-6,0,0); row.AutomaticSize=Enum.AutomaticSize.Y
        row.BackgroundColor3=Color3.fromRGB(22,18,35); row.BorderSizePixel=0
        Instance.new("UICorner",row).CornerRadius=UDim.new(0,4)
        local pad=Instance.new("UIPadding",row); pad.PaddingLeft=UDim.new(0,6); pad.PaddingRight=UDim.new(0,6); pad.PaddingTop=UDim.new(0,3); pad.PaddingBottom=UDim.new(0,3)
        local lbl=Instance.new("TextLabel",row)
        lbl.Name="LogText"; lbl.Size=UDim2.new(1,0,0,0); lbl.AutomaticSize=Enum.AutomaticSize.Y
        lbl.BackgroundTransparency=1; lbl.TextWrapped=true; lbl.Font=Enum.Font.Code; lbl.TextSize=isMobile and 13 or 11
        lbl.TextXAlignment=Enum.TextXAlignment.Left; lbl.RichText=true
        local col=GetPlayerColor(entry.p)
        lbl.Text=string.format('<font color="#888888">[%s]</font> <font color="#%02x%02x%02x"><b>%s</b></font><font color="#aaaaaa">: %s</font>',
            entry.t,math.floor(col.R*255),math.floor(col.G*255),math.floor(col.B*255),entry.p,entry.m)
        row:SetAttribute("Player",entry.p:lower()); row:SetAttribute("Msg",entry.m:lower())
    end
    task.defer(function()
        if chatLogScroll and chatLogScroll.Parent then
            chatLogScroll.CanvasPosition=Vector2.new(0,chatLogScroll.AbsoluteCanvasSize.Y)
        end
    end)
end

-- ============================================
--  ABRIR GUI DO JOGO (toggle)
-- ============================================
local function AbrirGuiJogo(nomeGui)
    local pg = LP:FindFirstChildOfClass("PlayerGui")
    if pg then
        local gui = pg:FindFirstChild(nomeGui)
        if gui then
            if gui:IsA("ScreenGui") then gui.Enabled = not gui.Enabled
            else gui.Visible = not gui.Visible end
            print("[Xenon] Toggle GUI: "..nomeGui); return
        end
    end
    local cg = game:GetService("CoreGui")
    local gui2 = cg:FindFirstChild(nomeGui)
    if gui2 then
        if gui2:IsA("ScreenGui") then gui2.Enabled = not gui2.Enabled end
        print("[Xenon] CoreGui Toggle: "..nomeGui)
    else
        print("[Xenon] GUI não encontrada: "..nomeGui)
    end
end

-- ============================================
--  GUI SETUP
-- ============================================
local sg=Instance.new("ScreenGui")
sg.Name="XenonGui"; sg.ResetOnSpawn=false
sg.ZIndexBehavior=Enum.ZIndexBehavior.Sibling; sg.IgnoreGuiInset=true

local function GetGuiParent()
    local ok1,cg=pcall(function() return game:GetService("CoreGui") end)
    if ok1 and cg then
        local ok2=pcall(function() local t=Instance.new("Hint",cg); t:Destroy() end)
        if ok2 then return cg end
    end
    if typeof(gethui)=="function" then local ok3,h=pcall(gethui); if ok3 and h then return h end end
    return LP:WaitForChild("PlayerGui")
end
sg.Parent=GetGuiParent()

local function Corner(r,p) local c=Instance.new("UICorner",p); c.CornerRadius=UDim.new(0,r); return c end
local function Stroke(col,t,p) local s=Instance.new("UIStroke",p); s.Color=col; s.Thickness=t; return s end
local function Grad(c0,c1,rot,p)
    local g=Instance.new("UIGradient",p)
    g.Color=ColorSequence.new{ColorSequenceKeypoint.new(0,c0),ColorSequenceKeypoint.new(1,c1)}
    g.Rotation=rot; return g
end

local BG    = Color3.fromRGB(18,16,28)
local BG2   = Color3.fromRGB(24,21,38)
local BG3   = Color3.fromRGB(30,27,48)
local BG4   = Color3.fromRGB(38,34,60)
local ACC   = Color3.fromRGB(210,180,255)
local ACC2  = Color3.fromRGB(150,110,220)
local ACC3  = Color3.fromRGB(100,60,180)
local ACCON = Color3.fromRGB(180,130,255)
local TXT   = Color3.fromRGB(210,205,230)
local TDIM  = Color3.fromRGB(120,110,150)
local SEPC  = Color3.fromRGB(45,40,70)
local LEDOFF= Color3.fromRGB(55,48,82)
local BTNON = Color3.fromRGB(70,40,130)
local BTNOFF= Color3.fromRGB(28,24,44)
local STKON = Color3.fromRGB(150,100,230)
local STKOFF= Color3.fromRGB(45,40,70)
local TABON = Color3.fromRGB(200,160,255)
local TABOFF= Color3.fromRGB(38,32,60)

local WIN_W = isMobile and 390 or 510
local WIN_H = isMobile and 460 or 380
local BALL_SIZE = isMobile and 54 or 44
local FONT_BASE = isMobile and 13 or 12
local FONT_SM   = isMobile and 11 or 10
local ROW_H     = isMobile and 48 or 38

local win=Instance.new("Frame",sg)
win.Name="XenonWin"; win.Size=UDim2.new(0,WIN_W,0,WIN_H)
win.Position=UDim2.new(0.5,-WIN_W/2,0.5,-WIN_H/2)
win.BackgroundColor3=BG; win.BorderSizePixel=0
win.Active=true; win.Draggable=not isMobile
win.BackgroundTransparency=0; win.Visible=false
Corner(10,win); Stroke(ACC3,1.2,win)
Grad(Color3.fromRGB(22,18,35),Color3.fromRGB(14,12,22),90,win)

-- Mobile drag da janela principal
if isMobile then
    local ds,dp
    win.InputBegan:Connect(function(i) if i.UserInputType==Enum.UserInputType.Touch then ds=i.Position; dp=win.Position end end)
    win.InputChanged:Connect(function(i) if i.UserInputType==Enum.UserInputType.Touch and ds then local d=i.Position-ds; win.Position=UDim2.new(dp.X.Scale,dp.X.Offset+d.X,dp.Y.Scale,dp.Y.Offset+d.Y) end end)
    win.InputEnded:Connect(function(i) if i.UserInputType==Enum.UserInputType.Touch then ds=nil end end)
end

-- ============================================
--  BOLINHA (minimizar → restaurar)
-- ============================================
local miniBall = Instance.new("ImageButton", sg)
miniBall.Name="XenonMiniBall"; miniBall.Size=UDim2.new(0,BALL_SIZE,0,BALL_SIZE)
miniBall.Position=UDim2.new(0,16,0.5,-BALL_SIZE/2)
miniBall.BackgroundColor3=ACC3; miniBall.BorderSizePixel=0; miniBall.Image=""
miniBall.ZIndex=20; miniBall.Visible=false; miniBall.Active=true
Corner(BALL_SIZE/2,miniBall); Stroke(ACCON,2,miniBall)
local ballIco=Instance.new("TextLabel",miniBall)
ballIco.Size=UDim2.new(1,0,1,0); ballIco.BackgroundTransparency=1; ballIco.Text="✦"
ballIco.TextColor3=Color3.new(1,1,1); ballIco.Font=Enum.Font.GothamBold; ballIco.TextSize=isMobile and 24 or 18; ballIco.ZIndex=21

-- Drag + clique na bolinha
do
    local bStart, bPos, bMoved
    miniBall.InputBegan:Connect(function(i)
        if i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseButton1 then
            bStart=i.Position; bPos=miniBall.Position; bMoved=false
        end
    end)
    miniBall.InputChanged:Connect(function(i)
        if (i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseMovement) and bStart then
            local d=i.Position-bStart
            if d.Magnitude > 4 then
                bMoved=true
                miniBall.Position=UDim2.new(bPos.X.Scale,bPos.X.Offset+d.X,bPos.Y.Scale,bPos.Y.Offset+d.Y)
            end
        end
    end)
    miniBall.InputEnded:Connect(function(i)
        if i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseButton1 then
            if not bMoved then
                -- clique simples → restaura janela
                miniBall.Visible=false; win.Visible=true
                win.Size=UDim2.new(0,0,0,0)
                TweenSvc:Create(win,TweenInfo.new(0.25,Enum.EasingStyle.Back,Enum.EasingDirection.Out),{Size=UDim2.new(0,WIN_W,0,WIN_H)}):Play()
            end
            bStart=nil
        end
    end)
end

-- ── BARRA DE TÍTULO ──
local titleBar=Instance.new("Frame",win)
titleBar.Size=UDim2.new(1,0,0,42); titleBar.BackgroundColor3=BG2; titleBar.BorderSizePixel=0
Corner(10,titleBar)
local tbFix=Instance.new("Frame",titleBar); tbFix.Size=UDim2.new(1,0,0,12); tbFix.Position=UDim2.new(0,0,1,-12); tbFix.BackgroundColor3=BG2; tbFix.BorderSizePixel=0
Grad(Color3.fromRGB(28,22,48),Color3.fromRGB(20,16,35),0,titleBar)

local icoFrame=Instance.new("Frame",titleBar); icoFrame.Size=UDim2.new(0,28,0,28); icoFrame.Position=UDim2.new(0,10,0.5,-14); icoFrame.BackgroundColor3=ACC3; icoFrame.BorderSizePixel=0; Corner(6,icoFrame)
local icoTxt=Instance.new("TextLabel",icoFrame); icoTxt.Size=UDim2.new(1,0,1,0); icoTxt.BackgroundTransparency=1; icoTxt.Text="✦"; icoTxt.TextColor3=ACCON; icoTxt.Font=Enum.Font.GothamBold; icoTxt.TextSize=13

local titleLbl=Instance.new("TextLabel",titleBar)
titleLbl.Text="Index Hub"; titleLbl.Size=UDim2.new(0,120,1,0); titleLbl.Position=UDim2.new(0,44,0,0)
titleLbl.BackgroundTransparency=1; titleLbl.TextColor3=TXT; titleLbl.Font=Enum.Font.GothamBold; titleLbl.TextSize=isMobile and 15 or 14; titleLbl.TextXAlignment=Enum.TextXAlignment.Left

local alphaLbl=Instance.new("TextLabel",titleBar)
alphaLbl.Text="- v20"; alphaLbl.Size=UDim2.new(0,60,1,0); alphaLbl.Position=UDim2.new(0,162,0,0)
alphaLbl.BackgroundTransparency=1; alphaLbl.TextColor3=TDIM; alphaLbl.Font=Enum.Font.Gotham; alphaLbl.TextSize=12; alphaLbl.TextXAlignment=Enum.TextXAlignment.Left

local function TitleBtn(icon,xOff,color)
    local b=Instance.new("TextButton",titleBar)
    b.Size=UDim2.new(0,30,0,30); b.Position=UDim2.new(1,xOff,0.5,-15)
    b.BackgroundColor3=BG3; b.TextColor3=color or TXT; b.Font=Enum.Font.GothamBold; b.TextSize=14; b.Text=icon
    b.BorderSizePixel=0; b.AutoButtonColor=false; Corner(7,b)
    b.MouseEnter:Connect(function() TweenSvc:Create(b,TweenInfo.new(0.1),{BackgroundColor3=BG4}):Play() end)
    b.MouseLeave:Connect(function() TweenSvc:Create(b,TweenInfo.new(0.1),{BackgroundColor3=BG3}):Play() end)
    return b
end
local btnClose = TitleBtn("✕",-38,Color3.fromRGB(220,80,80))
local btnMin   = TitleBtn("—",-74,TDIM)

local rebindBtn=Instance.new("TextButton",titleBar)
rebindBtn.Size=UDim2.new(0,50,0,28); rebindBtn.Position=UDim2.new(1,-130,0.5,-14)
rebindBtn.BackgroundColor3=BG3; rebindBtn.TextColor3=ACC; rebindBtn.Font=Enum.Font.GothamBold; rebindBtn.TextSize=9
rebindBtn.Text="["..TOGGLE_KEY.Name.."]"; rebindBtn.BorderSizePixel=0; rebindBtn.AutoButtonColor=false; Corner(7,rebindBtn)
if isMobile then rebindBtn.Visible=false end

-- Minimizar → bolinha
btnMin.MouseButton1Click:Connect(function()
    win.Visible=false; miniBall.Visible=true
    miniBall.Size=UDim2.new(0,0,0,0)
    TweenSvc:Create(miniBall,TweenInfo.new(0.22,Enum.EasingStyle.Back,Enum.EasingDirection.Out),{Size=UDim2.new(0,BALL_SIZE,0,BALL_SIZE)}):Play()
end)

btnClose.MouseButton1Click:Connect(function() win.Visible=false end)

local rebinding=false
rebindBtn.MouseButton1Click:Connect(function()
    if rebinding then return end
    rebinding=true; rebindBtn.Text="[?]"; rebindBtn.TextColor3=Color3.fromRGB(255,220,0)
    local conn; conn=UIS.InputBegan:Connect(function(inp,chat)
        if chat then return end
        if inp.UserInputType==Enum.UserInputType.Keyboard then
            TOGGLE_KEY=inp.KeyCode; rebindBtn.Text="["..TOGGLE_KEY.Name.."]"; rebindBtn.TextColor3=ACC
            rebinding=false; conn:Disconnect()
        end
    end)
end)

-- ── TABS ──
local tabBar=Instance.new("Frame",win)
tabBar.Size=UDim2.new(1,-16,0,32); tabBar.Position=UDim2.new(0,8,0,48)
tabBar.BackgroundTransparency=1
local tabLayout=Instance.new("UIListLayout",tabBar)
tabLayout.FillDirection=Enum.FillDirection.Horizontal; tabLayout.Padding=UDim.new(0,4); tabLayout.SortOrder=Enum.SortOrder.LayoutOrder

local content=Instance.new("Frame",win)
content.Size=UDim2.new(1,-16,0,WIN_H-86); content.Position=UDim2.new(0,8,0,84)
content.BackgroundTransparency=1; content.ClipsDescendants=true

local tabs={}; local tabFrames={}; local activeTab=nil
local function AtivarTab(t)
    if activeTab then
        TweenSvc:Create(activeTab.btn,TweenInfo.new(0.15),{BackgroundColor3=TABOFF,TextColor3=TDIM}):Play()
        TweenSvc:Create(activeTab.bSt,TweenInfo.new(0.15),{Color=STKOFF}):Play()
        activeTab.page.Visible=false
    end
    activeTab=t
    TweenSvc:Create(t.btn,TweenInfo.new(0.15),{BackgroundColor3=BTNON,TextColor3=TABON}):Play()
    TweenSvc:Create(t.bSt,TweenInfo.new(0.15),{Color=STKON}):Play()
    t.page.Visible=true
end
local function MakeTab(name,icon,order)
    local btn=Instance.new("TextButton",tabBar)
    btn.Size=UDim2.new(0,0,1,0); btn.AutomaticSize=Enum.AutomaticSize.X
    btn.BackgroundColor3=TABOFF; btn.TextColor3=TDIM; btn.Font=Enum.Font.GothamBold; btn.TextSize=isMobile and 12 or 11
    btn.AutoButtonColor=false; btn.Text="  "..icon.." "..name.."  "; btn.BorderSizePixel=0; btn.LayoutOrder=order
    Corner(7,btn); local bSt=Stroke(STKOFF,1,btn)
    local pg=Instance.new("ScrollingFrame",content)
    pg.Size=UDim2.new(1,0,1,0); pg.BackgroundTransparency=1; pg.BorderSizePixel=0
    pg.ScrollBarThickness=isMobile and 5 or 3; pg.ScrollBarImageColor3=ACC2
    pg.CanvasSize=UDim2.new(0,0,0,0); pg.AutomaticCanvasSize=Enum.AutomaticSize.Y; pg.Visible=false
    local pl=Instance.new("UIListLayout",pg); pl.Padding=UDim.new(0,5); pl.SortOrder=Enum.SortOrder.LayoutOrder
    local pp=Instance.new("UIPadding",pg); pp.PaddingTop=UDim.new(0,4); pp.PaddingBottom=UDim.new(0,8)
    local t={btn=btn,bSt=bSt,page=pg,name=name}
    table.insert(tabs,t); tabFrames[name]=t
    btn.MouseButton1Click:Connect(function() AtivarTab(t) end)
    return pg
end

local pgMain   = MakeTab("Main","🏠",1)
local pgPlayer = MakeTab("Player","👤",2)
local pgESP    = MakeTab("ESP","👁",3)
local pgAimbot = MakeTab("Aimbot","🎯",4)
local pgVisual = MakeTab("Visual","🎨",5)
local pgTools  = MakeTab("Ferramentas","🛠",6)
local pgDebug  = MakeTab("Debug","🔍",7)

-- ── HELPERS UI ──
local function MakeRow(page,order)
    local row=Instance.new("Frame",page)
    row.Size=UDim2.new(1,-4,0,ROW_H); row.BackgroundColor3=BG2; row.BorderSizePixel=0; row.LayoutOrder=order
    Corner(8,row); Stroke(SEPC,1,row)
    local ab=Instance.new("Frame",row); ab.Size=UDim2.new(0,2,0.55,0); ab.Position=UDim2.new(0,0,0.225,0); ab.BackgroundColor3=ACC2; ab.BorderSizePixel=0; Corner(2,ab)
    return row
end
local function MakeToggle(page,icon,label,order)
    local row=MakeRow(page,order)
    local ico=Instance.new("TextLabel",row); ico.Size=UDim2.new(0,28,1,0); ico.Position=UDim2.new(0,8,0,0); ico.BackgroundTransparency=1; ico.Text=icon; ico.TextSize=isMobile and 18 or 16
    local lbl=Instance.new("TextLabel",row); lbl.Size=UDim2.new(1,-130,1,0); lbl.Position=UDim2.new(0,36,0,0); lbl.BackgroundTransparency=1; lbl.Text=label; lbl.TextColor3=TXT; lbl.Font=Enum.Font.Gotham; lbl.TextSize=FONT_BASE; lbl.TextXAlignment=Enum.TextXAlignment.Left
    local pillBg=Instance.new("Frame",row); pillBg.Size=UDim2.new(0,48,0,24); pillBg.Position=UDim2.new(1,-56,0.5,-12); pillBg.BackgroundColor3=LEDOFF; pillBg.BorderSizePixel=0; Corner(12,pillBg)
    local pill=Instance.new("Frame",pillBg); pill.Size=UDim2.new(0,20,0,20); pill.Position=UDim2.new(0,2,0.5,-10); pill.BackgroundColor3=TDIM; pill.BorderSizePixel=0; Corner(10,pill)
    local btn=Instance.new("TextButton",row); btn.Size=UDim2.new(1,0,1,0); btn.BackgroundTransparency=1; btn.Text=""; btn.BorderSizePixel=0; btn.ZIndex=5; btn:SetAttribute("ON",false)
    local state=false
    local function SetState(v)
        state=v; btn:SetAttribute("ON",v)
        task.defer(function()
            TweenSvc:Create(pillBg,TweenInfo.new(0.2),{BackgroundColor3=v and ACCON or LEDOFF}):Play()
            TweenSvc:Create(pill,TweenInfo.new(0.2),{Position=v and UDim2.new(1,-22,0.5,-10) or UDim2.new(0,2,0.5,-10),BackgroundColor3=v and Color3.new(1,1,1) or TDIM}):Play()
            TweenSvc:Create(lbl,TweenInfo.new(0.2),{TextColor3=v and TABON or TXT}):Play()
        end)
    end
    local lastClick=0
    btn.MouseButton1Click:Connect(function()
        local now=tick(); if now-lastClick<0.1 then return end; lastClick=now; SetState(not state)
    end)
    return btn,lbl,SetState,function() return state end
end
local function MakeButton(page,icon,label,order,accent)
    local row=MakeRow(page,order)
    local ico=Instance.new("TextLabel",row); ico.Size=UDim2.new(0,28,1,0); ico.Position=UDim2.new(0,8,0,0); ico.BackgroundTransparency=1; ico.Text=icon; ico.TextSize=isMobile and 18 or 16
    local lbl=Instance.new("TextLabel",row); lbl.Size=UDim2.new(1,-100,1,0); lbl.Position=UDim2.new(0,36,0,0); lbl.BackgroundTransparency=1; lbl.Text=label; lbl.TextColor3=TXT; lbl.Font=Enum.Font.Gotham; lbl.TextSize=FONT_BASE; lbl.TextXAlignment=Enum.TextXAlignment.Left
    local ab2=Instance.new("TextButton",row); ab2.Size=UDim2.new(0,60,0,isMobile and 30 or 26); ab2.Position=UDim2.new(1,-66,0.5,-(isMobile and 15 or 13)); ab2.BackgroundColor3=accent or ACC3; ab2.TextColor3=TABON; ab2.Font=Enum.Font.GothamBold; ab2.TextSize=11; ab2.Text="Aplicar"; ab2.BorderSizePixel=0; ab2.AutoButtonColor=false; Corner(7,ab2)
    ab2.MouseEnter:Connect(function() TweenSvc:Create(ab2,TweenInfo.new(0.1),{BackgroundColor3=BTNON}):Play() end)
    ab2.MouseLeave:Connect(function() TweenSvc:Create(ab2,TweenInfo.new(0.1),{BackgroundColor3=accent or ACC3}):Play() end)
    return ab2,lbl
end
local function MakeSectionLabel(page,txt,order)
    local lbl=Instance.new("TextLabel",page); lbl.Size=UDim2.new(1,-4,0,18); lbl.BackgroundTransparency=1; lbl.Text=txt; lbl.TextColor3=TDIM; lbl.Font=Enum.Font.GothamBold; lbl.TextSize=9; lbl.TextXAlignment=Enum.TextXAlignment.Left; lbl.LayoutOrder=order
    local pad=Instance.new("UIPadding",lbl); pad.PaddingLeft=UDim.new(0,6); return lbl
end
local function MakeSlider(page,labelTxt,order,getV,setV,step,minV,maxV,fmtFn)
    local SH = isMobile and 54 or 44
    local row=MakeRow(page,order); row.Size=UDim2.new(1,-4,0,SH)
    local il=Instance.new("TextLabel",row); il.Size=UDim2.new(0,130,0,20); il.Position=UDim2.new(0,8,0,3); il.BackgroundTransparency=1; il.Text=labelTxt; il.TextColor3=TXT; il.Font=Enum.Font.Gotham; il.TextSize=FONT_SM; il.TextXAlignment=Enum.TextXAlignment.Left
    local vl=Instance.new("TextLabel",row); vl.Size=UDim2.new(0,60,0,20); vl.Position=UDim2.new(1,-68,0,3); vl.BackgroundTransparency=1; vl.Text=fmtFn(getV()); vl.TextColor3=ACCON; vl.Font=Enum.Font.GothamBold; vl.TextSize=FONT_SM; vl.TextXAlignment=Enum.TextXAlignment.Right
    local TY = isMobile and 32 or 28
    local TH = isMobile and 8 or 6
    local track=Instance.new("Frame",row); track.Size=UDim2.new(1,-16,0,TH); track.Position=UDim2.new(0,8,0,TY); track.BackgroundColor3=BG4; track.BorderSizePixel=0; Corner(4,track)
    local fill=Instance.new("Frame",track); fill.Size=UDim2.new((getV()-minV)/(maxV-minV),0,1,0); fill.BackgroundColor3=ACC2; fill.BorderSizePixel=0; Corner(4,fill); Grad(ACC,ACC2,0,fill)
    local KS=isMobile and 16 or 12
    local knob=Instance.new("Frame",track); knob.Size=UDim2.new(0,KS,0,KS); knob.AnchorPoint=Vector2.new(0.5,0.5); knob.Position=UDim2.new((getV()-minV)/(maxV-minV),0,0.5,0); knob.BackgroundColor3=Color3.new(1,1,1); knob.BorderSizePixel=0; Corner(KS/2,knob); Stroke(ACC2,1,knob)
    local dragging=false
    local function Upd(pct)
        pct=math.clamp(pct,0,1); local v=minV+math.floor((pct*(maxV-minV))/step+0.5)*step; v=math.clamp(v,minV,maxV); setV(v)
        local fp=(v-minV)/(maxV-minV); fill.Size=UDim2.new(fp,0,1,0); knob.Position=UDim2.new(fp,0,0.5,0); vl.Text=fmtFn(v)
    end
    track.InputBegan:Connect(function(i)
        if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
            dragging=true; Upd((i.Position.X-track.AbsolutePosition.X)/track.AbsoluteSize.X)
        end
    end)
    track.InputEnded:Connect(function(i)
        if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dragging=false end
    end)
    UIS.InputChanged:Connect(function(i)
        if dragging and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
            Upd((i.Position.X-track.AbsolutePosition.X)/track.AbsoluteSize.X)
        end
    end)
    return vl
end

-- ============================================
--  CONTEÚDO DAS ABAS
-- ============================================
local tracerLines = {}
_G._XenonTracerLines = tracerLines
local ord=0; local function O() ord=ord+1; return ord end

-- ── MAIN ──
do
    local function InfoCard(page,title,titleColor,lines,accentColor,o)
        local h=20+#lines*18+6
        local card=Instance.new("Frame",page); card.Size=UDim2.new(1,-4,0,h); card.BackgroundColor3=BG2; card.BorderSizePixel=0; card.LayoutOrder=o
        Corner(8,card); Stroke(SEPC,1,card)
        local ab=Instance.new("Frame",card); ab.Size=UDim2.new(0,2,0.6,0); ab.Position=UDim2.new(0,0,0.2,0); ab.BackgroundColor3=accentColor or ACC2; ab.BorderSizePixel=0; Corner(2,ab)
        local tl=Instance.new("TextLabel",card); tl.Size=UDim2.new(1,-12,0,18); tl.Position=UDim2.new(0,10,0,4); tl.BackgroundTransparency=1; tl.Text=title; tl.TextColor3=titleColor or ACCON; tl.Font=Enum.Font.GothamBold; tl.TextSize=13; tl.TextXAlignment=Enum.TextXAlignment.Left
        for i,line in ipairs(lines) do
            local ll=Instance.new("TextLabel",card); ll.Size=UDim2.new(1,-12,0,14); ll.Position=UDim2.new(0,10,0,22+(i-1)*16); ll.BackgroundTransparency=1; ll.Text=line; ll.TextColor3=TDIM; ll.Font=Enum.Font.Code; ll.TextSize=10; ll.TextXAlignment=Enum.TextXAlignment.Left
        end
        return card
    end
    InfoCard(pgMain,"Index Hub",ACCON,{"Versão: Alpha v20  |  Xenon Mod  |  Mobile ✓"},ACC2,O())
    InfoCard(pgMain,"Aviso",Color3.fromRGB(255,160,80),{"Algumas funções podem não funcionar corretamente.","Use por sua conta e risco."},Color3.fromRGB(200,100,50),O())
    InfoCard(pgMain,"Criadores",ACCON,{"iguin"},ACC2,O())
    local stCard=Instance.new("Frame",pgMain); stCard.Size=UDim2.new(1,-4,0,32); stCard.BackgroundColor3=BG2; stCard.BorderSizePixel=0; stCard.LayoutOrder=O(); Corner(8,stCard); Stroke(SEPC,1,stCard)
    local stLbl=Instance.new("TextLabel",stCard); stLbl.Size=UDim2.new(1,-12,1,0); stLbl.Position=UDim2.new(0,10,0,0); stLbl.BackgroundTransparency=1; stLbl.TextColor3=Color3.fromRGB(180,230,180); stLbl.Font=Enum.Font.Code; stLbl.TextSize=10; stLbl.TextXAlignment=Enum.TextXAlignment.Left; stLbl.Text="Status: ❤ -- │ Sem Time"
    local _stHum=LP.Character and LP.Character:FindFirstChildOfClass("Humanoid")
    LP.CharacterAdded:Connect(function(c) task.wait(0.5); _stHum=c:FindFirstChildOfClass("Humanoid") end)
    RegThread(task.spawn(function()
        while true do task.wait(2)
            if _stHum and _stHum.Parent then stLbl.Text="Status: ❤ "..math.floor(_stHum.Health).."/"..math.floor(_stHum.MaxHealth).." │ "..(LP.Team and LP.Team.Name:sub(1,10) or "Sem Time") end
        end
    end))
    if isMobile then InfoCard(pgMain,"Mobile",Color3.fromRGB(80,220,255),{"— Botão ✦ (topo esq.) → abre/fecha menu","— Minimizar (—) → vira bolinha arrastável","— Aimbot: detecta botão Fire do GunUI"},Color3.fromRGB(40,140,200),O()) end
end
ord=0

-- ── PLAYER ──
do
    MakeSectionLabel(pgPlayer,"  MOVIMENTO / PERSONAGEM",O())
    local bAFK_btn,_,bAFK_set,bAFK_get=MakeToggle(pgPlayer,"⏰","Anti-AFK",O())
    bAFK_set(true); _G.AntiAFK=true
    bAFK_btn.MouseButton1Click:Connect(function() task.defer(function() _G.AntiAFK=bAFK_get(); if _G.AntiAFK then EnviarAtivo() end end) end)

    local bFly_btn,_,_,bFly_get=MakeToggle(pgPlayer,"🪂","Fly  (W/A/S/D + Espaço/Ctrl)",O())
    bFly_btn.MouseButton1Click:Connect(function() task.defer(function() _G.Fly=bFly_get(); if _G.Fly then IniciarFly() else PararFly() end end) end)

    MakeSlider(pgPlayer,"  Velocidade Fly",O(),function() return flySpeed end,function(v) flySpeed=v end,5,10,200,function(v) return v.." st/s" end)

    local bNC_btn,_,_,bNC_get=MakeToggle(pgPlayer,"👻","NoClip",O())
    bNC_btn.MouseButton1Click:Connect(function() task.defer(function() _G.NoClip=bNC_get(); if not _G.NoClip then PararNoclip(); IniciarNoclip() end end) end)

    MakeSectionLabel(pgPlayer,"  APARÊNCIA",O())
    local copyRow=MakeRow(pgPlayer,O())
    local copyIco=Instance.new("TextLabel",copyRow); copyIco.Size=UDim2.new(0,28,1,0); copyIco.Position=UDim2.new(0,8,0,0); copyIco.BackgroundTransparency=1; copyIco.Text="👤"; copyIco.TextSize=16
    local copyLbl=Instance.new("TextLabel",copyRow); copyLbl.Size=UDim2.new(1,-180,1,0); copyLbl.Position=UDim2.new(0,36,0,0); copyLbl.BackgroundTransparency=1; copyLbl.Text="Copiar aparência de:"; copyLbl.TextColor3=TXT; copyLbl.Font=Enum.Font.Gotham; copyLbl.TextSize=FONT_SM; copyLbl.TextXAlignment=Enum.TextXAlignment.Left
    local copyIn=Instance.new("TextBox",copyRow); copyIn.Size=UDim2.new(0,80,0,isMobile and 32 or 26); copyIn.Position=UDim2.new(1,-138,0.5,-(isMobile and 16 or 13)); copyIn.BackgroundColor3=BG2; copyIn.TextColor3=TABON; copyIn.PlaceholderText="Nome/ID"; copyIn.PlaceholderColor3=TDIM; copyIn.Font=Enum.Font.Code; copyIn.TextSize=11; copyIn.Text=""; copyIn.BorderSizePixel=0; copyIn.ClearTextOnFocus=false; Corner(5,copyIn); Stroke(STKOFF,1,copyIn)
    local copyBtn=Instance.new("TextButton",copyRow); copyBtn.Size=UDim2.new(0,50,0,isMobile and 32 or 26); copyBtn.Position=UDim2.new(1,-54,0.5,-(isMobile and 16 or 13)); copyBtn.BackgroundColor3=ACC3; copyBtn.TextColor3=TABON; copyBtn.Font=Enum.Font.GothamBold; copyBtn.TextSize=11; copyBtn.Text="Copiar"; copyBtn.BorderSizePixel=0; copyBtn.AutoButtonColor=false; Corner(7,copyBtn)
    local isCopying=false
    copyBtn.MouseButton1Click:Connect(function()
        if isCopying then return end
        local input=copyIn.Text:match("^%s*(.-)%s*$"); if input=="" then copyLbl.Text="✗ Digite o nome"; task.delay(2,function() copyLbl.Text="Copiar aparência de:" end); return end
        isCopying=true; copyBtn.Text="..."; copyBtn.BackgroundColor3=BTNOFF
        task.spawn(function()
            copyLbl.Text="⏳ Buscando..."; local targetPlayer,uid=BuscarPlayer(input); local myChar=LP.Character
            if not myChar then copyLbl.Text="✗ Sem personagem"; task.delay(2,function() copyLbl.Text="Copiar aparência de:" end); isCopying=false; copyBtn.Text="Copiar"; copyBtn.BackgroundColor3=ACC3; return end
            local ok,msg=false,""
            if targetPlayer then
                if targetPlayer.Character then msg=CopiarAparenciaOnline(targetPlayer.Character,myChar); ok=true
                else ok,msg=CopiarAparenciaOffline(targetPlayer.UserId,myChar) end
            elseif uid then copyLbl.Text="⏳ Carregando..."; ok,msg=CopiarAparenciaOffline(uid,myChar)
            else copyLbl.Text="✗ Não encontrado"; task.delay(3,function() copyLbl.Text="Copiar aparência de:" end); isCopying=false; copyBtn.Text="Copiar"; copyBtn.BackgroundColor3=ACC3; return end
            if ok then
                copyLbl.Text="✓ "..(tostring(msg):sub(1,30))
                TweenSvc:Create(copyBtn,TweenInfo.new(0.1),{BackgroundColor3=Color3.fromRGB(0,150,80)}):Play()
                task.wait(0.4); TweenSvc:Create(copyBtn,TweenInfo.new(0.2),{BackgroundColor3=ACC3}):Play()
            else copyLbl.Text="✗ "..tostring(msg):sub(1,35) end
            task.delay(3,function() copyLbl.Text="Copiar aparência de:" end); isCopying=false; copyBtn.Text="Copiar"; copyBtn.BackgroundColor3=ACC3
        end)
    end)

    local resetRow=MakeRow(pgPlayer,O())
    local resetIco=Instance.new("TextLabel",resetRow); resetIco.Size=UDim2.new(0,28,1,0); resetIco.Position=UDim2.new(0,8,0,0); resetIco.BackgroundTransparency=1; resetIco.Text="🔄"; resetIco.TextSize=16
    local resetLbl=Instance.new("TextLabel",resetRow); resetLbl.Size=UDim2.new(1,-100,1,0); resetLbl.Position=UDim2.new(0,36,0,0); resetLbl.BackgroundTransparency=1; resetLbl.Text="Resetar aparência"; resetLbl.TextColor3=TXT; resetLbl.Font=Enum.Font.Gotham; resetLbl.TextSize=FONT_BASE; resetLbl.TextXAlignment=Enum.TextXAlignment.Left
    local resetBtn=Instance.new("TextButton",resetRow); resetBtn.Size=UDim2.new(0,60,0,isMobile and 32 or 26); resetBtn.Position=UDim2.new(1,-66,0.5,-(isMobile and 16 or 13)); resetBtn.BackgroundColor3=Color3.fromRGB(90,30,30); resetBtn.TextColor3=Color3.fromRGB(255,150,150); resetBtn.Font=Enum.Font.GothamBold; resetBtn.TextSize=11; resetBtn.Text="Reset"; resetBtn.BorderSizePixel=0; resetBtn.AutoButtonColor=false; Corner(7,resetBtn)
    resetBtn.MouseButton1Click:Connect(function()
        task.spawn(function()
            local hum=LP.Character and LP.Character:FindFirstChildOfClass("Humanoid"); if not hum then return end
            local ok=pcall(function() hum:ApplyDescription(Players:GetHumanoidDescriptionFromUserId(LP.UserId)) end)
            if ok then TweenSvc:Create(resetBtn,TweenInfo.new(0.1),{BackgroundColor3=Color3.fromRGB(0,120,60)}):Play(); task.wait(0.4); TweenSvc:Create(resetBtn,TweenInfo.new(0.2),{BackgroundColor3=Color3.fromRGB(90,30,30)}):Play() end
        end)
    end)

    MakeSectionLabel(pgPlayer,"  CARRO",O())
    local CARROS={"Jeep","Scudera","Ranger"}; local carSelecionado=CARROS[1]; local carSelLbl
    local carSelRow=MakeRow(pgPlayer,O())
    local carSelIco=Instance.new("TextLabel",carSelRow); carSelIco.Size=UDim2.new(0,28,1,0); carSelIco.Position=UDim2.new(0,8,0,0); carSelIco.BackgroundTransparency=1; carSelIco.Text="🚗"; carSelIco.TextSize=16
    carSelLbl=Instance.new("TextLabel",carSelRow); carSelLbl.Size=UDim2.new(1,-12,1,0); carSelLbl.Position=UDim2.new(0,36,0,0); carSelLbl.BackgroundTransparency=1; carSelLbl.Text="Carro: "..carSelecionado; carSelLbl.TextColor3=TXT; carSelLbl.Font=Enum.Font.Gotham; carSelLbl.TextSize=FONT_BASE; carSelLbl.TextXAlignment=Enum.TextXAlignment.Left
    local carBtnFrame=Instance.new("Frame",pgPlayer); carBtnFrame.Size=UDim2.new(1,-4,0,36); carBtnFrame.BackgroundTransparency=true; carBtnFrame.LayoutOrder=O()
    local cbl=Instance.new("UIListLayout",carBtnFrame); cbl.FillDirection=Enum.FillDirection.Horizontal; cbl.Padding=UDim.new(0,4); cbl.SortOrder=Enum.SortOrder.LayoutOrder
    local carBtns={}
    for i,nome in ipairs(CARROS) do
        local cb=Instance.new("TextButton",carBtnFrame); cb.Size=UDim2.new(0,90,1,0); cb.LayoutOrder=i; cb.BackgroundColor3=(nome==carSelecionado) and ACC3 or BTNOFF; cb.TextColor3=TABON; cb.Font=Enum.Font.GothamBold; cb.TextSize=11; cb.Text=nome; cb.BorderSizePixel=0; cb.AutoButtonColor=false; Corner(7,cb)
        cb.MouseButton1Click:Connect(function()
            carSelecionado=nome; carSelLbl.Text="Carro: "..nome
            for _,b in pairs(carBtns) do TweenSvc:Create(b,TweenInfo.new(0.1),{BackgroundColor3=BTNOFF}):Play() end
            TweenSvc:Create(cb,TweenInfo.new(0.1),{BackgroundColor3=ACC3}):Play()
        end)
        table.insert(carBtns,cb)
    end
    local carRow=MakeRow(pgPlayer,O())
    local carIco=Instance.new("TextLabel",carRow); carIco.Size=UDim2.new(0,28,1,0); carIco.Position=UDim2.new(0,8,0,0); carIco.BackgroundTransparency=1; carIco.Text="📍"; carIco.TextSize=16
    local carLbl=Instance.new("TextLabel",carRow); carLbl.Size=UDim2.new(1,-180,1,0); carLbl.Position=UDim2.new(0,36,0,0); carLbl.BackgroundTransparency=1; carLbl.Text="Perto de:"; carLbl.TextColor3=TXT; carLbl.Font=Enum.Font.Gotham; carLbl.TextSize=FONT_SM; carLbl.TextXAlignment=Enum.TextXAlignment.Left
    local carIn=Instance.new("TextBox",carRow); carIn.Size=UDim2.new(0,72,0,isMobile and 32 or 26); carIn.Position=UDim2.new(1,-128,0.5,-(isMobile and 16 or 13)); carIn.BackgroundColor3=BG2; carIn.TextColor3=TABON; carIn.PlaceholderText="Mim"; carIn.PlaceholderColor3=TDIM; carIn.Font=Enum.Font.Code; carIn.TextSize=10; carIn.Text=""; carIn.BorderSizePixel=0; carIn.ClearTextOnFocus=false; Corner(5,carIn); Stroke(STKOFF,1,carIn)
    local carBtn=Instance.new("TextButton",carRow); carBtn.Size=UDim2.new(0,50,0,isMobile and 32 or 26); carBtn.Position=UDim2.new(1,-54,0.5,-(isMobile and 16 or 13)); carBtn.BackgroundColor3=Color3.fromRGB(0,80,160); carBtn.TextColor3=TABON; carBtn.Font=Enum.Font.GothamBold; carBtn.TextSize=11; carBtn.Text="Spawn"; carBtn.BorderSizePixel=0; carBtn.AutoButtonColor=false; Corner(7,carBtn)
    carBtn.MouseButton1Click:Connect(function()
        task.spawn(function()
            local RS=game:GetService("ReplicatedStorage"); local char=LP.Character
            if not char then carLbl.Text="✗ Sem char"; task.delay(2,function() carLbl.Text="Perto de:" end); return end
            local spawnPos=char:GetPivot().Position
            local ti=carIn.Text:match("^%s*(.-)%s*$")
            if ti~="" then local il=ti:lower(); for _,p in pairs(Players:GetPlayers()) do if p.Character and (p.Name:lower():find(il,1,true) or p.DisplayName:lower():find(il,1,true)) then spawnPos=p.Character:GetPivot().Position; break end end end
            local cf=CFrame.new(spawnPos+Vector3.new(5,0,0)); local ok=false
            pcall(function() local sc=RS:FindFirstChild("SpawnCar"); if sc and sc:IsA("RemoteEvent") then sc:FireServer(carSelecionado,cf); ok=true end end)
            if not ok then pcall(function() local sc=RS:FindFirstChild("SpawnCar"); if sc and sc:IsA("RemoteEvent") then sc:FireServer(carSelecionado); ok=true end end) end
            if ok then carLbl.Text="✓ "..carSelecionado; TweenSvc:Create(carBtn,TweenInfo.new(0.1),{BackgroundColor3=Color3.fromRGB(0,150,80)}):Play(); task.wait(0.4); TweenSvc:Create(carBtn,TweenInfo.new(0.2),{BackgroundColor3=Color3.fromRGB(0,80,160)}):Play()
            else carLbl.Text="✗ SpawnCar não encontrado" end
            task.delay(3,function() carLbl.Text="Perto de:" end)
        end)
    end)
    local delCarRow=MakeRow(pgPlayer,O())
    local delIco=Instance.new("TextLabel",delCarRow); delIco.Size=UDim2.new(0,28,1,0); delIco.Position=UDim2.new(0,8,0,0); delIco.BackgroundTransparency=1; delIco.Text="🗑"; delIco.TextSize=16
    local delLbl=Instance.new("TextLabel",delCarRow); delLbl.Size=UDim2.new(1,-100,1,0); delLbl.Position=UDim2.new(0,36,0,0); delLbl.BackgroundTransparency=1; delLbl.Text="Deletar meu carro"; delLbl.TextColor3=TXT; delLbl.Font=Enum.Font.Gotham; delLbl.TextSize=FONT_BASE; delLbl.TextXAlignment=Enum.TextXAlignment.Left
    local delBtn=Instance.new("TextButton",delCarRow); delBtn.Size=UDim2.new(0,60,0,isMobile and 32 or 26); delBtn.Position=UDim2.new(1,-66,0.5,-(isMobile and 16 or 13)); delBtn.BackgroundColor3=Color3.fromRGB(100,30,30); delBtn.TextColor3=Color3.fromRGB(255,150,150); delBtn.Font=Enum.Font.GothamBold; delBtn.TextSize=11; delBtn.Text="Delete"; delBtn.BorderSizePixel=0; delBtn.AutoButtonColor=false; Corner(7,delBtn)
    delBtn.MouseButton1Click:Connect(function()
        pcall(function() local dc=game:GetService("ReplicatedStorage"):FindFirstChild("DeleteCar"); if dc and dc:IsA("RemoteEvent") then dc:FireServer() end end)
        TweenSvc:Create(delBtn,TweenInfo.new(0.1),{BackgroundColor3=Color3.fromRGB(0,120,60)}):Play(); task.wait(0.4); TweenSvc:Create(delBtn,TweenInfo.new(0.2),{BackgroundColor3=Color3.fromRGB(100,30,30)}):Play()
    end)

    MakeSectionLabel(pgPlayer,"  AUTO JJS",O())
    local jjsTempoMin=2.5; local jjsTempoMax=4.0; local jjsAtivo=false; local jjsThread=nil
    local UNIDADES={"","UM","DOIS","TRÊS","QUATRO","CINCO","SEIS","SETE","OITO","NOVE","DEZ","ONZE","DOZE","TREZE","QUATORZE","QUINZE","DEZESSEIS","DEZESSETE","DEZOITO","DEZENOVE"}
    local DEZENAS={"","","VINTE","TRINTA","QUARENTA","CINQUENTA","SESSENTA","SETENTA","OITENTA","NOVENTA"}
    local CENTENAS={"","CEM","DUZENTOS","TREZENTOS","QUATROCENTOS","QUINHENTOS","SEISCENTOS","SETECENTOS","OITOCENTOS","NOVECENTOS"}
    local function NumPorExtenso(n)
        if n==0 then return "ZERO" end
        local neg=n<0; n=math.abs(math.floor(n)); local partes={}
        local function bloco(v)
            local s=""; local c2=math.floor(v/100); v=v%100; local d=math.floor(v/10); local u=v%10
            if c2>0 then if c2==1 and(d>0 or u>0) then s=s.."CENTO " else s=s..CENTENAS[c2+1].." " end end
            if v>=1 and v<=19 then s=s..UNIDADES[v+1] elseif d>0 then s=s..DEZENAS[d+1]; if u>0 then s=s.." E "..UNIDADES[u+1] end end
            return s:match("^%s*(.-)%s*$")
        end
        if n>=1000000 then local m=math.floor(n/1000000); table.insert(partes,bloco(m)..(m==1 and " MILHÃO" or " MILHÕES")); n=n%1000000 end
        if n>=1000 then local k=math.floor(n/1000); table.insert(partes,bloco(k).." MIL"); n=n%1000 end
        if n>0 then table.insert(partes,bloco(n)) end
        return (neg and "MENOS " or "")..table.concat(partes," E ")
    end
    local _chatChannel=nil; local _chatRemote=nil; local _chatFound=false
    local function DescobriirChatRemote()
        if _chatFound then return end
        pcall(function() local tcs=game:GetService("TextChatService"); local channels=tcs:FindFirstChild("TextChannels"); if channels then local ch=channels:FindFirstChild("RBXGeneral") or channels:FindFirstChildOfClass("TextChannel"); if ch then _chatChannel=ch; _chatFound=true; return end end; local ch2=tcs:FindFirstChildOfClass("TextChannel"); if ch2 then _chatChannel=ch2; _chatFound=true end end)
        if _chatFound then return end
        pcall(function() local RS2=game:GetService("ReplicatedStorage"); local dc=RS2:FindFirstChild("DefaultChatSystemChatEvents"); if dc then local r=dc:FindFirstChild("SayMessageRequest"); if r and r:IsA("RemoteEvent") then _chatRemote=r; _chatFound=true end end end)
    end
    local function EnviarMensagem(texto)
        if _chatChannel then local ok=pcall(function() _chatChannel:SendAsync(texto) end); if ok then return true end; _chatChannel=nil; _chatFound=false end
        if _chatRemote then local ok1=pcall(function() _chatRemote:FireServer(texto,"All") end); if ok1 then return true end; local ok2=pcall(function() _chatRemote:FireServer(texto) end); if ok2 then return true end; _chatRemote=nil; _chatFound=false end
        return false
    end
    local function EnviarJJS(numero,prefix)
        local extenso=NumPorExtenso(numero); if extenso=="" then return end
        local msg=extenso..(prefix or "")
        if not _chatFound then DescobriirChatRemote() end
        local ok=EnviarMensagem(msg)
        if not ok then _chatFound=false; DescobriirChatRemote(); EnviarMensagem(msg) end
    end
    RegThread(task.spawn(function() task.wait(2); DescobriirChatRemote() end))
    local function PararJJS() if jjsThread then pcall(function() task.cancel(jjsThread) end); jjsThread=nil end; jjsAtivo=false end
    local jjsInicioRow=MakeRow(pgPlayer,O())
    local jjsInicioIco=Instance.new("TextLabel",jjsInicioRow); jjsInicioIco.Size=UDim2.new(0,28,1,0); jjsInicioIco.Position=UDim2.new(0,8,0,0); jjsInicioIco.BackgroundTransparency=1; jjsInicioIco.Text="🔢"; jjsInicioIco.TextSize=15
    local jjsInicioLbl=Instance.new("TextLabel",jjsInicioRow); jjsInicioLbl.Size=UDim2.new(0,55,1,0); jjsInicioLbl.Position=UDim2.new(0,36,0,0); jjsInicioLbl.BackgroundTransparency=1; jjsInicioLbl.Text="Início:"; jjsInicioLbl.TextColor3=TXT; jjsInicioLbl.Font=Enum.Font.Gotham; jjsInicioLbl.TextSize=FONT_SM; jjsInicioLbl.TextXAlignment=Enum.TextXAlignment.Left
    local jjsInicioIn=Instance.new("TextBox",jjsInicioRow); jjsInicioIn.Size=UDim2.new(0,72,0,isMobile and 32 or 26); jjsInicioIn.Position=UDim2.new(0,95,0.5,-(isMobile and 16 or 13)); jjsInicioIn.BackgroundColor3=BG2; jjsInicioIn.TextColor3=TABON; jjsInicioIn.PlaceholderText="1"; jjsInicioIn.PlaceholderColor3=TDIM; jjsInicioIn.Font=Enum.Font.Code; jjsInicioIn.TextSize=11; jjsInicioIn.Text=""; jjsInicioIn.BorderSizePixel=0; jjsInicioIn.ClearTextOnFocus=false; Corner(5,jjsInicioIn); Stroke(STKOFF,1,jjsInicioIn)
    local jjsFimLbl2=Instance.new("TextLabel",jjsInicioRow); jjsFimLbl2.Size=UDim2.new(0,28,1,0); jjsFimLbl2.Position=UDim2.new(0,174,0,0); jjsFimLbl2.BackgroundTransparency=1; jjsFimLbl2.Text="Fim:"; jjsFimLbl2.TextColor3=TXT; jjsFimLbl2.Font=Enum.Font.Gotham; jjsFimLbl2.TextSize=FONT_SM; jjsFimLbl2.TextXAlignment=Enum.TextXAlignment.Left
    local jjsFimIn=Instance.new("TextBox",jjsInicioRow); jjsFimIn.Size=UDim2.new(0,72,0,isMobile and 32 or 26); jjsFimIn.Position=UDim2.new(0,206,0.5,-(isMobile and 16 or 13)); jjsFimIn.BackgroundColor3=BG2; jjsFimIn.TextColor3=TABON; jjsFimIn.PlaceholderText="100"; jjsFimIn.PlaceholderColor3=TDIM; jjsFimIn.Font=Enum.Font.Code; jjsFimIn.TextSize=11; jjsFimIn.Text=""; jjsFimIn.BorderSizePixel=0; jjsFimIn.ClearTextOnFocus=false; Corner(5,jjsFimIn); Stroke(STKOFF,1,jjsFimIn)
    jjsInicioIn:GetPropertyChangedSignal("Text"):Connect(function() jjsInicioIn.Text=jjsInicioIn.Text:gsub("[^%d%-]","") end)
    jjsFimIn:GetPropertyChangedSignal("Text"):Connect(function() jjsFimIn.Text=jjsFimIn.Text:gsub("[^%d%-]","") end)
    local jjsOptRow=MakeRow(pgPlayer,O())
    local jjsOptIco=Instance.new("TextLabel",jjsOptRow); jjsOptIco.Size=UDim2.new(0,28,1,0); jjsOptIco.Position=UDim2.new(0,8,0,0); jjsOptIco.BackgroundTransparency=1; jjsOptIco.Text="⚙"; jjsOptIco.TextSize=15
    local jjsPrefLbl=Instance.new("TextLabel",jjsOptRow); jjsPrefLbl.Size=UDim2.new(0,60,1,0); jjsPrefLbl.Position=UDim2.new(0,36,0,0); jjsPrefLbl.BackgroundTransparency=1; jjsPrefLbl.Text="Prefixo:"; jjsPrefLbl.TextColor3=TXT; jjsPrefLbl.Font=Enum.Font.Gotham; jjsPrefLbl.TextSize=FONT_SM; jjsPrefLbl.TextXAlignment=Enum.TextXAlignment.Left
    local jjsPrefIn=Instance.new("TextBox",jjsOptRow); jjsPrefIn.Size=UDim2.new(0,80,0,isMobile and 32 or 26); jjsPrefIn.Position=UDim2.new(0,98,0.5,-(isMobile and 16 or 13)); jjsPrefIn.BackgroundColor3=BG2; jjsPrefIn.TextColor3=TABON; jjsPrefIn.PlaceholderText="opcional"; jjsPrefIn.PlaceholderColor3=TDIM; jjsPrefIn.Font=Enum.Font.Code; jjsPrefIn.TextSize=10; jjsPrefIn.Text=""; jjsPrefIn.BorderSizePixel=0; jjsPrefIn.ClearTextOnFocus=false; Corner(5,jjsPrefIn); Stroke(STKOFF,1,jjsPrefIn)
    MakeSlider(pgPlayer,"  ⏱ Tempo Mín (s)",O(),function() return math.floor(jjsTempoMin*10) end,function(v) jjsTempoMin=v/10; if jjsTempoMin>jjsTempoMax then jjsTempoMax=jjsTempoMin end end,1,5,150,function(v) return string.format("%.1fs",v/10) end)
    MakeSlider(pgPlayer,"  ⏱ Tempo Máx (s)",O(),function() return math.floor(jjsTempoMax*10) end,function(v) jjsTempoMax=v/10; if jjsTempoMax<jjsTempoMin then jjsTempoMin=jjsTempoMax end end,1,5,150,function(v) return string.format("%.1fs",v/10) end)
    local jjsCtrlRow=MakeRow(pgPlayer,O())
    local jjsCtrlIco=Instance.new("TextLabel",jjsCtrlRow); jjsCtrlIco.Size=UDim2.new(0,28,1,0); jjsCtrlIco.Position=UDim2.new(0,8,0,0); jjsCtrlIco.BackgroundTransparency=1; jjsCtrlIco.Text="▶"; jjsCtrlIco.TextSize=15
    local jjsCtrlLbl=Instance.new("TextLabel",jjsCtrlRow); jjsCtrlLbl.Size=UDim2.new(1,-130,1,0); jjsCtrlLbl.Position=UDim2.new(0,36,0,0); jjsCtrlLbl.BackgroundTransparency=1; jjsCtrlLbl.Text="Auto JJs"; jjsCtrlLbl.TextColor3=TXT; jjsCtrlLbl.Font=Enum.Font.Gotham; jjsCtrlLbl.TextSize=FONT_BASE; jjsCtrlLbl.TextXAlignment=Enum.TextXAlignment.Left
    local jjsPlayBtn=Instance.new("TextButton",jjsCtrlRow); jjsPlayBtn.Size=UDim2.new(0,80,0,isMobile and 32 or 26); jjsPlayBtn.Position=UDim2.new(1,-86,0.5,-(isMobile and 16 or 13)); jjsPlayBtn.BackgroundColor3=Color3.fromRGB(0,130,70); jjsPlayBtn.TextColor3=Color3.fromRGB(200,255,220); jjsPlayBtn.Font=Enum.Font.GothamBold; jjsPlayBtn.TextSize=11; jjsPlayBtn.Text="▶ Iniciar"; jjsPlayBtn.BorderSizePixel=0; jjsPlayBtn.AutoButtonColor=false; Corner(7,jjsPlayBtn)
    jjsPlayBtn.MouseButton1Click:Connect(function()
        if jjsAtivo then PararJJS(); jjsPlayBtn.Text="▶ Iniciar"; jjsPlayBtn.BackgroundColor3=Color3.fromRGB(0,130,70); jjsCtrlLbl.Text="Auto JJs"; jjsCtrlIco.Text="▶"; return end
        local startNum=tonumber(jjsInicioIn.Text); local endNum=tonumber(jjsFimIn.Text); local prefix=jjsPrefIn.Text or ""
        if not startNum or not endNum then jjsCtrlLbl.Text="✗ Preencha início e fim"; task.delay(2,function() jjsCtrlLbl.Text="Auto JJs" end); return end
        if startNum>endNum then jjsCtrlLbl.Text="✗ Início > Fim"; task.delay(2,function() jjsCtrlLbl.Text="Auto JJs" end); return end
        jjsAtivo=true; jjsPlayBtn.Text="■ Parar"; jjsPlayBtn.BackgroundColor3=Color3.fromRGB(150,30,30); jjsCtrlIco.Text="■"
        jjsThread=task.spawn(function()
            for n=startNum,endNum do
                if not jjsAtivo then break end
                jjsCtrlLbl.Text="⏳ "..n.."/"..endNum
                EnviarJJS(n,prefix)
                if n<endNum then task.wait(jjsTempoMin+math.random()*(jjsTempoMax-jjsTempoMin)) end
            end
            PararJJS(); jjsPlayBtn.Text="▶ Iniciar"; jjsPlayBtn.BackgroundColor3=Color3.fromRGB(0,130,70); jjsCtrlLbl.Text="✓ Concluído!"; jjsCtrlIco.Text="▶"
            task.delay(3,function() jjsCtrlLbl.Text="Auto JJs" end)
        end)
    end)
end
ord=0

-- ── ESP ──
do
    MakeSectionLabel(pgESP,"  ESP / OVERHEAD",O())
    local bESP_btn,_,_,bESP_get=MakeToggle(pgESP,"👁","ESP  (Billboard + Distância + HP)",O())
    bESP_btn.MouseButton1Click:Connect(function()
        task.defer(function()
            _G.ESP=bESP_get()
            if not _G.ESP then
                -- Destrói todos os billboards imediatamente
                for _, p in pairs(Players:GetPlayers()) do
                    if p~=LP then
                        local c2=espCache[p]
                        if c2 then if c2.bb then pcall(function() c2.bb:Destroy() end) end; espCache[p]=nil end
                        if p.Character then
                            local head=p.Character:FindFirstChild("Head")
                            if head then local bb=head:FindFirstChild("XenonESP_BB"); if bb then pcall(function() bb:Destroy() end) end end
                        end
                    end
                end
            end
        end)
    end)
    MakeSectionLabel(pgESP,"  TRACER",O())
    local bTracer_btn,_,_,bTracer_get=MakeToggle(pgESP,"📍","Tracer  (branco = visível / vermelho = tampado)",O())
    bTracer_btn.MouseButton1Click:Connect(function()
        task.defer(function()
            _G.Tracer=bTracer_get()
            if not _G.Tracer then
                for p,ln in pairs(tracerLines) do pcall(function() ln.Visible=false; ln:Remove() end); tracerLines[p]=nil end
            end
        end)
    end)
    local ti=Instance.new("Frame",pgESP); ti.Size=UDim2.new(1,-4,0,26); ti.BackgroundColor3=BG3; ti.BorderSizePixel=0; ti.LayoutOrder=O(); Corner(6,ti); Stroke(SEPC,1,ti)
    local tiLbl=Instance.new("TextLabel",ti); tiLbl.Size=UDim2.new(1,-12,1,0); tiLbl.Position=UDim2.new(0,8,0,0); tiLbl.BackgroundTransparency=1; tiLbl.Text="Linha parte do seu char até cada inimigo na tela"; tiLbl.TextColor3=TDIM; tiLbl.Font=Enum.Font.Code; tiLbl.TextSize=9; tiLbl.TextXAlignment=Enum.TextXAlignment.Left
end
ord=0

-- ── AIMBOT ──
do
    MakeSectionLabel(pgAimbot,"  AIMBOT",O())
    local bAim_btn,_,_,bAim_get=MakeToggle(pgAimbot,"🎯","Aimbot",O())
    bAim_btn.MouseButton1Click:Connect(function() task.defer(function() _G.Aimbot=bAim_get() end) end)
    if isMobile then
        local mi=Instance.new("Frame",pgAimbot); mi.Size=UDim2.new(1,-4,0,36); mi.BackgroundColor3=BG3; mi.BorderSizePixel=0; mi.LayoutOrder=O(); Corner(6,mi); Stroke(SEPC,1,mi)
        local miL=Instance.new("TextLabel",mi); miL.Size=UDim2.new(1,-12,1,0); miL.Position=UDim2.new(0,8,0,0); miL.BackgroundTransparency=1; miL.Text="📱 Mobile: ativa ao segurar o botão Fire (GunUI > MobileButtons > Fire)"; miL.TextColor3=Color3.fromRGB(80,220,255); miL.Font=Enum.Font.Code; miL.TextSize=10; miL.TextXAlignment=Enum.TextXAlignment.Left; miL.TextWrapped=true
    end
    MakeSectionLabel(pgAimbot,"  CONFIGURAÇÕES",O())
    MakeSlider(pgAimbot,"  FOV (px)",O(),function() return AIMBOT_RADIUS end,function(v) AIMBOT_RADIUS=v end,25,50,800,function(v) return v.."px" end)
    MakeSlider(pgAimbot,"  Suavidade",O(),function() return math.floor(AIMBOT_SMOOTH*100) end,function(v) AIMBOT_SMOOTH=v/100 end,5,5,100,function(v) return v.."%" end)
    local ir=Instance.new("Frame",pgAimbot); ir.Size=UDim2.new(1,-4,0,26); ir.BackgroundColor3=BG3; ir.BorderSizePixel=0; ir.LayoutOrder=O(); Corner(6,ir); Stroke(SEPC,1,ir)
    local il=Instance.new("TextLabel",ir); il.Size=UDim2.new(1,-12,1,0); il.Position=UDim2.new(0,8,0,0); il.BackgroundTransparency=1; il.Text="←→=FOV  Z/X=Smooth  Clique/Fire=mira"; il.TextColor3=TDIM; il.Font=Enum.Font.Code; il.TextSize=9; il.TextXAlignment=Enum.TextXAlignment.Left
end
ord=0

-- ── VISUAL ──
do
    MakeSectionLabel(pgVisual,"  MAPA / AMBIENTE",O())
    local bSmooth_btn,_=MakeButton(pgVisual,"🧱","Smooth Plastic + Sem Textura/Decal",O())
    bSmooth_btn.MouseButton1Click:Connect(function()
        semTextura=true; AplicarMapa()
        TweenSvc:Create(bSmooth_btn,TweenInfo.new(0.1),{BackgroundColor3=Color3.fromRGB(0,80,40)}):Play()
        task.wait(0.4); TweenSvc:Create(bSmooth_btn,TweenInfo.new(0.2),{BackgroundColor3=ACC3}):Play()
    end)
    local bSombra_btn,_,_,bSombra_get=MakeToggle(pgVisual,"☁","Sem Sombra",O())
    bSombra_btn.MouseButton1Click:Connect(function() semSombra=bSombra_get(); AplicarMapa() end)
    MakeSectionLabel(pgVisual,"  VEGETAÇÃO",O())
    local bArvore_btn,_=MakeButton(pgVisual,"🌲","Remover Árvores (Modelos 2+ Meshes)",O()); bArvore_btn.Text="Remover"
    bArvore_btn.MouseButton1Click:Connect(function()
        RemoverArvores()
        TweenSvc:Create(bArvore_btn,TweenInfo.new(0.1),{BackgroundColor3=Color3.fromRGB(0,80,40)}):Play()
        task.wait(0.5); TweenSvc:Create(bArvore_btn,TweenInfo.new(0.2),{BackgroundColor3=ACC3}):Play()
    end)
end
ord=0

-- ── FERRAMENTAS ──
do
    MakeSectionLabel(pgTools,"  CHAT",O())
    local bClog,_=MakeButton(pgTools,"💬","Chat Logs — busca por texto e pessoa",O())
    bClog.Text="Abrir"; bClog.Size=UDim2.new(0,50,0,isMobile and 32 or 26)
    bClog.MouseButton1Click:Connect(function()
        AbrirChatLogs()
        TweenSvc:Create(bClog,TweenInfo.new(0.1),{BackgroundColor3=Color3.fromRGB(80,40,130)}):Play()
        task.wait(0.3); TweenSvc:Create(bClog,TweenInfo.new(0.2),{BackgroundColor3=ACC3}):Play()
    end)

    MakeSectionLabel(pgTools,"  GUIS DO JOGO",O())

    local bLoja,lblLoja=MakeButton(pgTools,"🔫","LojaDeArmasGUI",O())
    bLoja.Text="Toggle"; bLoja.Size=UDim2.new(0,55,0,isMobile and 32 or 26)
    bLoja.MouseButton1Click:Connect(function()
        AbrirGuiJogo("LojaDeArmasGUI")
        TweenSvc:Create(bLoja,TweenInfo.new(0.1),{BackgroundColor3=Color3.fromRGB(0,100,60)}):Play()
        task.wait(0.3); TweenSvc:Create(bLoja,TweenInfo.new(0.2),{BackgroundColor3=ACC3}):Play()
    end)

    local bFard,lblFard=MakeButton(pgTools,"👕","FardamentosGUI",O())
    bFard.Text="Toggle"; bFard.Size=UDim2.new(0,55,0,isMobile and 32 or 26)
    bFard.MouseButton1Click:Connect(function()
        AbrirGuiJogo("FardamentosGUI")
        TweenSvc:Create(bFard,TweenInfo.new(0.1),{BackgroundColor3=Color3.fromRGB(0,100,60)}):Play()
        task.wait(0.3); TweenSvc:Create(bFard,TweenInfo.new(0.2),{BackgroundColor3=ACC3}):Play()
    end)

    local gi=Instance.new("Frame",pgTools); gi.Size=UDim2.new(1,-4,0,38); gi.BackgroundColor3=BG3; gi.BorderSizePixel=0; gi.LayoutOrder=O(); Corner(6,gi); Stroke(SEPC,1,gi)
    local giL=Instance.new("TextLabel",gi); giL.Size=UDim2.new(1,-12,1,0); giL.Position=UDim2.new(0,8,0,0); giL.BackgroundTransparency=1; giL.TextWrapped=true; giL.Text="Se o nome não funcionar, use Debug > Print PlayerGui pra achar o nome correto."; giL.TextColor3=TDIM; giL.Font=Enum.Font.Code; giL.TextSize=9; giL.TextXAlignment=Enum.TextXAlignment.Left

    MakeSectionLabel(pgTools,"  ABRIR GUI CUSTOMIZADA",O())
    local customRow=MakeRow(pgTools,O())
    local customIco=Instance.new("TextLabel",customRow); customIco.Size=UDim2.new(0,28,1,0); customIco.Position=UDim2.new(0,8,0,0); customIco.BackgroundTransparency=1; customIco.Text="🔍"; customIco.TextSize=16
    local customLbl=Instance.new("TextLabel",customRow); customLbl.Size=UDim2.new(1,-180,1,0); customLbl.Position=UDim2.new(0,36,0,0); customLbl.BackgroundTransparency=1; customLbl.Text="Nome:"; customLbl.TextColor3=TXT; customLbl.Font=Enum.Font.Gotham; customLbl.TextSize=FONT_SM; customLbl.TextXAlignment=Enum.TextXAlignment.Left
    local customIn=Instance.new("TextBox",customRow); customIn.Size=UDim2.new(0,90,0,isMobile and 32 or 26); customIn.Position=UDim2.new(1,-148,0.5,-(isMobile and 16 or 13)); customIn.BackgroundColor3=BG2; customIn.TextColor3=TABON; customIn.PlaceholderText="NomeGUI"; customIn.PlaceholderColor3=TDIM; customIn.Font=Enum.Font.Code; customIn.TextSize=10; customIn.Text=""; customIn.BorderSizePixel=0; customIn.ClearTextOnFocus=false; Corner(5,customIn); Stroke(STKOFF,1,customIn)
    local customBtn=Instance.new("TextButton",customRow); customBtn.Size=UDim2.new(0,50,0,isMobile and 32 or 26); customBtn.Position=UDim2.new(1,-54,0.5,-(isMobile and 16 or 13)); customBtn.BackgroundColor3=ACC3; customBtn.TextColor3=TABON; customBtn.Font=Enum.Font.GothamBold; customBtn.TextSize=11; customBtn.Text="Abrir"; customBtn.BorderSizePixel=0; customBtn.AutoButtonColor=false; Corner(7,customBtn)
    customBtn.MouseButton1Click:Connect(function()
        local nome=customIn.Text:match("^%s*(.-)%s*$")
        if nome~="" then
            AbrirGuiJogo(nome); customLbl.Text="✓ Toggle: "..nome
            TweenSvc:Create(customBtn,TweenInfo.new(0.1),{BackgroundColor3=Color3.fromRGB(0,100,60)}):Play()
            task.wait(0.3); TweenSvc:Create(customBtn,TweenInfo.new(0.2),{BackgroundColor3=ACC3}):Play()
            task.delay(2,function() customLbl.Text="Nome:" end)
        end
    end)
end
ord=0

-- ── DEBUG ──
do
    MakeSectionLabel(pgDebug,"  DEBUG",O())
    local bD1,_=MakeButton(pgDebug,"🔍","Debug outros players",O()); bD1.Text="Print"
    bD1.MouseButton1Click:Connect(function()
        for _,p in pairs(Players:GetPlayers()) do
            if p~=LP and p.Character then
                print("\n=== "..p.Name.." ===")
                local head=p.Character:FindFirstChild("Head"); if head then for _,obj in pairs(head:GetChildren()) do print("  ["..obj.ClassName.."] "..obj.Name) end end
                local hum=p.Character:FindFirstChildOfClass("Humanoid"); if hum then print("  HP: "..hum.Health.."/"..hum.MaxHealth) end
                print("  Team: "..tostring(p.Team and p.Team.Name or "nil"))
            end
        end
    end)
    local bD3,_=MakeButton(pgDebug,"📡","Print todos os Remotes",O()); bD3.Text="Print"
    bD3.MouseButton1Click:Connect(function()
        print("\n=== REMOTES ==="); local n=0
        local function scan(pai,path)
            for _,obj in pairs(pai:GetChildren()) do
                local p2=path.."."..obj.Name
                if obj:IsA("RemoteEvent") or obj:IsA("RemoteFunction") or obj:IsA("BindableEvent") or obj:IsA("BindableFunction") then print("  ["..obj.ClassName.."] "..p2); n=n+1 end
                if not obj:IsA("ModuleScript") then pcall(function() scan(obj,p2) end) end
            end
        end
        scan(game:GetService("ReplicatedStorage"),"RS"); scan(game:GetService("ReplicatedFirst"),"RF"); scan(workspace,"WS")
        print("=== Total: "..n.." ===")
    end)
    MakeSectionLabel(pgDebug,"  PLAYER GUI",O())
    local guiRow=MakeRow(pgDebug,O())
    local guiLbl=Instance.new("TextLabel",guiRow); guiLbl.Size=UDim2.new(1,-140,1,0); guiLbl.Position=UDim2.new(0,10,0,0); guiLbl.BackgroundTransparency=1; guiLbl.Text="Print minha PlayerGui COMPLETA"; guiLbl.TextColor3=TXT; guiLbl.Font=Enum.Font.Gotham; guiLbl.TextSize=FONT_BASE; guiLbl.TextXAlignment=Enum.TextXAlignment.Left
    local guiBtn=Instance.new("TextButton",guiRow); guiBtn.Size=UDim2.new(0,60,0,isMobile and 32 or 26); guiBtn.Position=UDim2.new(1,-66,0.5,-(isMobile and 16 or 13)); guiBtn.BackgroundColor3=ACC3; guiBtn.TextColor3=TABON; guiBtn.Font=Enum.Font.GothamBold; guiBtn.TextSize=11; guiBtn.Text="Print"; guiBtn.BorderSizePixel=0; guiBtn.AutoButtonColor=false; Corner(7,guiBtn)
    guiBtn.MouseButton1Click:Connect(function()
        local function PrintTree(obj,indent)
            local info=indent.."["..obj.ClassName.."] "..obj.Name
            if obj:IsA("TextLabel") or obj:IsA("TextButton") then info=info..' "'..obj.Text..'"' end
            print(info); for _,c2 in pairs(obj:GetChildren()) do pcall(function() PrintTree(c2,indent.."  ") end) end
        end
        local pg=LP:FindFirstChildOfClass("PlayerGui")
        if pg then print("\n=== PLAYERGUI ==="); for _,sg2 in pairs(pg:GetChildren()) do pcall(function() PrintTree(sg2,"") end) end; print("=== FIM ===") end
    end)
    local guiOtherRow=MakeRow(pgDebug,O())
    local guiOtherLbl=Instance.new("TextLabel",guiOtherRow); guiOtherLbl.Size=UDim2.new(1,-140,1,0); guiOtherLbl.Position=UDim2.new(0,10,0,0); guiOtherLbl.BackgroundTransparency=1; guiOtherLbl.Text="Print GUI de outro player"; guiOtherLbl.TextColor3=TXT; guiOtherLbl.Font=Enum.Font.Gotham; guiOtherLbl.TextSize=FONT_SM; guiOtherLbl.TextXAlignment=Enum.TextXAlignment.Left
    local guiOtherIn=Instance.new("TextBox",guiOtherRow); guiOtherIn.Size=UDim2.new(0,60,0,isMobile and 32 or 26); guiOtherIn.Position=UDim2.new(1,-128,0.5,-(isMobile and 16 or 13)); guiOtherIn.BackgroundColor3=BG2; guiOtherIn.TextColor3=TABON; guiOtherIn.PlaceholderText="Nome"; guiOtherIn.PlaceholderColor3=TDIM; guiOtherIn.Font=Enum.Font.Code; guiOtherIn.TextSize=10; guiOtherIn.Text=""; guiOtherIn.BorderSizePixel=0; guiOtherIn.ClearTextOnFocus=false; Corner(5,guiOtherIn); Stroke(STKOFF,1,guiOtherIn)
    local guiOtherBtn=Instance.new("TextButton",guiOtherRow); guiOtherBtn.Size=UDim2.new(0,50,0,isMobile and 32 or 26); guiOtherBtn.Position=UDim2.new(1,-54,0.5,-(isMobile and 16 or 13)); guiOtherBtn.BackgroundColor3=ACC3; guiOtherBtn.TextColor3=TABON; guiOtherBtn.Font=Enum.Font.GothamBold; guiOtherBtn.TextSize=11; guiOtherBtn.Text="Print"; guiOtherBtn.BorderSizePixel=0; guiOtherBtn.AutoButtonColor=false; Corner(7,guiOtherBtn)
    guiOtherBtn.MouseButton1Click:Connect(function()
        local input=guiOtherIn.Text:match("^%s*(.-)%s*$"); if input=="" then return end
        local il=input:lower()
        for _,p in pairs(Players:GetPlayers()) do
            if p~=LP and (p.Name:lower():find(il,1,true) or p.DisplayName:lower():find(il,1,true)) then
                local pg2=p:FindFirstChildOfClass("PlayerGui"); if not pg2 then print("[GUI] sem PlayerGui"); return end
                local function PrintTree(obj,indent)
                    local info=indent.."["..obj.ClassName.."] "..obj.Name
                    if obj:IsA("TextLabel") or obj:IsA("TextButton") then info=info..' "'..obj.Text..'"' end
                    print(info); for _,c2 in pairs(obj:GetChildren()) do pcall(function() PrintTree(c2,indent.."  ") end) end
                end
                print("\n=== GUI de "..p.Name.." ==="); for _,sg3 in pairs(pg2:GetChildren()) do pcall(function() PrintTree(sg3,"") end) end; print("=== FIM ==="); return
            end
        end
        print("[GUI] '"..input.."' não encontrado")
    end)
end

AtivarTab(tabFrames["Main"])
win.Visible=true

-- ============================================
--  BOTÃO FLUTUANTE MOBILE (toggle menu)
-- ============================================
if isMobile then
    local mobileToggle=Instance.new("ImageButton",sg)
    mobileToggle.Name="XenonMobileToggle"; mobileToggle.Size=UDim2.new(0,50,0,50)
    mobileToggle.Position=UDim2.new(0,12,0,12)
    mobileToggle.BackgroundColor3=ACC3; mobileToggle.BorderSizePixel=0; mobileToggle.Image=""
    mobileToggle.ZIndex=30; mobileToggle.Active=true
    Corner(25,mobileToggle); Stroke(ACCON,2,mobileToggle)
    local mtIco=Instance.new("TextLabel",mobileToggle); mtIco.Size=UDim2.new(1,0,1,0); mtIco.BackgroundTransparency=1; mtIco.Text="✦"; mtIco.TextColor3=Color3.new(1,1,1); mtIco.Font=Enum.Font.GothamBold; mtIco.TextSize=22; mtIco.ZIndex=31
    mobileToggle.MouseButton1Click:Connect(function()
        if miniBall.Visible then miniBall.Visible=false end
        win.Visible=not win.Visible
    end)
end

-- ============================================
--  FOV RING
-- ============================================
local ringDrawing=nil; local ringImage=nil; local hasDrawing=false
pcall(function() local t=Drawing.new("Circle"); if t and t.Visible~=nil then hasDrawing=true; t:Remove() end end)
if hasDrawing then pcall(function()
    ringDrawing=Drawing.new("Circle"); ringDrawing.Visible=false; ringDrawing.Thickness=1.5
    ringDrawing.Color=ACC2; ringDrawing.Filled=false; ringDrawing.NumSides=72
    ringDrawing.Position=Vector2.new(Camera.ViewportSize.X/2,Camera.ViewportSize.Y/2); ringDrawing.Radius=AIMBOT_RADIUS
end) end
if not ringDrawing then
    ringImage=Instance.new("ImageLabel",sg); ringImage.BackgroundTransparency=1
    ringImage.Image="rbxassetid://4911161031"; ringImage.ImageColor3=ACC2; ringImage.ImageTransparency=0.25
    ringImage.ZIndex=10; ringImage.Visible=false; ringImage.AnchorPoint=Vector2.new(0.5,0.5)
    ringImage.Size=UDim2.new(0,AIMBOT_RADIUS*2,0,AIMBOT_RADIUS*2); ringImage.Position=UDim2.new(0.5,0,0.5,0)
end
local function SetRingVisible(v) pcall(function() if ringDrawing then ringDrawing.Visible=v elseif ringImage then ringImage.Visible=v end end) end
local function SetRingColor(c) pcall(function() if ringDrawing then ringDrawing.Color=c elseif ringImage then ringImage.ImageColor3=c end end) end
local function SetRingRadius(r) pcall(function()
    if ringDrawing then ringDrawing.Radius=r; ringDrawing.Position=Vector2.new(Camera.ViewportSize.X/2,Camera.ViewportSize.Y/2)
    elseif ringImage then ringImage.Size=UDim2.new(0,r*2,0,r*2) end end) end

-- ============================================
--  ESP HELPERS / CACHE
-- ============================================
local function GetTeamColor(p)
    if p.Team then local tc=p.TeamColor; return Color3.fromRGB(tc.r*255,tc.g*255,tc.b*255) end
    return Color3.fromRGB(255,80,80)
end
local function GetHP(p)
    if p.Character then local h=p.Character:FindFirstChildOfClass("Humanoid"); if h then return h.Health,h.MaxHealth end end
    return 0,100
end
local function GetDistancia(p)
    local myChar=LP.Character; local tChar=p.Character; if not myChar or not tChar then return 0 end
    local myRoot=myChar:FindFirstChild("HumanoidRootPart"); local tRoot=tChar:FindFirstChild("HumanoidRootPart")
    if not myRoot or not tRoot then return 0 end
    return math.floor((myRoot.Position-tRoot.Position).Magnitude)
end

local _espPlayerCache={}
local function RefreshEspCache()
    _espPlayerCache={}
    for _,p in pairs(Players:GetPlayers()) do if p~=LP then _espPlayerCache[#_espPlayerCache+1]=p end end
end
RefreshEspCache()
RegConn(Players.PlayerAdded:Connect(RefreshEspCache))
RegConn(Players.PlayerRemoving:Connect(function() RefreshEspCache() end))

local _visaoParams=RaycastParams.new(); _visaoParams.FilterType=Enum.RaycastFilterType.Exclude
local function TemVisao(orig,alvoPos)
    local ig={}; if LP.Character then ig[1]=LP.Character end
    for _,p in ipairs(_espPlayerCache) do if p.Character then ig[#ig+1]=p.Character end end
    _visaoParams.FilterDescendantsInstances=ig
    return workspace:Raycast(orig,alvoPos-orig,_visaoParams)==nil
end

local espCache={}; local espThrottle=0

local function CriarLinha()
    local ln=Drawing.new("Line"); ln.Thickness=1.5; ln.Color=Color3.new(1,1,1); ln.Visible=false; ln.ZIndex=5; return ln
end
local function LimparTracer(p)
    local ln=tracerLines[p]; if ln then pcall(function() ln.Visible=false end); pcall(function() ln:Remove() end) end; tracerLines[p]=nil
end
local function LimparTodosTracers()
    for p,ln in pairs(tracerLines) do pcall(function() ln:Remove() end); tracerLines[p]=nil end
end
local function LimparESP(p)
    local c2=espCache[p]; if not c2 then return end
    if c2.bb then pcall(function() c2.bb:Destroy() end) end
    espCache[p]=nil; LimparTracer(p)
end

RegConn(Players.PlayerRemoving:Connect(function(p) LimparESP(p); RefreshEspCache() end))

-- ============================================
--  ATUALIZAR ESP
-- ============================================
local function AtualizarESP(p)
    if not _G.ESP then LimparESP(p); return end
    if not p.Character then LimparESP(p); return end
    local char=p.Character
    local hum=char:FindFirstChildOfClass("Humanoid")
    if hum and (hum.Health<=0 or hum:GetState()==Enum.HumanoidStateType.Dead) then LimparESP(p); return end
    local head=char:FindFirstChild("Head"); if not head then LimparESP(p); return end
    local c2=espCache[p]; if not c2 then c2={}; espCache[p]=c2 end
    if not c2.bb or not c2.bb.Parent then
        local bb=Instance.new("BillboardGui")
        bb.Name="XenonESP_BB"; bb.Size=UDim2.new(0,140,0,42); bb.StudsOffset=Vector3.new(0,3.4,0)
        bb.AlwaysOnTop=true; bb.LightInfluence=0; bb.Parent=head
        local bg=Instance.new("Frame",bb); bg.Name="BG"; bg.Size=UDim2.new(1,0,1,0); bg.BackgroundTransparency=0.15; bg.BorderSizePixel=0; Corner(6,bg)
        local pad=Instance.new("UIPadding",bg); pad.PaddingLeft=UDim.new(0,7); pad.PaddingRight=UDim.new(0,7); pad.PaddingTop=UDim.new(0,5); pad.PaddingBottom=UDim.new(0,5)
        local layout=Instance.new("UIListLayout",bg); layout.FillDirection=Enum.FillDirection.Vertical; layout.SortOrder=Enum.SortOrder.LayoutOrder; layout.Padding=UDim.new(0,2)
        local nL=Instance.new("TextLabel",bg); nL.Name="NomeLabel"; nL.Size=UDim2.new(1,0,0,13); nL.BackgroundTransparency=1; nL.Text=p.DisplayName.." ("..p.Name..")"; nL.TextColor3=Color3.new(1,1,1); nL.TextStrokeColor3=Color3.new(0,0,0); nL.TextStrokeTransparency=0.25; nL.Font=Enum.Font.GothamBold; nL.TextSize=11; nL.TextXAlignment=Enum.TextXAlignment.Left; nL.TextTruncate=Enum.TextTruncate.AtEnd; nL.LayoutOrder=1
        local dL=Instance.new("TextLabel",bg); dL.Name="DistLabel"; dL.Size=UDim2.new(1,0,0,10); dL.BackgroundTransparency=1; dL.Text="0m"; dL.TextColor3=Color3.fromRGB(160,210,255); dL.TextStrokeColor3=Color3.new(0,0,0); dL.TextStrokeTransparency=0.25; dL.Font=Enum.Font.Gotham; dL.TextSize=9; dL.TextXAlignment=Enum.TextXAlignment.Left; dL.LayoutOrder=2
        local spacer=Instance.new("Frame",bg); spacer.Size=UDim2.new(1,0,0,2); spacer.BackgroundTransparency=1; spacer.BorderSizePixel=0; spacer.LayoutOrder=3
        local hTrack=Instance.new("Frame",bg); hTrack.Name="HPTrack"; hTrack.Size=UDim2.new(1,0,0,4); hTrack.BackgroundColor3=Color3.fromRGB(15,15,15); hTrack.BackgroundTransparency=0.2; hTrack.BorderSizePixel=0; hTrack.LayoutOrder=4; Corner(2,hTrack)
        local hFill=Instance.new("Frame",hTrack); hFill.Name="HPFill"; hFill.Size=UDim2.new(1,0,1,0); hFill.BackgroundColor3=Color3.fromRGB(100,255,100); hFill.BorderSizePixel=0; Corner(2,hFill)
        c2.bb=bb; c2.bg=bg; c2.nL=nL; c2.dL=dL; c2.hFill=hFill
    end
    local tc=GetTeamColor(p)
    c2.bg.BackgroundColor3=Color3.fromRGB(math.floor(tc.R*255*0.55),math.floor(tc.G*255*0.55),math.floor(tc.B*255*0.55))
    if espThrottle<=0 and c2.nL then c2.nL.Text=p.DisplayName.." ("..p.Name..")" end
    if c2.dL then c2.dL.Text=GetDistancia(p).."m" end
    if c2.hFill then
        local hp,mxhp=GetHP(p); local pct=math.clamp(hp/math.max(mxhp,1),0,1)
        c2.hFill.Size=UDim2.new(pct,0,1,0); c2.hFill.BackgroundColor3=Color3.fromRGB(math.floor(255*(1-pct)),math.floor(220*pct),30)
    end
end

-- ============================================
--  TRACER LOOP
-- ============================================
local _tracerExecID=tostring(os.clock()); _G._XenonTracerExecID=_tracerExecID

RegConn(RunService.RenderStepped:Connect(function()
    if _G._XenonTracerExecID~=_tracerExecID then for _,ln in pairs(tracerLines) do pcall(function() ln:Remove() end) end; return end
    if not _G.Tracer then LimparTodosTracers(); return end
    local myChar=LP.Character; local myHRP=myChar and myChar:FindFirstChild("HumanoidRootPart")
    local vp=Camera.ViewportSize; local origem=Vector2.new(vp.X/2,vp.Y)
    if myHRP then local sp,vis=Camera:WorldToViewportPoint(myHRP.Position); if vis then origem=Vector2.new(sp.X,sp.Y) end end
    local camPos=Camera.CFrame.Position
    for _,p in ipairs(_espPlayerCache) do
        if not p or not p.Character then LimparTracer(p)
        else
            local hrp=p.Character:FindFirstChild("HumanoidRootPart")
            if not hrp then LimparTracer(p)
            else
                local sp2,vis2=Camera:WorldToViewportPoint(hrp.Position)
                if not vis2 then local ln=tracerLines[p]; if ln then ln.Visible=false end
                else
                    if not tracerLines[p] then tracerLines[p]=CriarLinha() end
                    local ln=tracerLines[p]
                    ln.Color=TemVisao(camPos,hrp.Position) and Color3.new(1,1,1) or Color3.fromRGB(220,50,50)
                    ln.From=origem; ln.To=Vector2.new(sp2.X,sp2.Y); ln.Visible=true
                end
            end
        end
    end
end))

for _,p in pairs(Players:GetPlayers()) do RegConn(p.CharacterRemoving:Connect(function() LimparESP(p) end)) end
RegConn(Players.PlayerAdded:Connect(function(p) RegConn(p.CharacterRemoving:Connect(function() LimparESP(p) end)) end))

-- ============================================
--  AIMBOT — CLIQUE + MOBILE FIRE BUTTON
-- ============================================
local clicando=false
RegConn(UIS.InputBegan:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 then clicando=true end end))
RegConn(UIS.InputEnded:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 then clicando=false end end))

-- Mobile: conecta no botão Fire do GunUI
local function ConectarBotaoFire()
    task.spawn(function()
        local function Tentar()
            local pg=LP:FindFirstChildOfClass("PlayerGui"); if not pg then return false end
            local gunUI=pg:FindFirstChild("GunUI"); if not gunUI then return false end
            local mb=gunUI:FindFirstChild("MobileButtons"); if not mb then return false end
            local fireBtn=mb:FindFirstChild("Fire"); if not fireBtn then return false end
            fireBtn.InputBegan:Connect(function(i) if i.UserInputType==Enum.UserInputType.Touch then clicando=true end end)
            fireBtn.InputEnded:Connect(function(i) if i.UserInputType==Enum.UserInputType.Touch then clicando=false end end)
            if fireBtn:IsA("ImageButton") or fireBtn:IsA("TextButton") then
                fireBtn.MouseButton1Down:Connect(function() clicando=true end)
                fireBtn.MouseButton1Up:Connect(function() clicando=false end)
            end
            print("[Xenon] Fire button conectado: "..fireBtn:GetFullName()); return true
        end
        if Tentar() then return end
        local pg=LP:WaitForChild("PlayerGui",10); if not pg then return end
        pg.DescendantAdded:Connect(function(obj) if obj.Name=="Fire" then task.wait(0.1); Tentar() end end)
        LP.CharacterAdded:Connect(function() task.wait(2); Tentar() end)
    end)
end
ConectarBotaoFire()

-- ============================================
--  INPUT TOGGLE (teclado PC)
-- ============================================
RegConn(UIS.InputBegan:Connect(function(i,chat)
    if chat or rebinding then return end
    if i.KeyCode==TOGGLE_KEY then win.Visible=not win.Visible; if miniBall.Visible then miniBall.Visible=false end
    elseif i.KeyCode==Enum.KeyCode.Right then AIMBOT_RADIUS=math.min(AIMBOT_RADIUS+25,800)
    elseif i.KeyCode==Enum.KeyCode.Left  then AIMBOT_RADIUS=math.max(AIMBOT_RADIUS-25,50)
    elseif i.KeyCode==Enum.KeyCode.X     then AIMBOT_SMOOTH=math.min(AIMBOT_SMOOTH+0.05,1.0)
    elseif i.KeyCode==Enum.KeyCode.Z     then AIMBOT_SMOOTH=math.max(AIMBOT_SMOOTH-0.05,0.05) end
end))

-- ============================================
--  LOOP PRINCIPAL
-- ============================================
local lastRadius=AIMBOT_RADIUS; local espHBThrottle=0; local _espExecID=_tracerExecID

RegConn(RunService.Heartbeat:Connect(function(dt)
    if _G._XenonTracerExecID~=_espExecID then return end
    if not _G.ESP then return end
    espHBThrottle=espHBThrottle-dt; if espHBThrottle>0 then return end; espHBThrottle=0.12
    espThrottle=espThrottle-dt; if espThrottle<0 then espThrottle=0.12 end
    for _,p in ipairs(_espPlayerCache) do AtualizarESP(p) end
end))

RegConn(RunService.RenderStepped:Connect(function()
    if _G.Aimbot then
        SetRingVisible(true)
        if AIMBOT_RADIUS~=lastRadius then SetRingRadius(AIMBOT_RADIUS); lastRadius=AIMBOT_RADIUS end
        if ringDrawing then pcall(function() ringDrawing.Position=Vector2.new(Camera.ViewportSize.X/2,Camera.ViewportSize.Y/2) end) end
    else SetRingVisible(false); return end
    if not clicando then SetRingColor(ACC2); return end
    local cx=Camera.ViewportSize.X/2; local cy=Camera.ViewportSize.Y/2
    local alvo,menor=nil,math.huge; local camPos=Camera.CFrame.Position
    local vp2=Vector2.new(cx,cy); local lpTeam=LP.Team
    for _,p in ipairs(_espPlayerCache) do
        if p.Character then
            local ehInimigo=(lpTeam==nil) or (p.Team~=lpTeam)
            if ehInimigo then
                local hum2=p.Character:FindFirstChildOfClass("Humanoid")
                if hum2 and hum2.Health>0 then
                    local head=p.Character:FindFirstChild("Head")
                    if head then
                        local pos,vis=Camera:WorldToViewportPoint(head.Position)
                        if vis then
                            local d=(Vector2.new(pos.X,pos.Y)-vp2).Magnitude
                            if d<menor and d<AIMBOT_RADIUS and TemVisao(camPos,head.Position) then alvo,menor=head,d end
                        end
                    end
                end
            end
        end
    end
    if alvo then
        SetRingColor(Color3.fromRGB(220,60,60))
        Camera.CFrame=Camera.CFrame:Lerp(CFrame.new(camPos,alvo.Position),math.clamp(AIMBOT_SMOOTH,0.05,1.0))
    else SetRingColor(ACC2) end
end))

RegConn(LP.CharacterAdded:Connect(function()
    for _,p in pairs(Players:GetPlayers()) do if p~=LP then LimparESP(p) end end
    LimparTodosTracers()
end))

print("[ XENON MOD v20 ] "..TOGGLE_KEY.Name.."=menu | ←→=FOV | ZX=smooth | Mobile="..tostring(isMobile).." ✓")
