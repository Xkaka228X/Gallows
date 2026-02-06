local p = game:GetService("Players").LocalPlayer
local pg = p:WaitForChild("PlayerGui")
if pg:FindFirstChild("GallowsKeyboard") then pg.GallowsKeyboard:Destroy() end

local sg = Instance.new("ScreenGui", pg); sg.Name = "GallowsKeyboard"

local main = Instance.new("Frame", sg)
main.Size = UDim2.new(0, 450, 0, 550) -- Увеличил размер под кнопки
main.Position = UDim2.new(0.5, -225, 0.5, -275)
main.BackgroundColor3 = Color3.fromRGB(25, 30, 35)
main.Active = true; main.Draggable = true
Instance.new("UICorner", main)

-- Кнопка закрытия (X)
local closeBtn = Instance.new("TextButton", main)
closeBtn.Size = UDim2.new(0, 35, 0, 35); closeBtn.Position = UDim2.new(1, -40, 0, 5)
closeBtn.Text = "X"; closeBtn.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
closeBtn.TextColor3 = Color3.new(1, 1, 1); closeBtn.Font = "GothamBold"; closeBtn.TextSize = 20
Instance.new("UICorner", closeBtn)
closeBtn.MouseButton1Click:Connect(function() sg:Destroy() end)

local scoreLabel = Instance.new("TextLabel", main)
scoreLabel.Size = UDim2.new(1, -50, 0, 30); scoreLabel.Position = UDim2.new(0, 15, 0, 5)
scoreLabel.BackgroundTransparency = 1; scoreLabel.TextColor3 = Color3.new(0.6, 1, 0.6)
scoreLabel.Text = "СЕРИЯ ПОБЕД: 0"; scoreLabel.Font = "GothamBold"; scoreLabel.TextXAlignment = "Left"; scoreLabel.TextSize = 18

local art = Instance.new("TextLabel", main)
art.Size = UDim2.new(1, 0, 0, 120); art.Position = UDim2.new(0, 0, 0, 40)
art.BackgroundTransparency = 1; art.TextColor3 = Color3.new(1, 1, 1)
art.Font = "Code"; art.TextSize = 20; art.Text = ""

local wordDisplay = Instance.new("TextLabel", main)
wordDisplay.Size = UDim2.new(1, -20, 0, 50); wordDisplay.Position = UDim2.new(0, 10, 0, 160)
wordDisplay.BackgroundTransparency = 1; wordDisplay.TextColor3 = Color3.new(1, 1, 1)
wordDisplay.Font = "GothamBold"; wordDisplay.TextScaled = true

-- Сетка для кнопок
local keyContainer = Instance.new("Frame", main)
keyContainer.Size = UDim2.new(1, -20, 0, 280); keyContainer.Position = UDim2.new(0, 10, 0, 230)
keyContainer.BackgroundTransparency = 1

local layout = Instance.new("UIGridLayout", keyContainer)
layout.CellSize = UDim2.new(0, 35, 0, 35); layout.CellPadding = UDim2.new(0, 5, 0, 5)
layout.HorizontalAlignment = "Center"

local dictionary = {"МАШИНА", "СОБАКА", "АРБУЗ", "МОЛОКО", "ШКОЛА", "ЯБЛОКО", "ДОМИК", "КУРИЦА", "ДЕРЕВО", "ЦВЕТОК", "РАДУГА", "БАНАН", "ГРИБОК", "ЛОШАДЬ", "ОГУРЕЦ", "ПОМИДОР", "СОЛНЦЕ", "ОБЛАКО", "ТЕТРАДЬ", "МАЛИНА", "ПОЕЗД", "САМОЛЕТ", "РЫБКА", "ЗВЕЗДА", "КОРОВА", "УЛИТКА", "ЧАЙНИК", "КНИГА", "ЛОЖКА", "ВИЛКА", "ДИВАН", "ОКНО"}
local alphabet = "АБВГДЕЁЖЗИЙКЛМНОПРСТУФХЦЧШЩЪЫЬЭЮЯ"

local chosenWord, guessed, misses, winCount = "", {}, 0, 0
local stages = {
    "  +---+\n      |\n      |\n      |\n     ===",
    "  +---+\n  O   |\n      |\n      |\n     ===",
    "  +---+\n  O   |\n  |   |\n      |\n     ===",
    "  +---+\n  O   |\n /|   |\n      |\n     ===",
    "  +---+\n  O   |\n /|\\  |\n      |\n     ===",
    "  +---+\n  O   |\n /|\\  |\n /    |\n     ===",
    "  +---+\n  O   |\n /|\\  |\n / \\  |\n     ==="
}

local function getChars(str)
    local chars = {}
    for c in str:gmatch("[%z\1-\127\194-\244][\128-\191]*") do table.insert(chars, c) end
    return chars
end

local function update()
    art.Text = stages[misses + 1] or stages[7]
    local disp, win = "", true
    local wordChars = getChars(chosenWord)

    for _, c in ipairs(wordChars) do
        if guessed[c] then disp = disp .. c .. " " else disp = disp .. "_ "; win = false end
    end
    wordDisplay.Text = disp

    if win then 
        winCount = winCount + 1
        scoreLabel.Text = "СЕРИЯ ПОБЕД: " .. winCount
        wordDisplay.TextColor3 = Color3.new(0, 1, 0)
        task.wait(1.5); start()
    elseif misses >= 6 then
        winCount = 0
        scoreLabel.Text = "СЕРИЯ ПОБЕД: 0"
        wordDisplay.TextColor3 = Color3.new(1, 0, 0); wordDisplay.Text = chosenWord
        task.wait(2.5); start()
    end
end

function start()
    chosenWord = dictionary[math.random(#dictionary)]
    guessed = {}
    misses = 0
    wordDisplay.TextColor3 = Color3.new(1, 1, 1)
    
    -- Очистка и создание кнопок заново
    for _, child in ipairs(keyContainer:GetChildren()) do
        if child:IsA("TextButton") then child:Destroy() end
    end
    
    for _, char in ipairs(getChars(alphabet)) do
        local btn = Instance.new("TextButton", keyContainer)
        btn.Text = char; btn.Font = "GothamBold"; btn.TextSize = 18
        btn.BackgroundColor3 = Color3.fromRGB(45, 50, 60); btn.TextColor3 = Color3.new(1, 1, 1)
        Instance.new("UICorner", btn)
        
        btn.MouseButton1Click:Connect(function()
            if not guessed[char] and misses < 6 then
                guessed[char] = true
                btn.TextTransparency = 0.6; btn.AutoButtonColor = false; btn.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
                
                local found = false
                for _, c in ipairs(getChars(chosenWord)) do
                    if c == char then found = true; break end
                end
                
                if not found then misses = misses + 1 end
                update()
            end
        end)
    end
    update()
end

start()
