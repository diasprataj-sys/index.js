const { EmbedBuilder } = require('discord.js');
// Importa o arquivo de configuração de cores (ajuste o caminho se necessário)
const config = require('../../../config.json');

// --- CONSTANTES DO JOGO UNO ---
const CORES = ['Azul', 'Verde', 'Vermelho', 'Amarelo'];
const NUMEROS = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9'];
const ESPECIAIS_VALOR = ['+2', 'Bloqueio', 'Reverso'];
// Mantendo Coringas padrões: +4, MudaCor, TrocaMaos
const CORINGAS_ESPECIAIS = ['+4', 'MudaCor', 'TrocaMaos']; 
const CARTAS_INICIAIS = 7;
const PREFIXO_COMANDO = '.'; 
const TEMPO_EXPLICACAO_MS = 30000; // 30 segundos

// Mapeamento de Emojis
const EMOJI_CORES = {
    'Azul': '🟦', 'Verde': '🟩', 'Vermelho': '🟥', 'Amarelo': '🟨',
    'Coringa': '🃏'
};
const EMOJI_NUMEROS = {
    '0': '0️⃣', '1': '1️⃣', '2': '2️⃣', '3': '3️⃣', '4': '4️⃣',
    '5': '5️⃣', '6': '6️⃣', '7': '7️⃣', '8': '8️⃣', '9': '9️⃣'
};
const EMOJI_PUNICAO = '➕';

// --- Funções de Utilidade ---

const criarBaralho = () => {
    let baralho = [];
    
    for (const cor of CORES) {
        baralho.push({ cor, valor: '0', emoji: EMOJI_CORES[cor] });
        for (let i = 0; i < 2; i++) { // Duas cópias de 1 a 9 e cartas de ação
            for (const num of NUMEROS.slice(1)) {
                baralho.push({ cor, valor: num, emoji: EMOJI_CORES[cor] });
            }
            for (const especial of ESPECIAIS_VALOR) { // +2, Bloqueio, Reverso
                baralho.push({ cor, valor: especial, emoji: EMOJI_CORES[cor] });
            }
        }
    }
    
    // Coringas (4 de cada)
    for (let i = 0; i < 4; i++) {
        baralho.push({ cor: 'Coringa', valor: '+4', emoji: EMOJI_CORES['Coringa'] });
        baralho.push({ cor: 'Coringa', valor: 'MudaCor', emoji: EMOJI_CORES['Coringa'] });
        baralho.push({ cor: 'Coringa', valor: 'TrocaMaos', emoji: EMOJI_CORES['Coringa'] });
    }
    return baralho; // Retorna o array completo
};

const embaralhar = (array) => {
    for (let i = array.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [array[i], array[j]] = [array[j], array[i]];
    }
};

const calcularPontos = (mao) => {
    let pontos = 0;
    for (const carta of mao) {
        if (NUMEROS.includes(carta.valor)) {
            pontos += parseInt(carta.valor);
        } else if (ESPECIAIS_VALOR.includes(carta.valor)) {
            pontos += 20;
        } else if (CORINGAS_ESPECIAIS.includes(carta.valor)) {
            pontos += 50;
        }
    }
    return pontos;
};

// ... (O restante das funções de utilidade como proximoJogador, parseJogada, etc. devem permanecer como estão)

// ADICIONE ESTE BLOCO COMPLETO AQUI
const parseJogada = (mao, args) => {
    // args pode ser ['9', 'azul'] OU ['9', 'azul', '9', 'azul']
    if (args.length !== 2 && args.length !== 4) return null;
    
    const cartasJogadas = [];
    const indicesUsados = new Set();
    
    // --- Lógica para encontrar a primeira carta ---
    const valor1 = args[0];
    const cor1 = args[1].charAt(0).toUpperCase() + args[1].slice(1).toLowerCase();
    
    let indice1 = -1;
    for (let i = 0; i < mao.length; i++) {
        const c = mao[i];
        if (c.valor.toLowerCase() === valor1.toLowerCase() && c.cor.toLowerCase() === cor1.toLowerCase()) {
            indice1 = i;
            break;
        }
    }

    if (indice1 === -1) return null; 
    cartasJogadas.push({ indice: indice1, carta: mao[indice1] });
    indicesUsados.add(indice1);

    // --- Lógica para encontrar a segunda carta (se houver) ---
    if (args.length === 2) return cartasJogadas;

    const valor2 = args[2];
    const cor2 = args[3].charAt(0).toUpperCase() + args[3].slice(1).toLowerCase();

    // Regra: A segunda carta deve ser IDÊNTICA à primeira
    if (valor1.toLowerCase() !== valor2.toLowerCase() || cor1.toLowerCase() !== cor2.toLowerCase()) {
        return null; 
    }

    let indice2 = -1;
    for (let i = 0; i < mao.length; i++) {
        if (i !== indice1) {
            const c = mao[i];
             if (c.valor.toLowerCase() === valor2.toLowerCase() && c.cor.toLowerCase() === cor2.toLowerCase()) {
                indice2 = i;
                break;
            }
        }
    }

    if (indice2 === -1) return null; 
    cartasJogadas.push({ indice: indice2, carta: mao[indice2] });
    return cartasJogadas;
};
// FIM DO BLOCO A SER ADICIONADO

const proximoJogador = (estado) => {
    const jogadores = estado.jogadores;
    const indexAtual = estado.indexAtual;
    const direcao = estado.direcao;
    let novoIndex = (indexAtual + direcao) % jogadores.length;
    
    if (novoIndex < 0) {
        novoIndex += jogadores.length;
    }
    
    estado.indexAtual = novoIndex;
    estado.jogadorAtual = jogadores[novoIndex];
};

const enviarStatusTurno = async (client, estado, mensagemAdicional = null) => {
    const guild = await client.guilds.fetch(estado.guildId);
    const jogadorAtual = await client.users.fetch(estado.jogadorAtual);
    const ultimaCarta = estado.pilhaDescarte[estado.pilhaDescarte.length - 1];
    const maoAtual = estado.maos.get(estado.jogadorAtual);
    
    const representacaoMao = maoAtual.map((c, i) => {
        const emojiValor = EMOJI_NUMEROS[c.valor] || c.valor; 
        return `${i + 1}: ${c.emoji} ${emojiValor} - ${c.cor}`;
    }).join('\n');
    
    const emojiUltimaCarta = EMOJI_NUMEROS[ultimaCarta.valor] || ultimaCarta.valor;
    
    const embedTurno = new EmbedBuilder()
        .setTitle(`🃏 É o Seu Turno no Servidor: ${guild.name}`)
        .setDescription(mensagemAdicional || `Sua mão atualizada. Use \`${PREFIXO_COMANDO}uno [carta/ação]\` **no chat do servidor**.`)
        .addFields(
            { name: 'Última Carta', value: `${ultimaCarta.emoji} ${emojiUltimaCarta} - ${ultimaCarta.cor}`, inline: true },
            { name: 'Cor Atual', value: estado.ultimaCor ? `${EMOJI_CORES[estado.ultimaCor]} ${estado.ultimaCor}` : 'Nenhuma', inline: true },
            { name: 'Punição', value: estado.cartasAComer > 0 ? `**${estado.cartasAComer}** ${EMOJI_PUNICAO} Pendente` : 'Nenhuma', inline: true },
            { name: `Sua Mão (${maoAtual.length} cartas)`, value: representacaoMao }
        )
        .setFooter({ text: `Ações: ${PREFIXO_COMANDO}uno comer, ${PREFIXO_COMANDO}uno uno (se tiver 1 carta)` })
        .setColor(config.colors.yellow); 

    try {
        await jogadorAtual.send({ embeds: [embedTurno] });
        await client.channels.cache.get(estado.channelId).send(`📢 É a vez de <@${estado.jogadorAtual}>! Sua mão foi enviada por DM.`);
    } catch (e) {
        console.error("Não foi possível enviar DM para o jogador atual:", jogadorAtual.tag);
        await client.channels.cache.get(estado.channelId).send(`🚨 Não consegui enviar a mão para <@${estado.jogadorAtual}> por DM. Habilite o DM para receber suas cartas.`);
    }
};

const encerrarJogo = async (client, estado, vencedorId) => {
    const canal = await client.channels.fetch(estado.channelId).catch(() => null); 

    let ranking = [];
    for (const id of estado.jogadores) {
        const mao = estado.maos.get(id);
        const pontos = calcularPontos(mao);
        const nome = estado.jogadoresMap.get(id);
        ranking.push({ id, nome, cartas: mao.length, pontos });
    }
    
    ranking.sort((a, b) => {
        if (a.cartas !== b.cartas) return a.cartas - b.cartas; // 1º critério: Menos cartas
        return a.pontos - b.pontos; // 2º critério: Menos pontos
    });
    
    const rankingText = ranking.map((p, index) => {
        let emoji = '';
        if (index === 0) emoji = '🥇 Vencedor';
        else if (index === 1) emoji = '🥈 2º Lugar';
        else if (index === 2) emoji = '🥉 3º Lugar';
        else emoji = '💀';

        return `${emoji} **${p.nome}** - ${p.cartas} cartas restantes (${p.pontos} pts)`;
    }).join('\n');

    const rankingEmbed = new EmbedBuilder()
        .setTitle('🏆 FIM DE JOGO: Classificação Final!')
        .setDescription(rankingText)
        .setFooter({ text: vencedorId ? `Vencedor: ${estado.jogadoresMap.get(vencedorId)}` : 'O jogo foi encerrado manualmente.' })
        .setColor(config.colors.gold);

    if (canal) {
        await canal.send({ embeds: [rankingEmbed] });
    }

    delete gameStates[estado.guildId];
};


// --- O COMANDO UNO ---
module.exports = {
    name: 'uno',
    description: 'Inicia, gerencia e joga um jogo de Uno.',
    aliases: ['u'],
    
    async execute(message, args, conversas, client, gameStates) {
        if (!message.guild) return message.reply("Comandos de jogo devem ser usados no chat do servidor.");
        
        const guildId = message.guild.id;
        const estado = gameStates[guildId];
        const jogadorId = message.author.id;
        const acao = args[0] ? args[0].toLowerCase() : null;

        // --- 1. LÓGICA DE GESTÃO (iniciar / parar) ---
        if (acao === 'parar') {
            if (!estado || !estado.ativo) return message.reply('Não há jogo ativo.');
            // ... (Verificação de permissão)
            await encerrarJogo(client, estado, null); 
            return message.channel.send('🛑 **O jogo de UNO foi encerrado manualmente!**');
        }

        if (acao === 'iniciar') {
            if (estado && estado.ativo) return message.reply('Já existe um jogo ativo.');
            
            // --- FASE DE PRÉ-INÍCIO E EXPLICAÇÃO ---
            const jogadores = message.mentions.members.filter(m => !m.user.bot);
            const jogadoresArray = [message.member, ...jogadores.values()];
            // ... (Validação de jogadores) ...

            const explicacaoEmbed = new EmbedBuilder()
                .setTitle('🃏 Regras do UNO - Leitura Obrigatória!')
                .setDescription(`
                    **1. Objetivo:** Ficar sem cartas.
                    **2. Jogada:** Digite \`${PREFIXO_COMANDO}uno [valor] [cor]\` (Ex: \`.uno 9 azul\`).
                    **3. Regras:** Cor com cor, número com número, símbolo com símbolo.
                    **4. Cartas Duplas:** Se tiver 2 cartas IDÊNTICAS (valor e cor), pode jogá-las juntas: \`.uno 9 azul 9 azul\`.
                    **5. Sem Jogada:** Use \`${PREFIXO_COMANDO}uno comer\` para receber +1 carta (e perder a vez).
                    **6. UNO!:** Se ficar com 1 carta, use \`${PREFIXO_COMANDO}uno uno\` **antes** que o próximo jogador jogue.
                    
                    **O jogo começará em 30 segundos!**
                `)
                .setColor(config.colors.blue);
            
            const msgInicial = await message.channel.send({ embeds: [explicacaoEmbed] });
            
            // Espera o tempo de explicação antes de iniciar de fato
            await new Promise(resolve => setTimeout(resolve, TEMPO_EXPLICACAO_MS));
            
// --- FASE DE INICIALIZAÇÃO DE ESTADO ---
let baralho = criarBaralho(); embaralhar(baralho);
let maos = new Map();
let jogadoresMap = new Map();
let jogadoresIds = jogadoresArray.map(m => m.id);

// Distribui as cartas e mapeia os jogadores
for (const membro of jogadoresArray) {
    maos.set(membro.id, baralho.splice(0, CARTAS_INICIAIS));
    jogadoresMap.set(membro.id, membro.user.tag);
}

// 1. Sorteia a Primeira Carta (Deve ser numérica e não Coringa)
let indiceCarta = baralho.findIndex(c => c.cor !== 'Coringa' && NUMEROS.includes(c.valor));
// Caso raro: se o baralho não tiver cartas numéricas no início (improvável, mas evita erro)
if (indiceCarta === -1) { 
    indiceCarta = baralho.findIndex(c => c.cor !== 'Coringa');
    if (indiceCarta === -1) return message.channel.send("Erro: Não foi possível sortear uma carta inicial válida.");
}
const primeiraCarta = baralho.splice(indiceCarta, 1)[0]; // <-- AGORA ESTÁ DEFINIDA
const emojiPrimeiraCarta = EMOJI_NUMEROS[primeiraCarta.valor] || primeiraCarta.valor; // <-- Defina o emoji aqui

// 2. Sorteia o Jogador Inicial
embaralhar(jogadoresIds);
const jogadorInicial = jogadoresIds[0];

// Cria o objeto de estado (NOVO ESTADO)
const novoEstado = {
    ativo: true, jogadores: jogadoresIds, maos: maos, pilhaDescarte: [primeiraCarta],
    jogadorAtual: jogadorInicial, direcao: 1, indexAtual: 0, cartasAComer: 0, 
    chamadasUno: new Set(), ultimaCor: primeiraCarta.cor, guildId: guildId,
    channelId: message.channel.id, baralho: baralho, jogadoresMap: jogadoresMap,
    aguardandoAcaoCoringa: null, trocaMaosTargets: null 
};
gameStates[guildId] = novoEstado;

// Envia Mão Inicial (DM) para todos
let listaJogadores = [];
for (const membro of jogadoresArray) { 
    const mao = maos.get(membro.id);
    const representacaoMao = mao.map((c, i) => {
        const emojiValor = EMOJI_NUMEROS[c.valor] || c.valor;
        return `${i + 1}: ${c.emoji} ${emojiValor} - ${c.cor}`;
    }).join('\n');
    
    try {
        await membro.send({
            embeds: [new EmbedBuilder()
                .setTitle(`🃏 Suas ${mao.length} Cartas UNO no Servidor: ${message.guild.name}`)
                .setDescription(`O jogo está no canal: **<#${message.channel.id}>**\n\n**Suas Cartas:**\n${representacaoMao}`)
                .setFooter({ text: `Use: ${PREFIXO_COMANDO}uno [carta/ação] no chat.` })
                .setColor(config.colors.blueViolet) 
            ]
        });
        listaJogadores.push(`• ${membro.user.tag} (${mao.length} cartas)`);

    } catch (error) {
        console.error(`Erro ao enviar DM para ${membro.user.tag}:`, error);
        message.channel.send(`❌ Não consegui enviar as cartas para ${membro.user.tag}. O jogo foi abortado.`);
        delete gameStates[guildId];
        return; 
    }
}
            // Notificação de Início no Chat
            const inicioEmbed = new EmbedBuilder()
                .setTitle('🔥 Jogo de UNO Iniciado!')
                .setDescription(`**Primeira Carta:** ${primeiraCarta.emoji} ${emojiPrimeiraCarta} - ${primeiraCarta.cor}\n**Começa:** <@${jogadorInicial}>`)
                .setColor(config.colors.green);

            await msgInicial.edit({ embeds: [inicioEmbed] }); // Edita a mensagem de explicação
            await enviarStatusTurno(client, novoEstado, `O jogo começou! Use \`.uno [carta/ação]\` no chat.`);
            return;
        }

        // --- 2. VERIFICAÇÃO DE ESTADO E TURNO PARA JOGADA ---
        if (!estado || !estado.ativo) return message.reply('Não há nenhum jogo de Uno ativo neste servidor.');
        if (message.channel.id !== estado.channelId) return message.reply(`Por favor, use o canal onde o jogo foi iniciado: <#${estado.channelId}>.`);
        if (jogadorId !== estado.jogadorAtual) return message.reply('Aguarde, não é o seu turno!');

        const ultimaCarta = estado.pilhaDescarte[estado.pilhaDescarte.length - 1];
        const jogadorNome = message.author.tag;
        const mao = estado.maos.get(jogadorId);

        // --- 3. LÓGICA DE AÇÃO CORINGA PENDENTE (Se a cor/alvo precisa ser definido) ---
        if (estado.aguardandoAcaoCoringa) {
            // Lógica de escolha de Cor/Alvo (TrocaMaos) para Coringas
            // ... (Implementação exata da lógica do passo anterior, adaptando as respostas para 'message.reply')
            // ... (Lógica de Troca de Mãos e escolha de Cor) ...
            
            const corEscolhida = CORES.map(c => c.toLowerCase()).find(c => c === acao);
            if (corEscolhida) {
                estado.ultimaCor = corEscolhida.charAt(0).toUpperCase() + corEscolhida.slice(1);
                estado.aguardandoAcaoCoringa = null; 
                estado.trocaMaosTargets = null;
                message.reply(`Cor definida para ${estado.ultimaCor}.`);
                proximoJogador(estado);
                await enviarStatusTurno(client, estado, `A cor foi definida para ${estado.ultimaCor}.`);
            } else {
                 return message.reply("Por favor, escolha a cor ou o alvo da ação pendente.");
            }
            return;
        }

        // --- 4. LÓGICA DE AÇÕES SIMPLES (`.uno uno` e `.uno comer`) ---

        if (acao === 'uno') {
            if (mao.length === 1 && !estado.chamadasUno.has(jogadorId)) {
                estado.chamadasUno.add(jogadorId);
                return message.channel.send(`📢 **UNO!** ${message.author.tag} só tem uma carta!`);
            }
            // Penalidade por chamar UNO errado (mais de 1 carta ou já chamou)
            if (mao.length > 1 || estado.chamadasUno.has(jogadorId)) {
                const cartasPenalidade = estado.baralho.splice(0, 1);
                mao.push(...cartasPenalidade);
                await enviarStatusTurno(client, estado, `🚨 Penalidade! Você chamou UNO incorretamente. +1 carta. Agora você tem ${mao.length} cartas.`);
                return message.reply(`Você chamou UNO incorretamente e foi penalizado com +1 carta.`);
            }
            return message.reply(`Você não pode chamar UNO agora.`);
        }
        
        if (acao === 'comer') {
            // Se houver punição pendente (+2, +4), ele deve comer tudo.
            const cartasComidas = estado.cartasAComer > 0 ? estado.cartasAComer : 1;
            
            // Pega as cartas do baralho
            const novasCartas = estado.baralho.splice(0, cartasComidas);
            mao.push(...novasCartas);
            estado.cartasAComer = 0; // Zera a punição
            
            proximoJogador(estado);

            message.channel.send(`**${jogadorNome} comeu ${novasCartas.length} cartas** e perdeu a vez.`);
            await enviarStatusTurno(client, estado, `Você comeu ${novasCartas.length} cartas e agora tem ${mao.length} cartas.`);
            return;
        }

        // --- 5. TENTA JOGAR A CARTA (Simples ou Dupla) ---
        
        // Remove a ação (que não é "iniciar" ou "parar") do array de argumentos
        const argsJogada = args.slice(0); 
        
        // Retorna um array de objetos {indice, carta} ou null se inválido
        const cartasJogadas = parseJogada(mao, argsJogada); 

        if (!cartasJogadas) {
            return message.reply(`Comando ou formato de carta inválido. Tente: \`.uno 9 azul\` ou \`.uno 9 azul 9 azul\`.`);
        }
        
        const carta1 = cartasJogadas[0].carta;
        
        // Validação da Jogada (deve ser baseada na primeira carta para regras de cor/valor)
        const jogadaValida = carta1.cor === 'Coringa' || carta1.cor === estado.ultimaCor || carta1.valor === ultimaCarta.valor;
        
        if (!jogadaValida) {
             return message.reply(`A carta ${carta1.valor} ${carta1.cor} não pode ser jogada sobre ${ultimaCarta.valor} ${ultimaCarta.cor}.`);
        }
        
        if (estado.cartasAComer > 0 && (carta1.valor !== '+4' && carta1.valor !== '+2')) {
            return message.reply(`Você deve jogar um +2 ou +4 para empilhar, ou usar \`${PREFIXO_COMANDO}uno comer\`.`);
        }

        // --- 6. EXECUÇÃO DA JOGADA ---
        
        // Remove as cartas da mão (do maior índice para o menor para evitar erro)
        const indicesARemover = cartasJogadas.map(c => c.indice).sort((a, b) => b - a);
        let cartasRemovidas = [];
        for (const indice of indicesARemover) {
            cartasRemovidas.push(mao.splice(indice, 1)[0]);
        }
        estado.pilhaDescarte.push(...cartasRemovidas.reverse()); // Adiciona à pilha
        
        estado.ultimaCor = carta1.cor !== 'Coringa' ? carta1.cor : estado.ultimaCor;

        let mensagemTurno = `${jogadorNome} jogou ${cartasRemovidas.length} carta(s): ${cartasRemovidas.map(c => `${c.emoji} ${c.valor} ${c.cor}`).join(' e ')}.`;

        // Efeitos Especiais (Aplica o efeito da ÚLTIMA carta jogada, se dupla, é a mesma carta)
        if (carta1.valor === 'Reverso') {
            estado.direcao *= -1; 
            mensagemTurno += '\n🔄 Direção invertida!';
        }
        else if (carta1.valor === 'Bloqueio') {
            proximoJogador(estado); 
            mensagemTurno += '\n🚫 Próximo jogador bloqueado!';
        }
        else if (carta1.valor === '+2') {
            estado.cartasAComer += (2 * cartasRemovidas.length); // Multiplica por 2 se jogou duas cartas +2
            mensagemTurno += `\n${EMOJI_PUNICAO} O próximo jogador deve comer ${estado.cartasAComer} cartas!`;
        }
        
        // Lógica de Coringas (TrocaMaos, +4, etc...)
        if (carta1.cor === 'Coringa') {
            if (carta1.valor === '+4') { estado.cartasAComer += 4; }
            
            estado.aguardandoAcaoCoringa = carta1.valor;
            // ... (Apresenta o prompt de escolha de cor ou alvo (TrocaMaos), como no passo anterior)
            return message.reply("Você jogou um Coringa. Por favor, escolha a cor ou o alvo em uma nova mensagem: `.uno [cor/alvo]`");
        }

        // --- 7. Verifica Vitória e Penalidade de UNO ---
        if (mao.length === 0) {
            await encerrarJogo(client, estado, jogadorId);
            return message.channel.send(`🎉 **${jogadorNome} ganhou!**`);
        }
        
        // Penalidade por não chamar UNO (regra de 1 carta)
        if (mao.length === 1 && !estado.chamadasUno.has(jogadorId)) {
             const cartasAdicionais = estado.baralho.splice(0, 1); 
             mao.push(...cartasAdicionais);
             mensagemTurno += `\n🚨 Punição: +1 carta por não chamar UNO. Agora você tem ${mao.length} cartas.`;
        } else if (mao.length > 1 && estado.chamadasUno.has(jogadorId)) {
             // Limpa o UNO se ele tinha 1 carta, chamou, e agora jogou uma dupla (tem mais de 1)
             estado.chamadasUno.delete(jogadorId);
        }
        
        // --- 8. Avança o Turno e Notifica ---
        proximoJogador(estado);
        message.channel.send(mensagemTurno);
        await enviarStatusTurno(client, estado, `A jogada foi concluída.`); 
    }
};
