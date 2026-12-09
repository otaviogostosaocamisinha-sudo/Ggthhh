local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")
local CoreGui = game:GetService("CoreGui")

local player = Players.LocalPlayer
local camera = Workspace.CurrentCamera

local function gerarNomeDiscreto()
	local chars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
	local out = {}
	for i = 1, 14 do
		local idx = math.random(1, #chars)
		out[i] = string.sub(chars, idx, idx)
	end
	return table.concat(out)
end

local guiParent = (gethui and gethui()) or CoreGui or player:WaitForChild("PlayerGui")

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = gerarNomeDiscreto()
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
pcall(function()
	if syn and syn.protect_gui then
		syn.protect_gui(ScreenGui)
	end
end)
ScreenGui.Parent = guiParent

-- ==========================================
-- PALETA DE CORES (ROXO E PRETO)
-- ==========================================
local COR_FUNDO = Color3.fromRGB(13, 12, 18)
local COR_CABECALHO = Color3.fromRGB(22, 16, 34)
local COR_CARD = Color3.fromRGB(20, 17, 29)
local COR_ROXO = Color3.fromRGB(147, 51, 234)
local COR_ROXO_ESCURO = Color3.fromRGB(88, 28, 135)
local COR_ROXO_CLARO = Color3.fromRGB(196, 140, 255)
local COR_TEXTO = Color3.fromRGB(246, 245, 252)
local COR_TEXTO_MUTED = Color3.fromRGB(165, 155, 185)
local COR_ATIVO = Color3.fromRGB(168, 85, 247)
local COR_INATIVO = Color3.fromRGB(36, 32, 48)

-- ==========================================
-- ESTADOS DAS FUNÇÕES
-- ==========================================
local estado = {
	-- Aba 1: AIMBOT
	aimbotForte = false,
	aimbotLeve = false,
	senseMenuAtivo = false,
	gatilhoModo = "Desligado",
	sensibilidade = 1.0,
	mirando = false,
	atirando = false,

	-- Aba 2: ESP
	espBox = false,
	espLine = false,
	espVida = false,
	espInventario = false,
	espArma = false,
	espNome = false,

	-- Aba 3: MISC
	silentAim = false,
	noRecoil = false,
	legit = false,
	aimRage = false,
	noclipUndetected = false,
	infJumpAntiDetect = false,
	flyAntiDetect = false
}

local sensibilidadePadraoMouse = UserInputService.MouseDeltaSensitivity
local ultimoLookCam = nil
local gravidadePadrao = Workspace.Gravity
local podePulandoAr = true

local function tornarArrastavel(frame, areaArraste)
	areaArraste = areaArraste or frame
	local arrastando = false
	local inicioToque, posInicial

	areaArraste.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			arrastando = true
			inicioToque = input.Position
			posInicial = frame.Position

			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					arrastando = false
				end
			end)
		end
	end)

	UserInputService.InputChanged:Connect(function(input)
		if arrastando and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
			local delta = input.Position - inicioToque
			frame.Position = UDim2.new(
				posInicial.X.Scale,
				posInicial.X.Offset + delta.X,
				posInicial.Y.Scale,
				posInicial.Y.Offset + delta.Y
			)
		end
	end)
end

-- ==========================================
-- 1. BOTÃO FLUTUANTE (ABRIR / FECHAR)
-- ==========================================
local BotaoFlutuante = Instance.new("TextButton")
BotaoFlutuante.Name = gerarNomeDiscreto()
BotaoFlutuante.Size = UDim2.new(0, 56, 0, 56)
BotaoFlutuante.Position = UDim2.new(0, 22, 0.5, -28)
BotaoFlutuante.BackgroundColor3 = COR_FUNDO
BotaoFlutuante.Text = "⚡"
BotaoFlutuante.TextColor3 = COR_ROXO_CLARO
BotaoFlutuante.TextSize = 24
BotaoFlutuante.Font = Enum.Font.GothamBold
BotaoFlutuante.AutoButtonColor = false
BotaoFlutuante.Parent = ScreenGui

local FlutuanteCorner = Instance.new("UICorner")
FlutuanteCorner.CornerRadius = UDim.new(1, 0)
FlutuanteCorner.Parent = BotaoFlutuante

local FlutuanteStroke = Instance.new("UIStroke")
FlutuanteStroke.Color = COR_ROXO
FlutuanteStroke.Thickness = 2.5
FlutuanteStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
FlutuanteStroke.Parent = BotaoFlutuante

local FlutuanteGradient = Instance.new("UIGradient")
FlutuanteGradient.Color = ColorSequence.new({
	ColorSequenceKeypoint.new(0, Color3.fromRGB(45, 20, 75)),
	ColorSequenceKeypoint.new(1, Color3.fromRGB(12, 11, 17))
})
FlutuanteGradient.Rotation = 45
FlutuanteGradient.Parent = BotaoFlutuante

tornarArrastavel(BotaoFlutuante)

-- ==========================================
-- 2. PAINEL FREITAS MENU
-- ==========================================
local TAMANHO_ABERTO = UDim2.new(0, 440, 0, 340)
local TAMANHO_FECHADO = UDim2.new(0, 0, 0, 0)

local PainelPrincipal = Instance.new("Frame")
PainelPrincipal.Name = gerarNomeDiscreto()
PainelPrincipal.Size = TAMANHO_ABERTO
PainelPrincipal.Position = UDim2.new(0.5, 0, 0.5, 0)
PainelPrincipal.AnchorPoint = Vector2.new(0.5, 0.5)
PainelPrincipal.BackgroundColor3 = COR_FUNDO
PainelPrincipal.ClipsDescendants = true
PainelPrincipal.Parent = ScreenGui

local PainelCorner = Instance.new("UICorner")
PainelCorner.CornerRadius = UDim.new(0, 14)
PainelCorner.Parent = PainelPrincipal

local PainelStroke = Instance.new("UIStroke")
PainelStroke.Color = COR_ROXO
PainelStroke.Thickness = 2
PainelStroke.Parent = PainelPrincipal

local PainelGradient = Instance.new("UIGradient")
PainelGradient.Color = ColorSequence.new({
	ColorSequenceKeypoint.new(0, Color3.fromRGB(26, 16, 42)),
	ColorSequenceKeypoint.new(1, Color3.fromRGB(10, 9, 15))
})
PainelGradient.Rotation = 135
PainelGradient.Parent = PainelPrincipal

local Cabecalho = Instance.new("Frame")
Cabecalho.Name = "Cabecalho"
Cabecalho.Size = UDim2.new(1, 0, 0, 44)
Cabecalho.BackgroundColor3 = COR_CABECALHO
Cabecalho.BorderSizePixel = 0
Cabecalho.Parent = PainelPrincipal

local CabecalhoCorner = Instance.new("UICorner")
CabecalhoCorner.CornerRadius = UDim.new(0, 14)
CabecalhoCorner.Parent = Cabecalho

local Titulo = Instance.new("TextLabel")
Titulo.Name = "Titulo"
Titulo.Size = UDim2.new(1, -60, 1, 0)
Titulo.Position = UDim2.new(0, 16, 0, 0)
Titulo.BackgroundTransparency = 1
Titulo.Text = "PAINEL FREITAS MENU"
Titulo.TextColor3 = COR_TEXTO
Titulo.TextSize = 15
Titulo.Font = Enum.Font.GothamBold
Titulo.TextXAlignment = Enum.TextXAlignment.Left
Titulo.Parent = Cabecalho

local BotaoFechar = Instance.new("TextButton")
BotaoFechar.Name = "BotaoFechar"
BotaoFechar.Size = UDim2.new(0, 30, 0, 30)
BotaoFechar.Position = UDim2.new(1, -38, 0.5, -15)
BotaoFechar.BackgroundColor3 = Color3.fromRGB(38, 22, 58)
BotaoFechar.Text = "✕"
BotaoFechar.TextColor3 = COR_ROXO_CLARO
BotaoFechar.TextSize = 14
BotaoFechar.Font = Enum.Font.GothamBold
BotaoFechar.AutoButtonColor = false
BotaoFechar.Parent = Cabecalho

local FecharCorner = Instance.new("UICorner")
FecharCorner.CornerRadius = UDim.new(0, 8)
FecharCorner.Parent = BotaoFechar

tornarArrastavel(PainelPrincipal, Cabecalho)

-- ==========================================
-- 3. BARRA DE ABAS
-- ==========================================
local BarraAbas = Instance.new("ScrollingFrame")
BarraAbas.Name = "BarraAbas"
BarraAbas.Size = UDim2.new(1, -20, 0, 36)
BarraAbas.Position = UDim2.new(0, 10, 0, 48)
BarraAbas.BackgroundColor3 = Color3.fromRGB(17, 14, 24)
BarraAbas.BorderSizePixel = 0
BarraAbas.ScrollBarThickness = 0
BarraAbas.CanvasSize = UDim2.new(0, 0, 0, 0)
BarraAbas.AutomaticCanvasSize = Enum.AutomaticSize.X
BarraAbas.Parent = PainelPrincipal

local BarraAbasCorner = Instance.new("UICorner")
BarraAbasCorner.CornerRadius = UDim.new(0, 9)
BarraAbasCorner.Parent = BarraAbas

local BarraAbasStroke = Instance.new("UIStroke")
BarraAbasStroke.Color = Color3.fromRGB(70, 32, 115)
BarraAbasStroke.Thickness = 1.2
BarraAbasStroke.Parent = BarraAbas

local ListaAbasLayout = Instance.new("UIListLayout")
ListaAbasLayout.FillDirection = Enum.FillDirection.Horizontal
ListaAbasLayout.Padding = UDim.new(0, 6)
ListaAbasLayout.VerticalAlignment = Enum.VerticalAlignment.Center
ListaAbasLayout.Parent = BarraAbas

local BarraAbasPadding = Instance.new("UIPadding")
BarraAbasPadding.PaddingLeft = UDim.new(0, 6)
BarraAbasPadding.PaddingRight = UDim.new(0, 6)
BarraAbasPadding.Parent = BarraAbas

local ContainerConteudo = Instance.new("Frame")
ContainerConteudo.Name = "ContainerConteudo"
ContainerConteudo.Size = UDim2.new(1, -20, 1, -94)
ContainerConteudo.Position = UDim2.new(0, 10, 0, 90)
ContainerConteudo.BackgroundTransparency = 1
ContainerConteudo.Parent = PainelPrincipal

local abas = {}
local botoesAbas = {}

local function criarAba(nomeAba)
	local pagina = Instance.new("ScrollingFrame")
	pagina.Name = "Aba_" .. nomeAba
	pagina.Size = UDim2.new(1, 0, 1, 0)
	pagina.BackgroundTransparency = 1
	pagina.BorderSizePixel = 0
	pagina.ScrollBarThickness = 4
	pagina.ScrollBarImageColor3 = COR_ROXO
	pagina.CanvasSize = UDim2.new(0, 0, 0, 0)
	pagina.AutomaticCanvasSize = Enum.AutomaticSize.Y
	pagina.Visible = false
	pagina.Parent = ContainerConteudo

	local layout = Instance.new("UIListLayout")
	layout.Padding = UDim.new(0, 8)
	layout.SortOrder = Enum.SortOrder.LayoutOrder
	layout.Parent = pagina

	local padding = Instance.new("UIPadding")
	padding.PaddingTop = UDim.new(0, 2)
	padding.PaddingBottom = UDim.new(0, 8)
	padding.PaddingRight = UDim.new(0, 4)
	padding.Parent = pagina

	local botaoAba = Instance.new("TextButton")
	botaoAba.Name = "TabBtn_" .. nomeAba
	botaoAba.Size = UDim2.new(0, 110, 0, 26)
	botaoAba.BackgroundColor3 = COR_INATIVO
	botaoAba.Text = string.upper(nomeAba)
	botaoAba.TextColor3 = COR_TEXTO_MUTED
	botaoAba.TextSize = 11
	botaoAba.Font = Enum.Font.GothamBold
	botaoAba.AutoButtonColor = false
	botaoAba.Parent = BarraAbas

	local abaCorner = Instance.new("UICorner")
	abaCorner.CornerRadius = UDim.new(0, 7)
	abaCorner.Parent = botaoAba

	local abaStroke = Instance.new("UIStroke")
	abaStroke.Color = COR_ROXO
	abaStroke.Thickness = 1
	abaStroke.Transparency = 0.65
	abaStroke.Parent = botaoAba

	abas[nomeAba] = pagina
	botoesAbas[nomeAba] = { botao = botaoAba, stroke = abaStroke }

	botaoAba.MouseButton1Click:Connect(function()
		for nome, pag in pairs(abas) do
			local ativa = (nome == nomeAba)
			pag.Visible = ativa
			local info = botoesAbas[nome]
			info.botao.BackgroundColor3 = ativa and COR_ROXO_ESCURO or COR_INATIVO
			info.botao.TextColor3 = ativa and COR_TEXTO or COR_TEXTO_MUTED
			info.stroke.Transparency = ativa and 0.1 or 0.65
		end
	end)

	return pagina
end

local abaAimbot = criarAba("AIMBOT")
local abaEsp = criarAba("ESP")
local abaTerceira = criarAba("MISC")

abas["AIMBOT"].Visible = true
botoesAbas["AIMBOT"].botao.BackgroundColor3 = COR_ROXO_ESCURO
botoesAbas["AIMBOT"].botao.TextColor3 = COR_TEXTO
botoesAbas["AIMBOT"].stroke.Transparency = 0.1

-- ==========================================
-- COMPONENTE CARD TOGGLE
-- ==========================================
local function criarCardToggle(parent, ordem, tituloTexto, subtituloTexto, callback)
	local card = Instance.new("Frame")
	card.Size = UDim2.new(1, 0, 0, 48)
	card.BackgroundColor3 = COR_CARD
	card.LayoutOrder = ordem
	card.Parent = parent

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 10)
	corner.Parent = card

	local stroke = Instance.new("UIStroke")
	stroke.Color = Color3.fromRGB(68, 30, 110)
	stroke.Thickness = 1.2
	stroke.Parent = card

	local lblTitulo = Instance.new("TextLabel")
	lblTitulo.Size = UDim2.new(1, -76, 0, 20)
	lblTitulo.Position = UDim2.new(0, 12, 0, 5)
	lblTitulo.BackgroundTransparency = 1
	lblTitulo.Text = tituloTexto
	lblTitulo.TextColor3 = COR_TEXTO
	lblTitulo.TextSize = 13
	lblTitulo.Font = Enum.Font.GothamBold
	lblTitulo.TextXAlignment = Enum.TextXAlignment.Left
	lblTitulo.Parent = card

	local lblSub = Instance.new("TextLabel")
	lblSub.Size = UDim2.new(1, -76, 0, 16)
	lblSub.Position = UDim2.new(0, 12, 0, 25)
	lblSub.BackgroundTransparency = 1
	lblSub.Text = subtituloTexto
	lblSub.TextColor3 = COR_TEXTO_MUTED
	lblSub.TextSize = 10
	lblSub.Font = Enum.Font.Gotham
	lblSub.TextXAlignment = Enum.TextXAlignment.Left
	lblSub.Parent = card

	local switchBg = Instance.new("TextButton")
	switchBg.Size = UDim2.new(0, 46, 0, 24)
	switchBg.Position = UDim2.new(1, -56, 0.5, -12)
	switchBg.BackgroundColor3 = COR_INATIVO
	switchBg.Text = ""
	switchBg.AutoButtonColor = false
	switchBg.Parent = card

	local switchCorner = Instance.new("UICorner")
	switchCorner.CornerRadius = UDim.new(1, 0)
	switchCorner.Parent = switchBg

	local bolinha = Instance.new("Frame")
	bolinha.Size = UDim2.new(0, 18, 0, 18)
	bolinha.Position = UDim2.new(0, 3, 0.5, -9)
	bolinha.BackgroundColor3 = COR_TEXTO
	bolinha.Parent = switchBg

	local bolinhaCorner = Instance.new("UICorner")
	bolinhaCorner.CornerRadius = UDim.new(1, 0)
	bolinhaCorner.Parent = bolinha

	local ativo = false

	local function setEstado(novoEstado)
		ativo = novoEstado
		TweenService:Create(switchBg, TweenInfo.new(0.18), {
			BackgroundColor3 = ativo and COR_ATIVO or COR_INATIVO
		}):Play()
		TweenService:Create(bolinha, TweenInfo.new(0.18), {
			Position = ativo and UDim2.new(1, -21, 0.5, -9) or UDim2.new(0, 3, 0.5, -9)
		}):Play()
		stroke.Color = ativo and COR_ROXO or Color3.fromRGB(68, 30, 110)
		if callback then
			callback(ativo)
		end
	end

	switchBg.MouseButton1Click:Connect(function()
		setEstado(not ativo)
	end)

	return setEstado
end

-- ==========================================
-- 4. MINI PAINEL SENSE MENU (ABA AIMBOT)
-- ==========================================
local MiniSensePanel = Instance.new("Frame")
MiniSensePanel.Name = gerarNomeDiscreto()
MiniSensePanel.Size = UDim2.new(0, 250, 0, 152)
MiniSensePanel.Position = UDim2.new(0.75, 0, 0.5, 0)
MiniSensePanel.AnchorPoint = Vector2.new(0.5, 0.5)
MiniSensePanel.BackgroundColor3 = COR_FUNDO
MiniSensePanel.Visible = false
MiniSensePanel.Parent = ScreenGui

local MiniCorner = Instance.new("UICorner")
MiniCorner.CornerRadius = UDim.new(0, 12)
MiniCorner.Parent = MiniSensePanel

local MiniStroke = Instance.new("UIStroke")
MiniStroke.Color = COR_ROXO
MiniStroke.Thickness = 2
MiniStroke.Parent = MiniSensePanel

local MiniHeader = Instance.new("Frame")
MiniHeader.Size = UDim2.new(1, 0, 0, 32)
MiniHeader.BackgroundColor3 = COR_CABECALHO
MiniHeader.BorderSizePixel = 0
MiniHeader.Parent = MiniSensePanel

local MiniHeaderCorner = Instance.new("UICorner")
MiniHeaderCorner.CornerRadius = UDim.new(0, 12)
MiniHeaderCorner.Parent = MiniHeader

local MiniTitulo = Instance.new("TextLabel")
MiniTitulo.Size = UDim2.new(1, -16, 1, 0)
MiniTitulo.Position = UDim2.new(0, 12, 0, 0)
MiniTitulo.BackgroundTransparency = 1
MiniTitulo.Text = "SENSE MENU"
MiniTitulo.TextColor3 = COR_ROXO_CLARO
MiniTitulo.TextSize = 12
MiniTitulo.Font = Enum.Font.GothamBold
MiniTitulo.TextXAlignment = Enum.TextXAlignment.Left
MiniTitulo.Parent = MiniHeader

tornarArrastavel(MiniSensePanel, MiniHeader)

local LabelSenseValor = Instance.new("TextLabel")
LabelSenseValor.Size = UDim2.new(1, -24, 0, 20)
LabelSenseValor.Position = UDim2.new(0, 12, 0, 38)
LabelSenseValor.BackgroundTransparency = 1
LabelSenseValor.Text = "Sense: 1.00x (Regular)"
LabelSenseValor.TextColor3 = COR_TEXTO
LabelSenseValor.TextSize = 12
LabelSenseValor.Font = Enum.Font.GothamBold
LabelSenseValor.TextXAlignment = Enum.TextXAlignment.Left
LabelSenseValor.Parent = MiniSensePanel

local SliderTrilha = Instance.new("Frame")
SliderTrilha.Size = UDim2.new(1, -24, 0, 10)
SliderTrilha.Position = UDim2.new(0, 12, 0, 64)
SliderTrilha.BackgroundColor3 = COR_INATIVO
SliderTrilha.Parent = MiniSensePanel

local TrilhaCorner = Instance.new("UICorner")
TrilhaCorner.CornerRadius = UDim.new(1, 0)
TrilhaCorner.Parent = SliderTrilha

local SliderPreenchido = Instance.new("Frame")
SliderPreenchido.Size = UDim2.new(0.285, 0, 1, 0)
SliderPreenchido.BackgroundColor3 = COR_ROXO
SliderPreenchido.Parent = SliderTrilha

local PreenchidoCorner = Instance.new("UICorner")
PreenchidoCorner.CornerRadius = UDim.new(1, 0)
PreenchidoCorner.Parent = SliderPreenchido

local SliderKnob = Instance.new("TextButton")
SliderKnob.Size = UDim2.new(0, 18, 0, 18)
SliderKnob.Position = UDim2.new(0.285, -9, 0.5, -9)
SliderKnob.BackgroundColor3 = COR_ROXO_CLARO
SliderKnob.Text = ""
SliderKnob.AutoButtonColor = false
SliderKnob.Parent = SliderTrilha

local KnobCorner = Instance.new("UICorner")
KnobCorner.CornerRadius = UDim.new(1, 0)
KnobCorner.Parent = SliderKnob

local function aplicarSensibilidadeELeveza(valor)
	valor = math.clamp(valor, 0.2, 3.0)
	estado.sensibilidade = valor

	pcall(function()
		UserInputService.MouseDeltaSensitivity = sensibilidadePadraoMouse * valor
	end)

	if valor > 1.15 then
		pcall(function()
			local lighting = game:GetService("Lighting")
			lighting.GlobalShadows = false
			for _, obj in ipairs(Workspace:GetDescendants()) do
				if obj:IsA("ParticleEmitter") or obj:IsA("Trail") then
					obj.Enabled = false
				end
			end
		end)
	end

	local rotulo = "Regular"
	if valor < 0.85 then
		rotulo = "Baixa"
	elseif valor > 1.35 then
		rotulo = "Alta + Leve"
	end

	LabelSenseValor.Text = string.format("Sense: %.2fx (%s)", valor, rotulo)
	local pct = math.clamp((valor - 0.2) / (3.0 - 0.2), 0, 1)
	SliderPreenchido.Size = UDim2.new(pct, 0, 1, 0)
	SliderKnob.Position = UDim2.new(pct, -9, 0.5, -9)
end

local arrastandoSlider = false

local function atualizarSliderPorX(posX)
	local absPos = SliderTrilha.AbsolutePosition.X
	local absSize = SliderTrilha.AbsoluteSize.X
	if absSize <= 0 then return end
	local pct = math.clamp((posX - absPos) / absSize, 0, 1)
	local novoValor = 0.2 + pct * (3.0 - 0.2)
	aplicarSensibilidadeELeveza(novoValor)
end

SliderKnob.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		arrastandoSlider = true
	end
end)

SliderTrilha.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		arrastandoSlider = true
		atualizarSliderPorX(input.Position.X)
	end
end)

UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		arrastandoSlider = false
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if arrastandoSlider and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
		atualizarSliderPorX(input.Position.X)
	end
end)

local function criarBtnSense(texto, xScale, callback)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(0.3, 0, 0, 28)
	btn.Position = UDim2.new(xScale, 0, 0, 96)
	btn.BackgroundColor3 = COR_CARD
	btn.Text = texto
	btn.TextColor3 = COR_TEXTO
	btn.TextSize = 11
	btn.Font = Enum.Font.GothamBold
	btn.AutoButtonColor = false
	btn.Parent = MiniSensePanel

	local c = Instance.new("UICorner")
	c.CornerRadius = UDim.new(0, 7)
	c.Parent = btn

	local s = Instance.new("UIStroke")
	s.Color = COR_ROXO
	s.Thickness = 1
	s.Parent = btn

	btn.MouseButton1Click:Connect(callback)
end

criarBtnSense("Abaixar", 0.04, function()
	aplicarSensibilidadeELeveza(0.60)
end)

criarBtnSense("Regular", 0.35, function()
	aplicarSensibilidadeELeveza(1.00)
end)

criarBtnSense("Aumentar", 0.66, function()
	aplicarSensibilidadeELeveza(2.10)
end)

-- ==========================================
-- 5. FUNÇÕES NA ABA AIMBOT
-- ==========================================
local setAimbotForte, setAimbotLeve

setAimbotForte = criarCardToggle(
	abaAimbot,
	1,
	"Aimbot Forte",
	"Gruda forte na cabeça do personagem sem soltar",
	function(ativo)
		estado.aimbotForte = ativo
		if ativo and estado.aimbotLeve then
			setAimbotLeve(false)
		end
	end
)

setAimbotLeve = criarCardToggle(
	abaAimbot,
	2,
	"Aimbot Leve",
	"Grude mais suave e disfarçado na cabeça",
	function(ativo)
		estado.aimbotLeve = ativo
		if ativo and estado.aimbotForte then
			setAimbotForte(false)
		end
	
