<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ranking Unidades — Web</title>
  <style>
    :root {
      --cabecalho: #0D2B52;
      --ouro: #FFB300;
      --azul: #1565C0;
      --azul-claro: #E3F2FD;
      --violeta-claro: #EDE7F6;
      --roxo: #6A1B9A;
      --ciano: #00838F;
      --laranja: #EF6C00;
      --verde: #2E7D32;
      --verde-claro: #E8F5E9;
      --ambar-claro: #FFF8E1;
      --rosa-claro: #FCE4EC;
      --vermelho: #C62828;
      --fundo: #F4F6FA;
      --borda: #D5DCE6;
      --texto: #182230;
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
      background: var(--fundo);
      color: var(--texto);
      padding: 12px;
    }

    .container {
      max-width: 820px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .card {
      background: #fff;
      border-radius: 14px;
      padding: 14px;
      border: 1px solid var(--borda);
      box-shadow: 0 2px 6px rgba(13, 43, 82, 0.06);
    }

    .header-card {
      background: var(--cabecalho);
      color: #fff;
      border: none;
    }
    .header-flex {
      display: flex;
      align-items: center;
      gap: 12px;
    }
    .header-logo {
      max-height: 54px;
      width: auto;
      max-width: 110px;
      border-radius: 10px;
      object-fit: contain;
      background: #fff;
      padding: 3px;
      flex-shrink: 0;
    }
    .header-title {
      margin: 0;
      font-size: 20px;
      font-weight: 700;
    }
    .header-sub {
      margin: 4px 0 0;
      font-size: 12px;
      color: var(--ouro);
      font-weight: 600;
    }

    .tabs {
      display: flex;
      gap: 6px;
      overflow-x: auto;
      padding-bottom: 4px;
    }
    .tab-btn {
      border: 1px solid var(--borda);
      background: #fff;
      color: var(--cabecalho);
      padding: 8px 12px;
      border-radius: 999px;
      font-weight: 600;
      font-size: 13px;
      white-space: nowrap;
      cursor: pointer;
    }
    .tab-btn.active {
      background: var(--cabecalho);
      color: #fff;
      border-color: var(--cabecalho);
    }

    .section-title {
      margin: 0 0 8px;
      font-size: 15px;
      font-weight: 700;
      color: var(--cabecalho);
    }

    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }
    @media (max-width: 600px) {
      .grid-2 { grid-template-columns: 1fr; }
    }

    label {
      display: block;
      font-size: 12px;
      font-weight: 600;
      margin-bottom: 4px;
      color: var(--cabecalho);
    }
    input, select {
      width: 100%;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid #B8C4D4;
      font-size: 14px;
      background: #fff;
      color: var(--texto);
    }

    .btn {
      border: none;
      border-radius: 10px;
      padding: 10px 12px;
      font-weight: 700;
      font-size: 13px;
      cursor: pointer;
      color: #fff;
      background: var(--azul);
    }
    .btn-verde { background: var(--verde); }
    .btn-roxo { background: var(--roxo); }
    .btn-ciano { background: var(--ciano); }
    .btn-laranja { background: var(--laranja); }
    .btn-ouro { background: var(--ouro); color: var(--cabecalho); }
    .btn-vermelho { background: var(--vermelho); }
    .btn-full { width: 100%; }

    .row {
      display: flex;
      gap: 8px;
      align-items: center;
      flex-wrap: wrap;
    }

    .membro-item {
      border: 1px solid var(--borda);
      border-radius: 12px;
      padding: 12px;
      background: #fff;
      margin-bottom: 8px;
    }
    .membro-topo {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 8px;
    }
    .avatar {
      width: 44px;
      height: 44px;
      border-radius: 50%;
      object-fit: cover;
      background: var(--azul-claro);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-weight: 700;
      color: var(--azul);
      flex-shrink: 0;
    }
    .thumb {
      width: 34px;
      height: 34px;
      border-radius: 8px;
      object-fit: cover;
      border: 1px solid var(--borda);
      background: var(--azul-claro);
    }

    .check-row {
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 6px 0;
      font-size: 14px;
    }
    .check-row input[type="checkbox"] {
      width: 18px;
      height: 18px;
      margin: 0;
    }

    .total-box {
      background: var(--cabecalho);
      color: #fff;
      border-radius: 14px;
      padding: 14px;
      text-align: center;
    }
    .total-pts {
      font-size: 22px;
      font-weight: 800;
      color: var(--ouro);
      margin: 0 0 10px;
    }

    .erro {
      color: var(--vermelho);
      font-size: 12px;
      font-weight: 700;
      margin-top: 4px;
    }
    .muted {
      font-size: 12px;
      color: #4A5A70;
    }
    .footer-txt {
      text-align: center;
      font-size: 12px;
      font-weight: 600;
      color: var(--cabecalho);
      padding: 6px 0 16px;
    }

    @media print {
      .no-print, .tabs, .btn, input, select { display: none !important; }
      body { background: #fff; padding: 0; }
      .card { box-shadow: none; border: 1px solid #ccc; }
    }
  </style>
</head>
<body>
  <div class="container" id="app"></div>

  <script>
    const STORAGE_KEY = "ranking_unidades_web_v2_db";
    const SENHA_PADRAO = "Rankunid156";
    const PONTOS_LENCO = 300;
    const PONTOS_AMIGO = 500;
    const PONTOS_CONVIDADO = 2000;
    const RODAPE_LIDER = "Projeto Lider Luiz Eduardo — Versão 2.0 (Web)";

    const CARGOS = {
      CONSELHEIRO: { rotulo: "Conselheiro(a)", horario: 30, kit: 30 },
      CAPITAO: { rotulo: "Capitão(ã)", horario: 25, kit: 30 },
      SECRETARIO: { rotulo: "Secretário(a) de Unidade", horario: 25, kit: 30 },
      DESBRAVADOR: { rotulo: "Desbravador(a)", horario: 20, kit: 30 }
    };

    const ATIVIDADES_LISTA = [
      { key: "escolaCompleta", rotulo: "Unidade completa na Escola Sabatina", pts: 500 },
      { key: "escolaKit", rotulo: "Unidade completa com kit (caderno, caneta e Bíblia)", pts: 500 },
      { key: "escolaHorario", rotulo: "Unidade completa no horário", pts: 500 },
      { key: "cultoDivino", rotulo: "Presença no Culto Divino", pts: 500 },
      { key: "cultoJa", rotulo: "Unidade — Culto JA", pts: 500 },
      { key: "visitarOrar", rotulo: "Unidade — Visitar uma pessoa e orar", pts: 1000 }
    ];

    function hojeIso() {
      return new Date().toISOString().slice(0, 10);
    }

    function daquiDiasIso(dias) {
      const d = new Date();
      d.setDate(d.getDate() + dias);
      return d.toISOString().slice(0, 10);
    }

    function estadoInicial() {
      return {
        liberado: false,
        senhaApp: SENHA_PADRAO,
        aba: 0,
        nomeClube: "Arautos da Verdade",
        nomeUnidade: "Unidade Falcão",
        metaMembros: 6,
        dataInicio: hojeIso(),
        dataFim: daquiDiasIso(29),
        diaLancamento: hojeIso(),
        horarioRef: "08:30",
        membros: [],
        convidados: [],
        atividades: {
          escolaCompleta: false,
          escolaKit: false,
          escolaHorario: false,
          cultoDivino: false,
          cultoJa: false,
          visitarOrar: false,
          fotos: {}
        }
      };
    }

    let state = carregarEstado();
    let erroSenha = "";
    let diretorLiberado = false;

    function carregarEstado() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return estadoInicial();
        return { ...estadoInicial(), ...JSON.parse(raw) };
      } catch {
        return estadoInicial();
      }
    }

    function salvarEstado() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {
        alert("Aviso: limite de armazenamento local atingido. Use o Backup para salvar.");
      }
    }

    function lerImagemArquivo(file, cb) {
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => cb(reader.result);
      reader.readAsDataURL(file);
    }

    function pontosMembro(m) {
      const cargo = CARGOS[m.cargo] || CARGOS.DESBRAVADOR;
      let total = 0;
      const dias = m.dias || {};
      Object.values(dias).forEach((d) => {
        total += (d.qtdHorario || 0) * cargo.horario;
        total += (d.qtdKit || 0) * cargo.kit;
        total += (d.qtdLenco || 0) * PONTOS_LENCO;
        total += (d.qtdAmigo || 0) * PONTOS_AMIGO;
      });
      return total;
    }

    function totaisGerais() {
      const meta = Math.max(1, Number(state.metaMembros) || 6);
      const bonus5Estrelas = state.membros.length >= meta ? 500 : 0;
      const ptsMembros = state.membros.reduce((acc, m) => acc + pontosMembro(m), 0);
      const ptsConvidados = Math.min(2, state.convidados.length) * PONTOS_CONVIDADO;
      const ptsAtividades = ATIVIDADES_LISTA.reduce(
        (acc, a) => acc + (state.atividades[a.key] ? a.pts : 0),
        0
      );
      return {
        meta,
        bonus5Estrelas,
        ptsMembros,
        ptsConvidados,
        ptsAtividades,
        total: ptsMembros + bonus5Estrelas + ptsConvidados + ptsAtividades
      };
    }

    function render() {
      const app = document.getElementById("app");
      if (!state.liberado) {
        app.innerHTML = `
          <div class="card header-card" style="text-align:center;">
            <div class="header-flex" style="justify-content:center;">
              <img class="header-logo" src="rank.png" alt="Logo Ranking Unidades" onerror="this.style.display='none'" />
              <div style="text-align:left;">
                <h1 class="header-title">Ranking Unidades</h1>
                <p class="header-sub">${state.nomeClube} • Acesso Web / iPhone</p>
              </div>
            </div>
          </div>
          <div class="card">
            <h2 class="section-title">Liberar Aplicativo</h2>
            <p class="muted">Digite a senha de liberação uma única vez neste navegador.</p>
            <label>Senha de liberação</label>
            <input id="inpSenhaLiberar" type="password" placeholder="Digite a senha" />
            ${erroSenha ? `<div class="erro">${erroSenha}</div>` : ""}
            <div style="margin-top:12px;">
              <button class="btn btn-verde btn-full" onclick="liberarApp()">Liberar Aplicativo</button>
            </div>
          </div>
          <div class="footer-txt">${RODAPE_LIDER}</div>
        `;
        return;
      }

      const totais = totaisGerais();

      app.innerHTML = `
        <div class="card header-card">
          <div class="header-flex">
            <img class="header-logo" src="rank.png" alt="Logo Ranking Unidades" onerror="this.style.display='none'" />
            <div>
              <h1 class="header-title">Ranking Unidades</h1>
              <p class="header-sub">${state.nomeClube} • ${state.nomeUnidade} • ${state.dataInicio} a ${state.dataFim} • Hora: ${state.horarioRef}</p>
            </div>
          </div>
        </div>

        <div class="tabs">
          <button class="tab-btn ${state.aba === 0 ? "active" : ""}" onclick="mudarAba(0)">Contagem</button>
          <button class="tab-btn ${state.aba === 1 ? "active" : ""}" onclick="mudarAba(1)">Período</button>
          <button class="tab-btn ${state.aba === 2 ? "active" : ""}" onclick="mudarAba(2)">Ranking / PDF</button>
          <button class="tab-btn ${state.aba === 3 ? "active" : ""}" onclick="mudarAba(3)">Backup</button>
          <button class="tab-btn ${state.aba === 4 ? "active" : ""}" onclick="mudarAba(4)">Diretor</button>
        </div>

        ${renderAba(totais)}

        <div class="footer-txt">${RODAPE_LIDER}</div>
      `;
    }

    function renderAba(totais) {
      if (state.aba === 0) return renderContagem(totais);
      if (state.aba === 1) return renderPeriodo();
      if (state.aba === 2) return renderRankingPdf(totais);
      if (state.aba === 3) return renderBackup(totais);
      return renderDiretor();
    }

    function renderContagem(totais) {
      const membrosHtml = state.membros.map((m) => {
        const cargo = CARGOS[m.cargo] || CARGOS.DESBRAVADOR;
        const dia = (m.dias && m.dias[state.diaLancamento]) || {};
        const ptsTotal = pontosMembro(m);
        return `
          <div class="membro-item">
            <div class="membro-topo">
              <div class="row">
                ${m.foto ? `<img class="avatar" src="${m.foto}" alt="" />` : `<div class="avatar">${m.nome.slice(0,1).toUpperCase()}</div>`}
                <div>
                  <strong>${m.nome}</strong><br />
                  <span class="muted">${cargo.rotulo} • Acumulado: <strong>${ptsTotal} pts</strong></span>
                </div>
              </div>
              <button class="btn btn-vermelho" onclick="removerMembro('${m.id}')">Excluir</button>
            </div>
            <div class="grid-2">
              <div class="row">
                <button class="btn" style="flex:1" onclick="lancarItemMembro('${m.id}', 'qtdHorario', 'fotoHorario')">+${cargo.horario} Horário</button>
                ${dia.fotoHorario ? `<img class="thumb" src="${dia.fotoHorario}" alt="" />` : ""}
              </div>
              <div class="row">
                <button class="btn btn-roxo" style="flex:1" onclick="lancarItemMembro('${m.id}', 'qtdKit', 'fotoKit')">+${cargo.kit} Cad/Can/Bíblia</button>
                ${dia.fotoKit ? `<img class="thumb" src="${dia.fotoKit}" alt="" />` : ""}
              </div>
              <div class="row">
                <button class="btn btn-laranja" style="flex:1" onclick="lancarItemMembro('${m.id}', 'qtdLenco', 'fotoLenco')">+${PONTOS_LENCO} Lenço</button>
                ${dia.fotoLenco ? `<img class="thumb" src="${dia.fotoLenco}" alt="" />` : ""}
              </div>
              <div class="row">
                <button class="btn btn-ciano" style="flex:1" onclick="lancarItemMembro('${m.id}', 'qtdAmigo', 'fotoAmigo')">+${PONTOS_AMIGO} Amigo</button>
                ${dia.fotoAmigo ? `<img class="thumb" src="${dia.fotoAmigo}" alt="" />` : ""}
              </div>
            </div>
          </div>
        `;
      }).join("");

      const ativHtml = ATIVIDADES_LISTA.map((a) => {
        const marcada = !!state.atividades[a.key];
        const fotoAtiv = state.atividades.fotos && state.atividades.fotos[a.key];
        return `
          <div class="membro-item">
            <label class="check-row">
              <input type="checkbox" ${marcada ? "checked" : ""} onchange="toggleAtividade('${a.key}', this.checked)" />
              <span><strong>${a.rotulo}</strong> (+${a.pts} pts)</span>
            </label>
            <div class="row" style="margin-top:6px;">
              ${fotoAtiv ? `<img class="thumb" src="${fotoAtiv}" alt="" />` : `<span class="muted">Sem foto</span>`}
              <label class="btn btn-laranja" style="margin:0;cursor:pointer;">
                Foto
                <input type="file" accept="image/*" capture="environment" style="display:none" onchange="fotoAtividade('${a.key}', this.files[0])" />
              </label>
            </div>
          </div>
        `;
      }).join("");

      const convHtml = state.convidados.map((c) => `
        <div class="row" style="justify-content:space-between;padding:4px 0;">
          <div class="row">
            ${c.foto ? `<img class="thumb" src="${c.foto}" alt="" />` : ""}
            <span><strong>${c.nome}</strong> (+${PONTOS_CONVIDADO} pts)</span>
          </div>
          <button class="btn btn-vermelho" onclick="removerConvidado('${c.id}')">Remover</button>
        </div>
      `).join("");

      return `
        <div class="card">
          <h2 class="section-title">1. Clube, Unidade, Dia e Horário</h2>
          <div class="grid-2">
            <div>
              <label>Nome do Clube</label>
              <input value="${state.nomeClube}" onchange="atualizarCampo('nomeClube', this.value)" />
            </div>
            <div>
              <label>Nome da Unidade</label>
              <input value="${state.nomeUnidade}" onchange="atualizarCampo('nomeUnidade', this.value)" />
            </div>
            <div>
              <label>Dia do Lançamento</label>
              <input type="date" value="${state.diaLancamento}" onchange="atualizarCampo('diaLancamento', this.value)" />
            </div>
            <div>
              <label>Horário de Referência</label>
              <input type="time" value="${state.horarioRef}" onchange="atualizarCampo('horarioRef', this.value)" />
            </div>
          </div>
          <div style="margin-top:10px;">
            <button class="btn btn-ciano btn-full" onclick="somarTodosNoDia()">Somar Dia (${state.diaLancamento}) para Todos</button>
          </div>
        </div>

        <div class="card">
          <h2 class="section-title">2. Meta 5 Estrelas: ${state.membros.length} / ${totais.meta} (+${totais.bonus5Estrelas} pts)</h2>
          <label>Meta de integrantes</label>
          <input type="number" min="1" value="${state.metaMembros}" onchange="atualizarCampo('metaMembros', Number(this.value) || 6)" />
        </div>

        <div class="card">
          <h2 class="section-title">3. Cadastrar Integrante</h2>
          <div class="grid-2">
            <div>
              <label>Nome do integrante</label>
              <input id="inpNomeMembro" placeholder="Ex.: Lucas" />
            </div>
            <div>
              <label>Cargo</label>
              <select id="selCargoMembro">
                ${Object.entries(CARGOS).map(([k, v]) => `<option value="${k}">${v.rotulo}</option>`).join("")}
              </select>
            </div>
          </div>
          <div class="row" style="margin-top:8px;">
            <label class="btn btn-laranja" style="margin:0;cursor:pointer;">
              Foto Câmera / Arquivo
              <input id="inpFotoMembro" type="file" accept="image/*" capture="environment" style="display:none" />
            </label>
            <button class="btn btn-verde" style="flex:1" onclick="adicionarMembro()">Adicionar na Unidade</button>
          </div>
        </div>

        <div class="card">
          <h2 class="section-title">Integrantes da Unidade (${state.membros.length})</h2>
          ${membrosHtml || `<p class="muted">Nenhum integrante cadastrado ainda.</p>`}
        </div>

        <div class="card">
          <h2 class="section-title">4. Convidados Externos (${Math.min(2, state.convidados.length)}/2 • +${totais.ptsConvidados} pts)</h2>
          <div class="row">
            <input id="inpNomeConvidado" placeholder="Nome do convidado" style="flex:1;min-width:180px;" />
            <label class="btn btn-laranja" style="margin:0;cursor:pointer;">
              Foto
              <input id="inpFotoConvidado" type="file" accept="image/*" capture="environment" style="display:none" />
            </label>
            <button class="btn btn-verde" onclick="adicionarConvidado()">Registrar (+2.000)</button>
          </div>
          <div style="margin-top:8px;">${convHtml}</div>
        </div>

        <div class="card">
          <h2 class="section-title">5. Atividades da Unidade (+${totais.ptsAtividades} pts)</h2>
          ${ativHtml}
        </div>

        <div class="total-box">
          <p class="total-pts">Pontuação Gerada: ${totais.total} pts</p>
          <button class="btn btn-ouro btn-full" onclick="mudarAba(2)">Ver Ranking e Salvar / Imprimir PDF</button>
        </div>
      `;
    }

    function renderPeriodo() {
      const ordenados = [...state.membros].sort((a, b) => pontosMembro(b) - pontosMembro(a));
      return `
        <div class="card">
          <h2 class="section-title">Configurar Período</h2>
          <div class="grid-2">
            <div>
              <label>Início do Período</label>
              <input type="date" value="${state.dataInicio}" onchange="atualizarCampo('dataInicio', this.value)" />
            </div>
            <div>
              <label>Fim do Período</label>
              <input type="date" value="${state.dataFim}" onchange="atualizarCampo('dataFim', this.value)" />
            </div>
          </div>
        </div>
        <div class="card">
          <h2 class="section-title">Pontuação Acumulada por Integrante</h2>
          ${ordenados.map((m) => `
            <div class="row" style="justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--borda);">
              <div><strong>${m.nome}</strong> <span class="muted">(${CARGOS[m.cargo].rotulo})</span></div>
              <strong>${pontosMembro(m)} pts</strong>
            </div>
          `).join("") || `<p class="muted">Sem integrantes.</p>`}
        </div>
      `;
    }

    function renderRankingPdf(totais) {
      const ordenados = [...state.membros].sort((a, b) => pontosMembro(b) - pontosMembro(a));
      return `
        <div class="card">
          <h2 class="section-title">Relatório — ${state.nomeUnidade}</h2>
          <p class="muted">Clube: ${state.nomeClube} • Período: ${state.dataInicio} a ${state.dataFim}</p>
          <p style="font-size:18px;font-weight:800;color:var(--azul);margin:8px 0;">Total Geral: ${totais.total} pts</p>
          <p class="muted">Integrantes: ${totais.ptsMembros} pts • 5 Estrelas: +${totais.bonus5Estrelas} pts • Convidados: +${totais.ptsConvidados} pts • Atividades: +${totais.ptsAtividades} pts</p>
          <div style="margin-top:10px;">
            <button class="btn btn-verde btn-full" onclick="window.print()">Salvar / Imprimir PDF</button>
          </div>
        </div>
        <div class="card">
          <h2 class="section-title">Classificação Individual</h2>
          ${ordenados.map((m, i) => `
            <div class="row" style="justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--borda);">
              <div><strong>#${i + 1} ${m.nome}</strong> <span class="muted">(${CARGOS[m.cargo].rotulo})</span></div>
              <strong>${pontosMembro(m)} pts</strong>
            </div>
          `).join("") || `<p class="muted">Nenhum integrante cadastrado.</p>`}
        </div>
      `;
    }

    function renderBackup(totais) {
      return `
        <div class="card">
          <h2 class="section-title">Backup e Restauração Local</h2>
          <p class="muted">Unidade: ${state.nomeUnidade} • Integrantes: ${state.membros.length} • Total: ${totais.total} pts</p>
          <div class="grid-2" style="margin-top:10px;">
            <button class="btn btn-verde" onclick="exportarBackup()">Baixar Backup (.json)</button>
            <label class="btn btn-ciano" style="text-align:center;cursor:pointer;margin:0;">
              Restaurar Backup (.json)
              <input type="file" accept="application/json,.json" style="display:none" onchange="importarBackup(this.files[0])" />
            </label>
          </div>
        </div>
      `;
    }

    function renderDiretor() {
      return `
        <div class="card">
          <h2 class="section-title">Área do Diretor</h2>
          <label>Senha do Diretor</label>
          <input id="inpSenhaDiretor" type="password" placeholder="Digite a senha do diretor" />
          <div style="margin-top:10px;">
            <button class="btn btn-full" onclick="entrarDiretor()">Entrar como Diretor</button>
          </div>
          ${diretorLiberado ? `
            <hr style="margin:14px 0;border:none;border-top:1px solid var(--borda);" />
            <label>Nova senha do aplicativo</label>
            <input id="inpNovaSenhaApp" type="password" placeholder="Nova senha" />
            <div style="margin-top:8px;">
              <button class="btn btn-verde btn-full" onclick="salvarNovaSenhaApp()">Salvar Nova Senha</button>
            </div>
          ` : ""}
        </div>
      `;
    }

    function liberarApp() {
      const val = (document.getElementById("inpSenhaLiberar").value || "").trim();
      if (val === state.senhaApp || val === SENHA_PADRAO) {
        state.liberado = true;
        erroSenha = "";
        salvarEstado();
        render();
      } else {
        erroSenha = "Senha incorreta. Tente novamente.";
        render();
      }
    }

    function mudarAba(idx) {
      state.aba = idx;
      salvarEstado();
      render();
    }

    function atualizarCampo(campo, valor) {
      state[campo] = valor;
      salvarEstado();
      render();
    }

    function adicionarMembro() {
      const nome = (document.getElementById("inpNomeMembro").value || "").trim();
      const cargo = document.getElementById("selCargoMembro").value;
      const arq = document.getElementById("inpFotoMembro").files[0];
      if (!nome) return alert("Informe o nome do integrante.");

      const criar = (foto) => {
        state.membros.push({
          id: String(Date.now()) + Math.random().toString(36).slice(2, 6),
          nome,
          cargo,
          foto: foto || null,
          dias: {}
        });
        salvarEstado();
        render();
      };

      if (arq) lerImagemArquivo(arq, criar);
      else criar(null);
    }

    function removerMembro(id) {
      state.membros = state.membros.filter((m) => m.id !== id);
      salvarEstado();
      render();
    }

    function lancarItemMembro(id, campoQtd, campoFoto) {
      const m = state.membros.find((x) => x.id === id);
      if (!m) return;
      if (!m.dias) m.dias = {};
      if (!m.dias[state.diaLancamento]) m.dias[state.diaLancamento] = {};
      const dia = m.dias[state.diaLancamento];

      const inputTemp = document.createElement("input");
      inputTemp.type = "file";
      inputTemp.accept = "image/*";
      inputTemp.capture = "environment";
      inputTemp.onchange = () => {
        const file = inputTemp.files[0];
        const concluir = (fotoData) => {
          dia[campoQtd] = (dia[campoQtd] || 0) + 1;
          if (fotoData) dia[campoFoto] = fotoData;
          salvarEstado();
          render();
        };
        if (file) lerImagemArquivo(file, concluir);
        else concluir(null);
      };
      inputTemp.click();
    }

    function somarTodosNoDia() {
      if (!state.membros.length) return alert("Cadastre integrantes primeiro.");
      state.membros.forEach((m) => {
        if (!m.dias) m.dias = {};
        if (!m.dias[state.diaLancamento]) m.dias[state.diaLancamento] = {};
        const d = m.dias[state.diaLancamento];
        d.qtdHorario = (d.qtdHorario || 0) + 1;
        d.qtdKit = (d.qtdKit || 0) + 1;
      });
      salvarEstado();
      render();
    }

    function adicionarConvidado() {
      const nome = (document.getElementById("inpNomeConvidado").value || "").trim();
      const arq = document.getElementById("inpFotoConvidado").files[0];
      if (!nome) return alert("Informe o nome do convidado.");

      const criar = (foto) => {
        state.convidados.push({
          id: String(Date.now()),
          nome,
          foto: foto || null
        });
        salvarEstado();
        render();
      };

      if (arq) lerImagemArquivo(arq, criar);
      else criar(null);
    }

    function removerConvidado(id) {
      state.convidados = state.convidados.filter((c) => c.id !== id);
      salvarEstado();
      render();
    }

    function toggleAtividade(key, checked) {
      state.atividades[key] = checked;
      salvarEstado();
      render();
    }

    function fotoAtividade(key, file) {
      if (!file) return;
      lerImagemArquivo(file, (dataUrl) => {
        if (!state.atividades.fotos) state.atividades.fotos = {};
        state.atividades.fotos[key] = dataUrl;
        salvarEstado();
        render();
      });
    }

    function exportarBackup() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: "application/json" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `backup_ranking_unidades_${hojeIso()}.json`;
      a.click();
      URL.revokeObjectURL(url);
    }

    function importarBackup(file) {
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(reader.result);
          state = { ...estadoInicial(), ...parsed, liberado: true };
          salvarEstado();
          render();
          alert("Backup restaurado com sucesso!");
        } catch {
          alert("Arquivo de backup inválido.");
        }
      };
      reader.readAsText(file);
    }

    function entrarDiretor() {
      const val = (document.getElementById("inpSenhaDiretor").value || "").trim();
      if (val === SENHA_PADRAO) {
        diretorLiberado = true;
        render();
      } else {
        alert("Senha do diretor incorreta.");
      }
    }

    function salvarNovaSenhaApp() {
      const val = (document.getElementById("inpNovaSenhaApp").value || "").trim();
      if (!val) return alert("Digite a nova senha.");
      state.senhaApp = val;
      salvarEstado();
      alert("Senha do aplicativo atualizada.");
      render();
    }

    render();
  </script>
</body>
</html>
