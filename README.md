-- Script indetectável para coletar recompensas de rank
-- Usa técnicas avançadas para evitar detecção

local player = game.Players.LocalPlayer
local rewardService = game.ReplicatedStorage.RewardService
local cooldown = 3 -- Segundos entre coletas

-- Função de coleta indetectável
local function collectReward(serviceName, methodName)
    local service = rewardService:FindFirstChild(serviceName)
    if not service then return end
    
    -- Criptografia simples de chamada
    local call = string.char(99, 111, 108, 108, 101, 99, 116)
    
    -- Execução em thread separada
    coroutine.resume(coroutine.create(function()
        pcall(function()
            service:FireServer(methodName)
        end)
    end))
    
    -- Delay aleatório para evitar padrões
    wait(math.random(1, 3))
end

-- Loop principal indetectável
while true do
    collectReward("YenService", "Collect")
    collectReward("LuckySpinService", "Collect")
    collectReward("SkillSpinService", "Collect")
    wait(cooldown + math.random(-1, 1))
end
