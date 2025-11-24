const { EmbedBuilder } = require('discord.js');
// Importa o arquivo de configuração de cores (ajuste o caminho se necessário)
const config = require('../../../config.json');

// --- CONSTANTES DO JOGO UNO ---
const CORES = ['Azul', 'Verde', 'Vermelho', 'Amarelo'];
const NUMEROS = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9'];
const ESPECIAIS_VALOR = ['+2', 'Bloqueio', 'Reverso'];
const CORINGAS_ESPECIAIS = ['+4', 'MudaCor', 'TrocaMaos'];
const CARTAS_INICIAIS = 7;

// Mapeamento de Emojis para as cores
const EMOJI_CORES = {
    'Azul': '🟦', 'Verde': '🟩', 'Vermelho': '🟥', 'Amarelo': '🟨',
    'Coringa': '🃏'
};
const EMOJI_PUNICAO = '➕';

// --- Funções de Utilidade ---

const criarBaralho = () => {
    let baralho = [];
    
    for (const cor of CORES) {
        baralho.push({ cor, valor: '0', emoji: EMOJI_CORES[cor] });
        for (let i = 0; i < 2; i++) {
            for (const num of NUMEROS.slice(1)) {
                baralho.push({ cor, valor: num, emoji: EMOJI_CORES[cor] });
            }
            for (const especial of ESPECIAIS_VALOR) {
                baralho.push({ cor, valor: especial, emoji: EMOJI_CORES[cor] });
            }
        }
    }
    for (let i = 0; i < 4; i++) {
        baralho.push({ cor: 'Coringa', valor: '+4', emoji: EMOJI_CORES['Coringa'] });
        baralho.push({ cor: 'Coringa', valor: 'MudaCor', emoji: EMOJI_CORES['Coringa'] });
        baralho.push({ cor: 'Coringa', valor: 'TrocaMaos', emoji: EMOJI_CORES['Coringa'] });
    }
    return baralho;
};

const embaralhar = (array) => {
    for (let i = array.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [array[i], array[j]] = [array[j], array[i]];
    }
};

const encontrarCarta = (mao, jogada) => {
    const partes = jogada.trim().toLowerCase().split(' ');
    
    const valorCoringa = CORINGAS_ESPECIAIS.map(v => v.toLowerCase()).find(v => v === partes[0]);

    // Tenta encontrar Coringa
    if (valorCoringa) {
        const valorOriginal = CORINGAS_ESPECIAIS.find(v => v.toLowerCase() === valorCoringa);
        return mao.findIndex(c => c.valor === valorOriginal);
    }

    // Caso normal (Ex: 9 Azul)
    if (partes.length === 2) {
        const valor = partes[0];
        const cor = partes[1].charAt(0).toUpperCase() + partes[1].slice(1).toLowerCase();
        
        return mao.findIndex(c => 
            c.valor.toLowerCase() === valor && 
            c.cor.toLowerCase() === cor.toLowerCase()
        );
    }
    return -1;
};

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

const enviarStatusTurno = async (client, estado, mensagemAdicional = null) => {
    const guild = await client.guilds.fetch(estado.guildId);
    const jogadorAtual = await client.users.fetch(estado.jogadorAtual);
    const ultimaCarta = estado.pilhaDescarte[estado.pilhaDescarte.length - 1];
    const maoAtual = estado.maos.get(estado.jogadorAtual);
    
    const representacaoMao = maoAtual.map((c, i) => `${i + 1}: ${c.emoji} ${c.valor} - ${c.cor}`).join('\n');
    
    const embedTurno = new EmbedBuilder()
        .setTitle(`🃏 É o Seu Turno no Servidor: ${guild.name}`)
        .setDescription(mensagemAdicional || 'Qual carta você deseja jogar? Responda **apenas** com o número e cor (ex: `9 azul`) ou o valor do coringa (ex: `+4`).')
        .addFields(
            { name: 'Última Carta Jogada', value: `${ultimaCarta.emoji} ${ultimaCarta.valor} - ${ultimaCarta.cor}`, inline: true },
            { name: 'Cor Atual', value: estado.ultimaCor ? `${EMOJI_CORES[estado.ultimaCor]} ${estado.ultimaCor}` : 'Nenhuma (Coringa)', inline: true },
            { name: 'Cartas a Comprar', value: estado.cartasAComer > 0 ? `**${estado.cartasAComer}** ${EMOJI_PUNICAO}` : 'Nenhuma', inline: true },
            { name: `Sua Mão (${maoAtual.length} cartas)`, value: representacaoMao }
        )
        .setColor(config.colors.yellow);

    try {
        await jogadorAtual.send({ embeds: [embedTurno] });
    } catch (e) {
        console.error("Não foi possível enviar DM para o jogador atual:", jogadorAtual.tag);
    }
};

const encerrarJogo = async (client, estado, vencedorId) => {
    const guild = await client.guilds.fetch(estado.guildId);
    const canal = await client.channels.fetch(estado.channelId);

    // 1. Calcular Ranking (Pontuação: menor número de cartas = melhor)
    let ranking = [];
    for (const id of estado.jogadores) {
        const mao = estado.maos.get(id);
        const pontos = calcularPontos(mao);
        const nome = estado.jogadoresMap.get(id);
        ranking.push({ id, nome, cartas: mao.length, pontos });
    }
    
    // Classifica pelo número de cartas (crescente, 0 cartas é o primeiro)
    ranking.sort((a, b) => a.cartas - b.cartas);
    
    // 2. Criação do Embed de Ranking
    const rankingText = ranking.map((p, index) => {
        let emoji = '';
        if (index === 0) emoji = '🥇 Vencedor';
        else if (index === 1) emoji = '🥈 2º Lugar';
        else if (index === 2) emoji = '🥉 3º Lugar';
        else emoji = '💀';

        return `${emoji} **${p.nome}** - ${p.cartas} cartas restantes (${p.pontos} pts)`;
    }).join('\n');

    const rankingEmbed = new EmbedBuilder()
        .setTitle('🏆 FIM DE JOGO: Ranking UNO!')
        .setDescription(rankingText)
        .setFooter({ text: 'O jogo foi encerrado.' })
        .setColor(config.colors.gold);

    if (canal) {
        await canal.send({ embeds: [rankingEmbed] });
    }

    // 3. Limpa o estado
    delete gameStates[estado.guildId];
    // Limpa conversas (removendo os DMs mapeados)
    for (const dmId in conversas) {
        if (conversas[dmId] === estado.guildId) {
            delete conversas[dmId];
        }
    }
};


// --- O COMANDO UNO (INIT & CORE) ---
module.exports = {
    name: 'uno',
    description: 'Inicia e gerencia um jogo de Uno.',
    aliases: ['u'],
    
    async execute(message, args, conversas, client, gameStates) {
        if (args[0] !== 'iniciar') return;
        
        const jogadores = message.mentions.members.filter(m => !m.user.bot);
        const jogadoresArray = [message.member, ...jogadores.values()];
        const minJogadores = 2;
        const maxJogadores = 8;
        const guildId = message.guild.id;

        if (jogadoresArray.length < minJogadores || jogadoresArray.length > maxJogadores) {
            return message.reply(`O Uno requer entre ${minJogadores} e ${maxJogadores} jogadores. Marque os participantes!`);
        }
        
        if (gameStates[guildId] && gameStates[guildId].ativo) {
            return message.reply('Já existe um jogo de Uno ativo neste servidor!');
        }

        let baralho = criarBaralho();
        embaralhar(baralho);
        
        let maos = new Map();
        let jogadoresMap = new Map();
        let jogadoresIds = jogadoresArray.map(m => m.id);

        for (const membro of jogadoresArray) {
            const maoInicial = baralho.splice(0, CARTAS_INICIAIS);
            maos.set(membro.id, maoInicial);
            jogadoresMap.set(membro.id, membro.user.tag);
        }

        let primeiraCarta;
        let indiceCarta = baralho.findIndex(c => c.cor !== 'Coringa');
        
        if (indiceCarta === -1) { 
            baralho = criarBaralho(); embaralhar(baralho);
            indiceCarta = baralho.findIndex(c => c.cor !== 'Coringa');
        }

        primeiraCarta = baralho.splice(indiceCarta, 1)[0];
        
        embaralhar(jogadoresIds);
        const jogadorInicial = jogadoresIds[0];


        const novoEstado = {
            ativo: true,
            jogadores: jogadoresIds,
            maos: maos,
            pilhaDescarte: [primeiraCarta],
            jogadorAtual: jogadorInicial,
            direcao: 1, 
            indexAtual: 0,
            cartasAComer: 0, 
            chamadasUno: new Set(), 
            ultimaCor: primeiraCarta.cor, 
            guildId: guildId,
            channelId: message.channel.id, // ID do canal para anúncios públicos
            baralho: baralho,
            jogadoresMap: jogadoresMap,
            aguardandoAcaoCoringa: null // Novo estado para Coringa/TrocaMãos
        };
        gameStates[guildId] = novoEstado;

        let listaJogadores = [];

        for (const membro of jogadoresArray) {
            const mao = maos.get(membro.id);
            // Mostra apenas 10 cartas no máximo para evitar spam visual longo
            const representacaoMao = mao.slice(0, 10).map((c, i) => `${i + 1}: ${c.emoji} ${c.valor} - ${c.cor}`).join('\n') 
                                     + (mao.length > 10 ? `\n... e mais ${mao.length - 10} cartas.` : '');
            
            try {
                const canalDM = await membro.send({
                    embeds: [
                        new EmbedBuilder()
                            .setTitle(`🃏 Suas ${mao.length} Cartas UNO no Servidor: ${message.guild.name}`)
                            .setDescription(`Seu jogo é no canal: **<#${message.channel.id}>**\n\n**Suas Cartas:**\n${representacaoMao}`)
                            .setColor(config.colors.blueviolet)
                    ]
                });
                
                conversas[canalDM.id] = guildId; 
                listaJogadores.push(`• ${membro.user.tag} (${mao.length} cartas)`);

            } catch (error) {
                console.error(`Erro ao enviar DM para ${membro.user.tag}:`, error);
                message.channel.send(`❌ Não consegui enviar as cartas para ${membro.user.tag}. O jogo foi abortado.`);
                delete gameStates[guildId];
                return; 
            }
        }
        
        const inicioEmbed = new EmbedBuilder()
            .setTitle('🔥 Jogo de UNO Iniciado!')
            .setDescription(`**Primeira Carta:** ${primeiraCarta.emoji} ${primeiraCarta.valor} - ${primeiraCarta.cor}\n**Começa:** <@${jogadorInicial}>`)
            .addFields(
                { name: 'Jogadores', value: listaJogadores.join('\n'), inline: true },
                { name: 'Regra de Resposta (DM)', value: 'Responda o bot no privado APENAS com a carta (ex: `9 azul`) ou ação (`comer`, `passar`).', inline: false }
            )
            .setColor(config.colors.green);

        message.channel.send({ embeds: [inicioEmbed] });

        await enviarStatusTurno(client, novoEstado);
    },
    
    // --- FUNÇÃO HANDLE DM (O MANIPULADOR DE JOGO) ---
    async handleDM(message, gameStates, conversas, client) {
        // Usamos require interno para garantir que o config esteja disponível
        const config = require('../../../config.json');
        
        const jogadorId = message.author.id;
        const canalDMId = message.channel.id;
        const guildId = conversas[canalDMId];
        const estado = gameStates[guildId];

        const ultimaCarta = estado.pilhaDescarte[estado.pilhaDescarte.length - 1];
        const jogadorNome = message.author.tag;
        const mao = estado.maos.get(jogadorId);

        // 1. Verificação de Turno
        if (jogadorId !== estado.jogadorAtual) {
            return message.reply('Aguarde, não é o seu turno!');
        }

        const jogada = message.content.trim().toLowerCase();

        // --- 2. Lógica de Ação Coringa Pendente (Prioridade) ---
        if (estado.aguardandoAcaoCoringa) {
            
            const corEscolhida = CORES.map(c => c.toLowerCase()).find(c => c === jogada);
            
            if (corEscolhida) {
                
                // Finaliza a escolha de cor
                estado.ultimaCor = corEscolhida.charAt(0).toUpperCase() + corEscolhida.slice(1);
                const cartaCoringa = estado.aguardandoAcaoCoringa;
                estado.aguardandoAcaoCoringa = null; 
                
                let mensagemNotificacao = `${message.author.tag} escolheu a cor ${EMOJI_CORES[estado.ultimaCor]} ${estado.ultimaCor}.`;
                
                proximoJogador(estado);
                message.reply(`Cor definida para ${estado.ultimaCor}. Turno avançado.`);
                await enviarStatusTurno(client, estado, mensagemNotificacao);
                return;

            } else if (estado.aguardandoAcaoCoringa === 'TrocaMaos') {
                // Lógica para Troca de Mãos com alvo:
                const alvoUser = message.mentions.users.first();
                const guild = await client.guilds.fetch(guildId);
                const alvo = alvoUser ? guild.members.cache.get(alvoUser.id) : null;
                
                if (alvo && alvo.id !== jogadorId && estado.jogadores.includes(alvo.id)) {
                    // LÓGICA CRÍTICA DE TROCA
                    const maoAtual = estado.maos.get(jogadorId);
                    const maoAlvo = estado.maos.get(alvo.id);
                    
                    estado.maos.set(jogadorId, maoAlvo);
                    estado.maos.set(alvo.id, maoAtual);
                    estado.aguardandoAcaoCoringa = null; 
                    
                    estado.ultimaCor = 'Coringa'; // Deve ser corrigido para a cor escolhida na próxima etapa

                    // Notifica os jogadores
                    message.reply(`Você trocou as ${maoAlvo.length} cartas com ${alvo.user.tag}! Nova mão será enviada no próximo DM.`);
                    await alvo.user.send(`🚨 ${message.author.tag} jogou **Troca de Mãos** e trocou as cartas com você! Sua nova mão será enviada.`);

                    // Avança o turno e notifica
                    proximoJogador(estado);
                    await enviarStatusTurno(client, estado, `${message.author.tag} trocou as mãos com ${alvo.user.tag} e avançou o turno!`);
                    return;
                }
            }

            return message.reply('Resposta inválida. Responda APENAS com uma cor (Azul, Vermelho, etc.) ou o nome de um jogador (@usuário) se for "TrocaMaos".');
        }

        // --- 3. Lógica de Ação UNO no chat do DM ---
        if (jogada === 'uno') {
            const canal = await client.channels.fetch(estado.channelId);
            if (mao.length === 2 && !estado.chamadasUno.has(jogadorId)) {
                 estado.chamadasUno.add(jogadorId);
                 if (canal) canal.send(`📢 **UNO!** ${message.author.tag} está com apenas uma carta!`);
                 return message.reply("Você chamou UNO!");
            }
            return message.reply(`Você não pode chamar UNO agora (Mão: ${mao.length}).`);
        }

        // --- 4. Lógica de "Comer Carta" ---
        if (jogada === 'comer') {
            
            if (estado.cartasAComer > 0) {
                 const cartasComidas = estado.baralho.splice(0, estado.cartasAComer);
                 mao.push(...cartasComidas);
                 const numCartas = cartasComidas.length;
                 estado.cartasAComer = 0; 
                 proximoJogador(estado);

                 message.reply(`Você comeu ${numCartas} cartas ${EMOJI_PUNICAO} e agora tem ${mao.length} cartas. Você perdeu a vez.`);
                 await enviarStatusTurno(client, estado, `${jogadorNome} comeu ${numCartas} cartas e perdeu a vez.`);
                 return;
                 
            } else {
                 const novaCarta = estado.baralho.splice(0, 1);
                 mao.push(...novaCarta);
                 const cartaComida = novaCarta[0];
                 const jogadaComidaValida = cartaComida.cor === 'Coringa' || cartaComida.cor === estado.ultimaCor || cartaComida.valor === ultimaCarta.valor;
                 
                 if (jogadaComidaValida) {
                     await enviarStatusTurno(client, estado, `Você comeu ${cartaComida.emoji} ${cartaComida.valor} e PODE jogá-la! Digite a jogada ou digite \`passar\`.`);
                 } else {
                     proximoJogador(estado);
                     message.reply(`Você comeu ${cartaComida.emoji} ${cartaComida.valor} e não pode jogá-la. Você perdeu a vez.`);
                     await enviarStatusTurno(client, estado, `${jogadorNome} comeu 1 carta e perdeu a vez.`);
                 }
                 return;
            }
        }
        
        // 5. Tenta passar (se comeu uma carta que podia jogar)
        if (jogada === 'passar' && estado.cartasAComer === 0) {
            proximoJogador(estado);
            message.reply(`Você optou por passar. Agora é a vez do próximo jogador.`);
            await enviarStatusTurno(client, estado, `${jogadorNome} passou a vez.`);
            return;
        }

        // --- 6. Tenta encontrar e validar a carta jogada ---
        const indiceJogada = encontrarCarta(mao, jogada);
        
        if (indiceJogada === -1) {
            return message.reply('Carta inválida ou formato incorreto. Tente novamente, ex: `9 azul`, `+4`, ou digite `comer`.');
        }

        const cartaJogada = mao[indiceJogada];
        
        if (estado.cartasAComer > 0 && (cartaJogada.valor !== '+4' && cartaJogada.valor !== '+2')) {
            return message.reply(`Você deve jogar um +2 ou +4 para empilhar, ou digitar 'comer' para receber as ${estado.cartasAComer} cartas pendentes.`);
        }
        
        const jogadaValida = cartaJogada.cor === 'Coringa' || cartaJogada.cor === estado.ultimaCor || cartaJogada.valor === ultimaCarta.valor;
        
        if (!jogadaValida) {
            return message.reply(`A carta ${cartaJogada.valor} ${cartaJogada.cor} não pode ser jogada sobre ${ultimaCarta.valor} ${ultimaCarta.cor}. Tente novamente.`);
        }

        // --- 7. Execução e Efeitos da Jogada ---
        mao.splice(indiceJogada, 1); 
        estado.pilhaDescarte.push(cartaJogada); 
        estado.ultimaCor = cartaJogada.cor !== 'Coringa' ? cartaJogada.cor : estado.ultimaCor;

        let mensagemTurno = `${jogadorNome} jogou ${cartaJogada.emoji} ${cartaJogada.valor} - ${cartaJogada.cor}.`;
        
        if (cartaJogada.valor === 'Reverso') {
            estado.direcao *= -1; 
            mensagemTurno += '\n🔄 A direção do jogo foi invertida!';
        }
        
        else if (cartaJogada.valor === 'Bloqueio') {
            proximoJogador(estado); 
            mensagemTurno += '\n🚫 O próximo jogador foi bloqueado!';
        }

        else if (cartaJogada.valor === '+2') {
            estado.cartasAComer += 2;
            mensagemTurno += `\n${EMOJI_PUNICAO} O próximo jogador deve comer ${estado.cartasAComer} cartas (ou jogar um +2)!`;
        }
        
        // Interrompe o fluxo para Coringas que pedem cor/alvo
        if (cartaJogada.cor === 'Coringa') {
            if (cartaJogada.valor === '+4') {
                estado.cartasAComer += 4;
            }
            
            estado.aguardandoAcaoCoringa = cartaJogada.valor;

            if (cartaJogada.valor === 'TrocaMaos') {
                let contagens = [];
                for (const id of estado.jogadores) {
                    if (id !== jogadorId) {
                        const nome = estado.jogadoresMap.get(id);
                        contagens.push(`• **${nome}**: ${estado.maos.get(id).length} cartas`);
                    }
                }

                const mensagemCoringa = `Você jogou **Troca de Mãos**! Escolha o alvo ou a cor.\n\nContagem de Cartas:\n${contagens.join('\n')}\n\nResponda APENAS com o nome de um jogador (@menção) para trocar, ou uma cor (Ex: \`azul\`) para apenas mudar a cor.`;
                return message.reply(mensagemCoringa);
            } else {
                const coresDisponiveis = CORES.map(c => `\`${c.toLowerCase()}\``).join(', ');
                return message.reply(`Você jogou um Coringa! Responda **APENAS** com a cor que deseja: ${coresDisponiveis}.`);
            }
        }
        
        // --- 8. Verifica Vitória e Punição de UNO ---
        if (mao.length === 0) {
            await encerrarJogo(client, estado, jogadorId);
            return message.reply('🎉 Parabéns! Você ganhou! O jogo foi encerrado e o ranking enviado ao servidor!');
        }
        
        if (mao.length === 1 && !estado.chamadasUno.has(jogadorId)) {
             const cartasAdicionais = estado.baralho.splice(0, 1); 
             mao.push(...cartasAdicionais);
             mensagemTurno += `\n🚨 Você esqueceu de chamar UNO! Punição: +1 carta. Agora você tem ${mao.length} cartas.`;
        } else if (mao.length === 2 && estado.chamadasUno.has(jogadorId)) {
             estado.chamadasUno.delete(jogadorId);
        }
        
        // --- 9. Avança o Turno e Notifica ---
        proximoJogador(estado);
        message.reply(`Você jogou ${cartaJogada.emoji} ${cartaJogada.valor} - ${cartaJogada.cor}. Aguarde o seu próximo turno!`);
        
        await enviarStatusTurno(client, estado, mensagemTurno);
    }
};
