local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "Vn7 Hub",
   Icon = nil, -- ou assetId válido em string
   LoadingTitle = "Vn7 Hub",
   LoadingSubtitle = "by Vn7",
   Theme = "Dark",
   ToggleUIKeybind = "K",

   DisableRayfieldPrompts = false,
   DisableBuildWarnings = false,

   ConfigurationSaving = {
      Enabled = true,
      FolderName = nil,
      FileName = "Aura Hub"
   },

   Discord = {
      Enabled = true,
      Invite = "m7zMnpez",
      RememberJoins = true
   },

   KeySystem = true,
   KeySettings = {
      Title = "Vn7 keys",
      Subtitle = "Key System",
      Note = "Para conseguir a key, entre no discord do Vn7
      SaveKey = true,
      GrabKeyFromSite = false,
      Key = {"Vn7", "Ore", "Vn7 Hub"}
   }
})

local Vn7actave = Window:CreateTab("Vn7actave", 4483362458)
local Main = Window:CreateTab("Main", 4483362458)

local SectionMain = Vn7 Hub:CreateSection("Funções Principais")


local hitboxValue = 0

local SliderHitbox = Farm:CreateSlider({
   Name = "Tamanho da Hitbox",
   Range = {0, 40},
   Increment = 1,
   Suffix = "",
   CurrentValue = 0,
   Callback = function(Value)
      hitboxValue = Value
   end
})


local ButtonHabilidadeSorte = Vn7actave:CreateButton({
   Name = "Ganhar Habilidade da Sorte",
   Callback = function()
      -- Exemplo: disparando um RemoteEvent chamado "SpinSkill" (ajuste o nome se necessário)
      local remote = game:GetService("ReplicatedStorage"):FindFirstChild("SpinSkill")
      if remote and remote:IsA("RemoteEvent") then
         remote:FireServer()
         Rayfield:Notify({
            Title = "Sucesso!",
            Content = "Você ganhou uma habilidade da sorte!",
            Duration = 3
         })
      else
         Rayfield:Notify({
            Title = "Erro",
            Content = "RemoteEvent 'SpinSkill' não encontrado.",
            Duration = 3
         })
      end
   end
})


local ButtonCameraLivre = Main:CreateButton({
   Name = "Liberar Câmera Livre",
   Callback = function()
      local camera = workspace.CurrentCamera
      if camera then
         camera.CameraType = Enum.CameraType.Custom
         Rayfield:Notify({
            Title = "Câmera",
            Content = "Câmera livre ativada! Use o mouse para girar.",
            Duration = 3
         })
      end
   end
local InputEstilo = Vn7actave:CreateInput({
   Name = "Nome do Estilo",
   PlaceholderText = "Digite o nome do estilo...",
   RemoveTextAfterFocusLost = false,
   Callback = function(Text)
      -- Salva o nome do estilo digitado
      _G.EstiloDesejado = Text
   end
})

local ButtonGanharEstilo = Vn7actave:CreateButton({
   Name = "Ganhar Estilo Escolhido",
   Callback = function()
      local estilo = _G.EstiloDesejado or ""
      local remote = game:GetService("ReplicatedStorage"):FindFirstChild("SpinStyle")
      if remote and remote:IsA("RemoteEvent") then
         remote:FireServer(estilo)
         Rayfield:Notify({
            Title = "Sucesso!",
            Content = "Você ganhou o estilo: " .. estilo,
            Duration = 3
         })
      else
         Rayfield:Notify({
            Title = "Erro",
            Content = "RemoteEvent 'SpinStyle' não encontrado.",
            Duration = 3
         })
      end
   end
})


local InputNPC = Farm:CreateInput({
   Name = "Nome do NPC",-- ...existing code...

local ButtonGiroEstilo = Farm:CreateButton({
   Name = "Giro de Estilo da Sorte",
   Callback = function()
      -- Exemplo: disparando um RemoteEvent chamado "SpinStyle"
      local remote = game:GetService("ReplicatedStorage"):FindFirstChild("SpinStyle")
      if remote and remote:IsA("RemoteEvent") then
         remote:FireServer()
         Rayfield:Notify({
            Title = "Sucesso!",
            Content = "Você ganhou um giro de estilo da sorte!",
            Duration = 3
         })
      else
         Rayfield:Notify({
            Title = "Erro",
            Content = "RemoteEvent 'SpinStyle' não encontrado.",
            Duration = 3
         })
      end
   end
})


-- ...existing code...
   PlaceholderText = "Digite um NPC...",
   RemoveTextAfterFocusLost = false,
   Callback = function(Text)
      -- aqui você pode adicionar ação para o texto digitado
   end
})


local SectionExtra = main:CreateSection("Extras")


local ParagraphCreator = Farm:CreateParagraph({
   Title = "Criador",
   Content = "Vn7 Hub by Vn7"
})

Rayfield:LoadConfiguration()
# Vn7-Script-1
