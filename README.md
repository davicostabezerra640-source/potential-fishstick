<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cockpit Manager 2.0 - Grid 2026</title>
    <style>
        body { background-color: #0b0f19; color: #f3f4f6; font-family: 'Segoe UI', sans-serif; padding: 20px; margin: 0; }
        .main-container { max-width: 1400px; margin: 0 auto; display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
        
        h1 { grid-column: 1 / -1; text-align: center; color: #e10600; text-transform: uppercase; letter-spacing: 2px; margin-bottom: 5px; }
        .subtitle { grid-column: 1 / -1; text-align: center; color: #9ca3af; margin-bottom: 25px; margin-top: 0; }
        
        .card { background: #111827; padding: 20px; border-radius: 8px; border: 1px solid #374151; margin-bottom: 20px; }
        h2 { margin-top: 0; text-transform: uppercase; font-size: 16px; color: #00a19c; letter-spacing: 1px; display: flex; align-items: center; gap: 8px; }
        
        /* Botões Gerais */
        .btn { border: none; padding: 10px 15px; color: white; border-radius: 5px; cursor: pointer; font-weight: bold; text-transform: uppercase; margin-right: 5px; margin-bottom: 5px; font-size: 11px; transition: 0.2s; }
        .btn-quali { background: #3b82f6; }
        .btn-quali:hover { background: #2563eb; }
        .btn-race { background: #e10600; width: 100%; padding: 12px; font-size: 14px; letter-spacing: 1px; }
        .btn-race:hover { background: #b90500; }
        .btn-pit { background: #10b981; width: 100%; margin-top: 10px; padding: 12px; }
        .btn-upgrade { background: #00a19c; }
        .btn-upgrade:hover { background: #007e7a; }
        .btn-reset { background: #4b5563; }
        .btn-reset:hover { background: #ef4444; }
        .btn:disabled { background: #374151 !important; color: #9ca3af; cursor: not-allowed; transform: none !important; }

        /* Badges de Pneus */
        .tyre-badge { padding: 4px 10px; border-radius: 20px; font-weight: bold; color: #000; font-size: 11px; display: inline-block; text-align: center; }
        .tyre-S { background: #ef4444; color: #fff; } 
        .tyre-M { background: #facc15; } 
        .tyre-H { background: #ffffff; } 
        .tyre-I { background: #10b981; color: #fff; } 
        .tyre-W { background: #3b82f6; color: #fff; } 

        /* Clima e Monitor */
        .panel-flex { display: flex; justify-content: space-between; background: #1f2937; padding: 12px; border-radius: 6px; margin-bottom: 15px; font-size: 13px; }
        .console { background: #000; font-family: 'Courier New', monospace; padding: 12px; border-radius: 6px; height: 180px; overflow-y: auto; color: #10b981; font-size: 12px; margin-top: 10px; border: 1px solid #1f2937; }

        /* Barras de progresso */
        .bar-bg { background: #1f2937; height: 10px; border-radius: 5px; overflow: hidden; margin-top: 5px; margin-bottom: 12px; }
        .bar-fill { height: 100%; width: 100%; transition: width 0.4s ease, background-color 0.3s; }
        
        /* Tabelas de Campeonato */
        .tables-section { grid-column: 1 / -1; display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
        .champ-table { width: 100%; border-collapse: collapse; background: #111827; border: 1px solid #374151; font-size: 13px; }
        .champ-table th, .champ-table td { padding: 8px 12px; text-align: left; border-bottom: 1px solid #374151; }
        .champ-table th { background: #1f2937; color: #00a19c; text-transform: uppercase; font-size: 11px; }

        .txt-green { color: #10b981; font-weight: bold; }
        .txt-mercedes { color: #00a19c; font-weight: bold; }
    </style>
</head>
<body>

    <h1>Cockpit Manager 2.0</h1>
    <p class="subtitle">Simulador de Estratégia & Gestão • Regulamento da Temporada 2026</p>
    
    <div class="main-container">
        
        <!-- COLUNA ESQUERDA: FÁBRICA, DESENVOLVIMENTO E MOTOR -->
        <div>
            <!-- Painel de Finanças e P&D -->
            <div class="card">
                <h2>🏭 Departamento de P&D e Finanças</h2>
                <div class="panel-flex">
                    <div>Escuderia: <span class="txt-mercedes">Audi F1 Team</span></div>
                    <div>Orçamento: <span id="display-orcamento" class="txt-green">€25.000.000</span></div>
                </div>
                
                <label style="font-size:12px;">Evolução de Aerodinâmica:</label>
                <div style="display:flex; justify-content:space-between; align-items:center; gap:10px;">
                    <div class="bar-bg" style="flex-grow:1;"><div id="bar-aero" class="bar-fill" style="width: 65%; background-color:#00a19c;"></div></div>
                    <button class="btn btn-upgrade" onclick="melhorarPeca('aero', 4000000)">Upgrade (€4M)</button>
                </div>

                <label style="font-size:12px;">Evolução de Chassi:</label>
                <div style="display:flex; justify-content:space-between; align-items:center; gap:10px;">
                    <div class="bar-bg" style="flex-grow:1;"><div id="bar-chassi" class="bar-fill" style="width: 70%; background-color:#00a19c;"></div></div>
                    <button class="btn btn-upgrade" onclick="melhorarPeca('chassi', 3000000)">Upgrade (€3M)</button>
                </div>
            </div>

            <!-- Painel do Motor -->
            <div class="card">
                <h2>🚀 Fornecimento de Unidade de Potência (PU)</h2>
                <p style="font-size: 12px; color:#9ca3af; margin-top:0;">Mude o fornecedor para alterar os multiplicadores de reta e confiabilidade na corrida.</p>
                
                <div style="display:grid; grid-template-columns: 1fr 1fr; gap:10px;">
                    <button class="btn" style="background:#1f2937; border-left:3px solid #00a19c;" onclick="mudarMotor('Mercedes', 15000000)">Mercedes HPP (€15M)</button>
                    <button class="btn" style="background:#1f2937; border-left:3px solid #ef4444;" onclick="mudarMotor('Ferrari', 15000000)">Ferrari Power (€15M)</button>
                    <button class="btn" style="background:#1f2937; border-left:3px solid #1e3a8a;" onclick="mudarMotor('Red Bull Ford', 14000000)">RB Ford PT (€14M)</button>
                    <button class="btn" style="background:#1f2937; border-left:3px solid #facc15;" onclick="mudarMotor('Honda', 16000000)">Honda HRC (€16M)</button>
                </div>
                <div class="panel-flex" style="margin-top:15px; margin-bottom:0;">
                    <div>Motor Atual: <span id="lbl-motor-nome" style="font-weight:bold; color:#00a19c;">Mercedes HPP</span></div>
                    <div>Saúde da PU: <span id="lbl-motor-vida" class="txt-green">100%</span></div>
                </div>
            </div>

            <!-- Estratégia de Boxes -->
            <div class="card">
                <h2>🔧 Oficina de Estratégia de Pneus</h2>
                <p style="font-size:12px; color:#9ca3af; margin-top:0;">Escolha o pneu e ordene a parada obrigatória.</p>
                <button class="btn tyre-S" onclick="agendarPneu('S')">Macio (S)</button>
                <button class="btn tyre-M" onclick="agendarPneu('M')">Médio (M)</button>
                <button class="btn tyre-H" onclick="agendarPneu('H')">Duro (H)</button>
                <button class="btn tyre-I" onclick="agendarPneu('I')">Inter (I)</button>
                <button class="btn tyre-W" onclick="agendarPneu('W')">Chuva (W)</button>
                
                <div class="panel-flex" style="margin-top:15px;">
                    <div>Próximo Composto: <span id="lbl-proximo-pneu" class="tyre-badge tyre-M">M</span></div>
                    <div>Comando: <span id="lbl-status-box" style="font-weight:bold; color:#ef4444;">Pista Livre</span></div>
                </div>
                <button id="btn-chamar-box" class="btn btn-pit" onclick="acionarPitstop()" disabled>Chamar para os Boxes nesta volta</button>
            </div>
        </div>

        <!-- COLUNA DIREITA: FIM DE SEMANA DE GP (RACE ENGINE) -->
        <div>
            <!-- Sessão de Classificação -->
            <div class="card">
                <h2>⏱️ Fim de Semana de GP - Treino de Classificação</h2>
                <p style="font-size:12px; color:#9ca3af; margin-top:0;">O regulamento exige passar pelos cortes eliminatórios do Q1 e Q2.</p>
                <button id="btn-q1" class="btn btn-quali" onclick="executarQuali(1)">Disputar Q1</button>
                <button id="btn-q2" class="btn btn-quali" onclick="executarQuali(2)" disabled>Disputar Q2</button>
                <button id="btn-q3" class="btn btn-quali" onclick="executarQuali(3)" disabled>Disputar Q3 (Pole)</button>
                
                <div class="console" id="quali-log" style="height:70px; margin-top:10px;">Aguardando sinal verde na saída dos boxes para o Q1...</div>
            </div>

            <!-- Corrida Ativa -->
            <div class="card">
                <h2>🌦️ Condições Ambientais & Corrida</h2>
                <div class="panel-flex">
                    <div>Tempo: <span id="lbl-clima-txt" style="color:#facc15; font-weight:bold;">Ensolarado ☀️</span></div>
                    <div>Umidade da Pista: <span id="lbl-agua-pista" style="font-weight:bold;">0%</span></div>
                </div>

                <button id="btn-iniciar-corrida" class="btn btn-race" onclick="startCorrida()" disabled>Apagar as Luzes (Iniciar Corrida)</button>
                
                <div style="margin-top:15px; display:grid; grid-template-columns: 1fr 1fr; gap:10px; background:#1f2937; padding:12px; border-radius:6px; font-size:13px;">
                    <div>Grid de Largada: <span id="lbl-grid-inicial" style="font-weight:bold;">--</span><br>Posição em Pista: <span id="lbl-pos-atual" style="font-size:16px; font-weight:bold; color:#00a19c;">--</span></div>
