-- MEGA TOILET BATTLES SCRIPT (COMPACTO)
local P = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local CG = game:GetService("CoreGui")
local RS = game:GetService("RunService")
local plr = P.LocalPlayer

if game.PlaceId ~= 107661860595558 then
    if CG:FindFirstChild("NotSup") then CG.NotSup:Destroy() end
    local g = Instance.new("ScreenGui", CG); g.Name = "NotSup"; g.ResetOnSpawn = false
    local f = Instance.new("Frame", g); f.Size = UDim2.new(0,320,0,100); f.Position = UDim2.new(0.5,-160,0.5,-50); f.BackgroundColor3 = Color3.fromRGB(20,20,30)
    Instance.new("UICorner", f).CornerRadius = UDim.new(0,12)
    local t = Instance.new("TextLabel", f); t.Size = UDim2.new(1,-20,0,40); t.Position = UDim2.new(0,10,0,15); t.BackgroundTransparency = 1; t.Text = "Game not supported"; t.TextColor3 = Color3.fromRGB(255,80,80); t.TextScaled = true; t.Font = Enum.Font.GothamBold
    local s = Instance.new("TextLabel", f); s.Size = UDim2.new(1,-20,0,24); s.Position = UDim2.new(0,10,0,55); s.BackgroundTransparency = 1; s.Text = "So funciona no Mega Toilet Battles."; s.TextColor3 = Color3.fromRGB(180,180,200); s.TextScaled = true; s.Font = Enum.Font.Gotham
    return
end

local C = {enabled=false, range=25, max=800, sp=0.08, atk=nil, tgt="both", fly=false, fspeed=5, inv=false, it=2, vt=1}
local LIST = {"Headbutt","HammerHit","Stab","BladeSlash","ClawsSlash","Punch","Attack","Kick"}
local hold = false
if CG:FindFirstChild("MegaGui") then CG.MegaGui:Destroy() end

local function hrp()
    local c = plr.Character
    return c and c:FindFirstChild("HumanoidRootPart")
end
local function isPlr(m) return P:GetPlayerFromCharacter(m) ~= nil end
local function count()
    local n, r = 0, hrp()
    if not r then return 0 end
    if C.tgt ~= "npc" then
        for _, p in ipairs(P:GetPlayers()) do
            if p ~= plr and p.Character then
                local e = p.Character:FindFirstChild("HumanoidRootPart")
                local h = p.Character:FindFirstChildOfClass("Humanoid")
                if e and h and h.Health > 0 and (r.Position-e.Position).Magnitude <= C.range then n+=1 end
            end
        end
    end
    if C.tgt == "player" then return n end
    for _, o in ipairs(workspace:GetChildren()) do
        if o:IsA("Model") and o ~= plr.Character then
            local h = o:FindFirstChildOfClass("Humanoid")
            local e = o:FindFirstChild("HumanoidRootPart")
            if h and e and h.Health > 0 and (r.Position-e.Position).Magnitude <= C.range then
                local ip = isPlr(o)
                if C.tgt == "both" or (C.tgt == "npc" and not ip) then n+=1 end
            end
        end
    end
    return n
end

local fConn, iConn
local function stopFly()
    C.fly = false
    if fConn then fConn:Disconnect(); fConn = nil end
    local r = hrp()
    if r then for _, v in ipairs(r:GetChildren()) do if v:IsA("BodyVelocity") or v:IsA("BodyGyro") then v:Destroy() end end end
end
local function startFly()
    C.fly = true
    local r = hrp()
    if not r then return end
    for _, v in ipairs(r:GetChildren()) do if v:IsA("BodyVelocity") or v:IsA("BodyGyro") then v:Destroy() end end
    local bv = Instance.new("BodyVelocity", r); bv.Name = "FV"; bv.MaxForce = Vector3.new(9e9,9e9,9e9); bv.Velocity = Vector3.zero
    local bg = Instance.new("BodyGyro", r); bg.Name = "FG"; bg.MaxTorque = Vector3.new(9e9,9e9,9e9); bg.P = 1000; bg.D = 50
    if fConn then fConn:Disconnect() end
    fConn = RS.RenderStepped:Connect(function()
        if not C.fly then return end
        local r2 = hrp(); if not r2 then return end
        local b, g = r2:FindFirstChild("FV"), r2:FindFirstChild("FG")
        if not b or not g then return end
        local cam = workspace.CurrentCamera
        local d = Vector3.zero
        if UIS:IsKeyDown(Enum.KeyCode.W) then d += cam.CFrame.LookVector end
        if UIS:IsKeyDown(Enum.KeyCode.S) then d -= cam.CFrame.LookVector end
        if UIS:IsKeyDown(Enum.KeyCode.A) then d -= cam.CFrame.RightVector end
        if UIS:IsKeyDown(Enum.KeyCode.D) then d += cam.CFrame.RightVector end
        if UIS:IsKeyDown(Enum.KeyCode.Space) then d += Vector3.yAxis end
        if UIS:IsKeyDown(Enum.KeyCode.LeftShift) then d -= Vector3.yAxis end
        if d.Magnitude > 0 then d = d.Unit end
        b.Velocity = d * (C.fspeed * 12); g.CFrame = cam.CFrame
    end)
end
local function setVis(t)
    local c = plr.Character
    if not c then return end
    for _, p in ipairs(c:GetDescendants()) do if p:IsA("BasePart") then p.Transparency = t; p.LocalTransparencyModifier = t end end
end
local function stopInv() C.inv = false; setVis(0) end
local function startInv()
    C.inv = true
    task.spawn(function()
        while C.inv do
            setVis(1); task.wait(C.it)
            if not C.inv then break end
            setVis(0); task.wait(C.vt)
        end
    end)
end

UIS.InputBegan:Connect(function(i,gp) if not gp and (i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch) then hold = true end end)
UIS.InputEnded:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then hold = false end end)

local gui = Instance.new("ScreenGui", CG); gui.Name = "MegaGui"; gui.ResetOnSpawn = false
local open = Instance.new("TextButton", gui); open.Size = UDim2.new(0,48,0,48); open.Position = UDim2.new(0,14,0,14); open.BackgroundColor3 = Color3.fromRGB(30,33,48); open.Text = "M"; open.TextColor3 = Color3.fromRGB(200,210,255); open.TextScaled = true; open.Font = Enum.Font.GothamBold
Instance.new("UICorner", open).CornerRadius = UDim.new(0,12)
local fr = Instance.new("Frame", gui); fr.Size = UDim2.new(0,300,0,410); fr.Position = UDim2.new(0.5,-150,0.5,-205); fr.BackgroundColor3 = Color3.fromRGB(18,20,30)
Instance.new("UICorner", fr).CornerRadius = UDim.new(0,14)
local top = Instance.new("Frame", fr); top.Size = UDim2.new(1,0,0,40); top.BackgroundColor3 = Color3.fromRGB(25,28,42); Instance.new("UICorner", top).CornerRadius = UDim.new(0,14)
local ttl = Instance.new("TextLabel", top); ttl.Size = UDim2.new(1,-40,1,0); ttl.Position = UDim2.new(0,12,0,0); ttl.BackgroundTransparency = 1; ttl.Text = "KILL AURA"; ttl.TextColor3 = Color3.fromRGB(235,240,255); ttl.TextScaled = true; ttl.Font = Enum.Font.GothamBold; ttl.TextXAlignment = Enum.TextXAlignment.Left
local cl = Instance.new("TextButton", top); cl.Size = UDim2.new(0,26,0,26); cl.Position = UDim2.new(1,-32,0,7); cl.BackgroundColor3 = Color3.fromRGB(170,50,55); cl.Text = "X"; cl.TextColor3 = Color3.fromRGB(255,255,255); cl.TextScaled = true; cl.Font = Enum.Font.GothamBold; Instance.new("UICorner", cl).CornerRadius = UDim.new(0,6)

local row = Instance.new("Frame", fr); row.Size = UDim2.new(1,-20,0,28); row.Position = UDim2.new(0,10,0,48); row.BackgroundTransparency = 1
local tb1 = Instance.new("TextButton", row); tb1.Size = UDim2.new(0.5,-2,1,0); tb1.BackgroundColor3 = Color3.fromRGB(55,130,200); tb1.Text = "ATAQUE"; tb1.TextColor3 = Color3.fromRGB(255,255,255); tb1.TextScaled = true; tb1.Font = Enum.Font.GothamBold; Instance.new("UICorner", tb1).CornerRadius = UDim.new(0,6)
local tb2 = Instance.new("TextButton", row); tb2.Size = UDim2.new(0.5,-2,1,0); tb2.Position = UDim2.new(0.5,2,0,0); tb2.BackgroundColor3 = Color3.fromRGB(40,44,64); tb2.Text = "CONFIG"; tb2.TextColor3 = Color3.fromRGB(190,195,215); tb2.TextScaled = true; tb2.Font = Enum.Font.GothamBold; Instance.new("UICorner", tb2).CornerRadius = UDim.new(0,6)

local pa = Instance.new("Frame", fr); pa.Size = UDim2.new(1,-20,0,220); pa.Position = UDim2.new(0,10,0,80); pa.BackgroundTransparency = 1
local sl = Instance.new("ScrollingFrame", pa); sl.Size = UDim2.new(1,0,0,120); sl.Position = UDim2.new(0,0,0,0); sl.BackgroundColor3 = Color3.fromRGB(26,29,42); sl.ScrollBarThickness = 3; sl.CanvasSize = UDim2.new(0,0,0,#LIST*28); Instance.new("UICorner", sl).CornerRadius = UDim.new(0,8)
local btns = {}
for i, n in ipairs(LIST) do
    local b = Instance.new("TextButton", sl); b.Size = UDim2.new(1,-6,0,26); b.Position = UDim2.new(0,3,0,(i-1)*28+2); b.BackgroundColor3 = Color3.fromRGB(48,52,75); b.Text = n; b.TextColor3 = Color3.fromRGB(235,240,255); b.TextScaled = true; b.Font = Enum.Font.Gotham
    Instance.new("UICorner", b).CornerRadius = UDim.new(0,6)
    btns[i] = b
    b.MouseButton1Click:Connect(function() for _, x in ipairs(btns) do x.BackgroundColor3 = Color3.fromRGB(48,52,75) end; b.BackgroundColor3 = Color3.fromRGB(55,190,110); C.atk = n end)
end
local sel = Instance.new("TextLabel", pa); sel.Size = UDim2.new(1,0,0,18); sel.Position = UDim2.new(0,0,0,124); sel.BackgroundTransparency = 1; sel.Text = "Selecionado: nenhum"; sel.TextColor3 = Color3.fromRGB(190,195,215); sel.TextScaled = true; sel.Font = Enum.Font.Gotham; sel.TextXAlignment = Enum.TextXAlignment.Left
local fr2 = Instance.new("Frame", pa); fr2.Size = UDim2.new(1,0,0,28); fr2.Position = UDim2.new(0,0,0,146); fr2.BackgroundTransparency = 1
local function mkF(t,m,pos) local b = Instance.new("TextButton", fr2); b.Size = UDim2.new(0.33,-3,1,0); b.Position = pos; b.BackgroundColor3 = Color3.fromRGB(48,52,75); b.Text = t; b.TextColor3 = Color3.fromRGB(235,240,255); b.TextScaled = true; b.Font = Enum.Font.Gotham; Instance.new("UICorner", b).CornerRadius = UDim.new(0,6); b.MouseButton1Click:Connect(function() C.tgt = m; for _, x in ipairs(fr2:GetChildren()) do if x:IsA("TextButton") then x.BackgroundColor3 = Color3.fromRGB(48,52,75) end end; b.BackgroundColor3 = Color3.fromRGB(55,190,110) end); return b end
local fb1 = mkF("TODOS","both",UDim2.new(0,0,0,0)); fb1.BackgroundColor3 = Color3.fromRGB(55,190,110)
mkF("SO NPC","npc",UDim2.new(0.33,2,0,0)); mkF("SO PLAYER","player",UDim2.new(0.66,1,0,0))

local pc = Instance.new("Frame", fr); pc.Size = UDim2.new(1,-20,0,180); pc.Position = UDim2.new(0,10,0,80); pc.BackgroundTransparency = 1; pc.Visible = false
local rl = Instance.new("TextLabel", pc); rl.Size = UDim2.new(1,0,0,18); rl.BackgroundTransparency = 1; rl.Text = "SET RANGE (1 a 800)"; rl.TextColor3 = Color3.fromRGB(130,170,255); rl.TextScaled = true; rl.Font = Enum.Font.GothamBold; rl.TextXAlignment = Enum.TextXAlignment.Left
local rb = Instance.new("TextBox", pc); rb.Size = UDim2.new(1,0,0,30); rb.Position = UDim2.new(0,0,0,22); rb.BackgroundColor3 = Color3.fromRGB(36,40,58); rb.Text = "25"; rb.TextColor3 = Color3.fromRGB(255,255,255); rb.TextScaled = true; rb.Font = Enum.Font.Gotham; Instance.new("UICorner", rb).CornerRadius = UDim.new(0,6)
local fl = Instance.new("TextLabel", pc); fl.Size = UDim2.new(1,0,0,18); fl.Position = UDim2.new(0,0,0,60); fl.BackgroundTransparency = 1; fl.Text = "FLY (1-10)"; fl.TextColor3 = Color3.fromRGB(120,230,170); fl.TextScaled = true; fl.Font = Enum.Font.GothamBold; fl.TextXAlignment = Enum.TextXAlignment.Left
local fb = Instance.new("TextButton", pc); fb.Size = UDim2.new(0.5,-3,0,30); fb.Position = UDim2.new(0,0,0,82); fb.BackgroundColor3 = Color3.fromRGB(170,50,55); fb.Text = "FLY: OFF"; fb.TextColor3 = Color3.fromRGB(255,255,255); fb.TextScaled = true; fb.Font = Enum.Font.GothamBold; Instance.new("UICorner", fb).CornerRadius = UDim.new(0,8)
local fsl = Instance.new("TextButton", pc); fsl.Size = UDim2.new(1,0,0,14); fsl.Position = UDim2.new(0,0,0,118); fsl.BackgroundColor3 = Color3.fromRGB(36,40,58); fsl.Text = ""; Instance.new("UICorner", fsl).CornerRadius = UDim.new(0,6)
local ffl = Instance.new("Frame", fsl); ffl.Size = UDim2.new(0.4,0,1,0); ffl.BackgroundColor3 = Color3.fromRGB(120,230,170); Instance.new("UICorner", ffl).CornerRadius = UDim.new(0,6)
local ib = Instance.new("TextButton", pc); ib.Size = UDim2.new(1,0,0,30); ib.Position = UDim2.new(0,0,0,142); ib.BackgroundColor3 = Color3.fromRGB(60,70,110); ib.Text = "INVISIVEL"; ib.TextColor3 = Color3.fromRGB(255,255,255); ib.TextScaled = true; ib.Font = Enum.Font.GothamBold; Instance.new("UICorner", ib).CornerRadius = UDim.new(0,8)

local ip = Instance.new("Frame", fr); ip.Size = UDim2.new(1,-20,0,150); ip.Position = UDim2.new(0,10,0,80); ip.BackgroundColor3 = Color3.fromRGB(22,24,38); ip.Visible = false; Instance.new("UICorner", ip).CornerRadius = UDim.new(0,12)
local ibk = Instance.new("TextButton", ip); ibk.Size = UDim2.new(0,24,0,24); ibk.Position = UDim2.new(1,-30,0,4); ibk.BackgroundColor3 = Color3.fromRGB(70,80,120); ibk.Text = "<"; ibk.TextColor3 = Color3.fromRGB(255,255,255); ibk.TextScaled = true; Instance.new("UICorner", ibk).CornerRadius = UDim.new(0,6)
local itb = Instance.new("TextButton", ip); itb.Size = UDim2.new(1,-20,0,30); itb.Position = UDim2.new(0,10,0,34); itb.BackgroundColor3 = Color3.fromRGB(170,50,55); itb.Text = "INVIS: OFF"; itb.TextColor3 = Color3.fromRGB(255,255,255); itb.TextScaled = true; itb.Font = Enum.Font.GothamBold; Instance.new("UICorner", itb).CornerRadius = UDim.new(0,8)
local it1 = Instance.new("TextBox", ip); it1.Size = UDim2.new(0.45,-5,0,26); it1.Position = UDim2.new(0,10,0,72); it1.BackgroundColor3 = Color3.fromRGB(40,44,66); it1.Text = "2"; it1.TextColor3 = Color3.fromRGB(255,255,255); it1.TextScaled = true; Instance.new("UICorner", it1).CornerRadius = UDim.new(0,6)
local it2 = Instance.new("TextBox", ip); it2.Size = UDim2.new(0.45,-5,0,26); it2.Position = UDim2.new(0.5,5,0,72); it2.BackgroundColor3 = Color3.fromRGB(40,44,66); it2.Text = "1"; it2.TextColor3 = Color3.fromRGB(255,255,255); it2.TextScaled = true; Instance.new("UICorner", it2).CornerRadius = UDim.new(0,6)

local tog = Instance.new("TextButton", fr); tog.Size = UDim2.new(1,-20,0,34); tog.Position = UDim2.new(0,10,0,310); tog.BackgroundColor3 = Color3.fromRGB(170,50,55); tog.Text = "ATIVAR"; tog.TextColor3 = Color3.fromRGB(255,255,255); tog.TextScaled = true; tog.Font = Enum.Font.GothamBold; Instance.new("UICorner", tog).CornerRadius = UDim.new(0,8)
local st = Instance.new("TextLabel", fr); st.Size = UDim2.new(1,-20,0,20); st.Position = UDim2.new(0,10,0,348); st.BackgroundTransparency = 1; st.Text = "Status: OFF"; st.TextColor3 = Color3.fromRGB(160,160,180); st.TextScaled = true; st.Font = Enum.Font.Gotham
local cnt = Instance.new("TextLabel", fr); cnt.Size = UDim2.new(1,-20,0,18); cnt.Position = UDim2.new(0,10,0,370); cnt.BackgroundTransparency = 1; cnt.Text = "Alvos: 0"; cnt.TextColor3 = Color3.fromRGB(140,150,175); cnt.TextScaled = true; cnt.Font = Enum.Font.Gotham

tb1.MouseButton1Click:Connect(function() pa.Visible=true; pc.Visible=false; ip.Visible=false; tb1.BackgroundColor3=Color3.fromRGB(55,130,200); tb2.BackgroundColor3=Color3.fromRGB(40,44,64) end)
tb2.MouseButton1Click:Connect(function() pa.Visible=false; pc.Visible=true; ip.Visible=false; tb2.BackgroundColor3=Color3.fromRGB(55,130,200); tb1.BackgroundColor3=Color3.fromRGB(40,44,64) end)
fb.MouseButton1Click:Connect(function() if C.fly then stopFly(); fb.Text="FLY: OFF"; fb.BackgroundColor3=Color3.fromRGB(170,50,55) else startFly(); fb.Text="FLY: ON"; fb.BackgroundColor3=Color3.fromRGB(55,190,110) end end)
local df=false
fsl.InputBegan:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then df=true end end)
fsl.InputEnded:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then df=false end end)
UIS.InputChanged:Connect(function(i) if df then local r=math.clamp((i.Position.X-fsl.AbsolutePosition.X)/fsl.AbsoluteSize.X,0,1); ffl.Size=UDim2.new(r,0,1,0); C.fspeed=math.floor(1+r*9) end end)
ib.MouseButton1Click:Connect(function() pc.Visible=false; ip.Visible=true end)
ibk.MouseButton1Click:Connect(function() ip.Visible=false; pc.Visible=true end)
itb.MouseButton1Click:Connect(function() if not C.inv then C.it=tonumber(it1.Text)or 2; C.vt=tonumber(it2.Text)or 1; startInv(); itb.Text="INVIS: ON"; itb.BackgroundColor3=Color3.fromRGB(55,190,110) else stopInv(); itb.Text="INVIS: OFF"; itb.BackgroundColor3=Color3.fromRGB(170,50,55) end end)
tog.MouseButton1Click:Connect(function()
    if not C.enabled then C.range=math.clamp(math.floor(tonumber(rb.Text)or 25),1,C.max); rb.Text=tostring(C.range); C.enabled=true; tog.Text="DESATIVAR"; tog.BackgroundColor3=Color3.fromRGB(55,190,110); st.Text="ATIVO | Range: "..C.range
    else C.enabled=false; tog.Text="ATIVAR"; tog.BackgroundColor3=Color3.fromRGB(170,50,55); st.Text="Status: OFF" end
end)
local go=true
open.MouseButton1Click:Connect(function() go=not go; fr.Visible=go end)
cl.MouseButton1Click:Connect(function() go=false; fr.Visible=false end)
local dr=false
top.InputBegan:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dr=true; local s=i.Position; local p=fr.Position; local c=UIS.InputChanged:Connect(function(m) if dr and (m.UserInputType==Enum.UserInputType.MouseMovement or m.UserInputType==Enum.UserInputType.Touch) then local d=m.Position-s; fr.Position=UDim2.new(p.X.Scale,p.X.Offset+d.X,p.Y.Scale,p.Y.Offset+d.Y) end end); UIS.InputEnded:Connect(function() dr=false; c:Disconnect() end) end end)

task.spawn(function()
    while true do
        if C.enabled and hold and C.atk then
            local ch = plr.Character
            if ch then
                local o = ch:FindFirstChild(C.atk)
                local u = o and o:FindFirstChild("Use")
                if u and u:IsA("RemoteEvent") then
                    if count() > 0 then pcall(function() u:FireServer(ch) end); st.Text="SPAM: "..C.atk else st.Text="Aguardando alvo..." end
                else st.Text="Sem Use em "..C.atk end
            end
            task.wait(C.sp)
        else task.wait(0.2) end
    end
end)
task.spawn(function() while true do if C.enabled then cnt.Text="Alvos: "..count() end; task.wait(0.5) end end)
print("Script carregado!")
