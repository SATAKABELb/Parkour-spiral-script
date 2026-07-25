-- =================================================
-- 🔥PARKOUR SPIRAL
-- =================================================

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local gui = LocalPlayer:WaitForChild("PlayerGui")
local workspace = game:GetService("Workspace")
local coreGui = game:GetService("CoreGui")

-- 1. Удаляем все GUI в PlayerGui
for _, child in ipairs(gui:GetChildren()) do
    if child:IsA("ScreenGui") then
        child:Destroy()
    end
end
print("✅ PlayerGui очищен")

-- 2. Блокируем появление новых GUI в PlayerGui
local blockConnection = gui.ChildAdded:Connect(function(child)
    if child:IsA("ScreenGui") then
        child:Destroy()
        print("🚫 Заблокировано: " .. child.Name)
    end
end)

-- 3. Скрываем всех игроков (транспарентность) и отключаем их GUI
local function hidePlayer(player)
    if player == LocalPlayer then return end
    local char = player.Character
    if not char then return end

    task.wait(0.2)

    for _, obj in ipairs(char:GetDescendants()) do
        if obj:IsA("BasePart") then
            obj.Transparency = 1
        elseif obj:IsA("BillboardGui") or obj:IsA("SurfaceGui") or obj:IsA("SelectionBox") or obj:IsA("Highlight") then
            obj.Enabled = false
        elseif obj:IsA("Model") then
            for _, part in ipairs(obj:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.Transparency = 1
                end
            end
        end
    end

    -- Отключаем PlayerGui у других игроков
    local playerGui = player:FindFirstChild("PlayerGui")
    if playerGui then
        for _, guiObj in ipairs(playerGui:GetChildren()) do
            if guiObj:IsA("ScreenGui") then
                guiObj.Enabled = false
            end
        end
    end

    -- Убираем стандартный NameTag
    local nameTag = char:FindFirstChild("NameTag")
    if nameTag then nameTag.Enabled = false end

    -- Отключаем все BillboardGui в Workspace, которые могут быть прикреплены к этому персонажу
    for _, obj in ipairs(workspace:GetDescendants()) do
        if obj:IsA("BillboardGui") and obj:IsDescendantOf(char) then
            obj.Enabled = false
        end
    end
end

for _, player in ipairs(Players:GetPlayers()) do
    hidePlayer(player)
end

-- 4. Отключаем все BillboardGui и SurfaceGui в Workspace (глобально)
for _, obj in ipairs(workspace:GetDescendants()) do
    if obj:IsA("BillboardGui") or obj:IsA("SurfaceGui") then
        obj.Enabled = false
    end
end
print("✅ Все BillboardGui и SurfaceGui в Workspace отключены")

-- 5. Отключаем все GUI в CoreGui, которые содержат имена игроков
local function hideNamesInCoreGui()
    for _, guiObj in ipairs(coreGui:GetChildren()) do
        if guiObj:IsA("ScreenGui") then
            for _, child in ipairs(guiObj:GetDescendants()) do
                if child:IsA("TextLabel") or child:IsA("TextButton") then
                    local text = child.Text
                    if text and text ~= "" then
                        for _, player in ipairs(Players:GetPlayers()) do
                            if player ~= LocalPlayer and text:find(player.Name) then
                                child.Visible = false
                                -- также можно отключить родителя, если нужно
                            end
                        end
                    end
                end
            end
        end
    end
end

hideNamesInCoreGui()
print("✅ Имена в CoreGui скрыты")

-- 6. Следим за новыми игроками и появлением новых BillboardGui
local function onPlayerAdded(player)
    if player == LocalPlayer then return end
    player.CharacterAdded:Connect(function()
        hidePlayer(player)
    end)
    if player.Character then
        hidePlayer(player)
    end
end

Players.PlayerAdded:Connect(onPlayerAdded)

for _, player in ipairs(Players:GetPlayers()) do
    if player ~= LocalPlayer then
        player.CharacterAdded:Connect(function()
            hidePlayer(player)
        end)
    end
end

-- Также следим за новыми BillboardGui в Workspace и отключаем их
local workspaceConnection
workspaceConnection = workspace.DescendantAdded:Connect(function(obj)
    if obj:IsA("BillboardGui") or obj:IsA("SurfaceGui") then
        obj.Enabled = false
    end
end)

print("👤 Все игроки скрыты, ники убраны")
print("🛑 Блокировка GUI активна (F9 – отключить блокировку, но ники могут вернуться)")

-- 7. Отключение блокировки по F9
game:GetService("UserInputService").InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.KeyCode == Enum.KeyCode.F9 then
        blockConnection:Disconnect()
        if workspaceConnection then workspaceConnection:Disconnect() end
        print("🔓 Блокировка GUI отключена. Игроки останутся скрытыми до перезахода.")
    end
end)

print("⚡ Готово! Нажмите F9, чтобы отключить блокировку GUI.")
