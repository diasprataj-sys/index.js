const { EmbedBuilder } = require('discord.js');
const config = require('../../../config.json');

// IMPORTAÇÃO CORRIGIDA: Importa as funções proximoTurno e perguntaFinal do quest.js
const { proximoTurno, perguntaFinal } = require('./quest'); 

// --- Configurações (Mantidas para referência, mas o quest.js é a fonte principal) ---
const POINTS = {
    'facil': 2,
    'medio': 5,
    'dificil': 7
};
const WINNING_SCORE = 150;


// Função para normalizar a resposta
const normalize = (text) => {
    if (!text) return '';
    return text.toLowerCase().normalize("NFD").replace(/[\u0300-\u036f]/g, "").trim().replace(/\s+/g, ' '); 
};

/**
 * Encerra o jogo e declara o vencedor.
 */
const anunciarVitoria = async (message, gameState, gameStates, vencedor, pontuacaoFinal) => {
    gameState.jogoAtivo = false; // Desativa o jogo
    delete gameStates[message.guild.id]; // Remove o estado

    const embedVitoria = new EmbedBuilder()
        .setColor(config.colors.gold)
        .setTitle('🎉 Jogo Encerrado! Vitória!')
        .setDescription(`🏆 **${vencedor.username}** venceu o Quest com **${pontuacaoFinal}** pontos!`)
        .setFooter({ text: 'Parabéns ao vencedor!' });

    await message.channel.send({ content: `<@${vencedor.id}>`, embeds: [embedVitoria] });
};


// --- Comando Principal de Resposta ---
module.exports = {
    name: "q",
    description: "Responde à pergunta ativa no jogo Quest.",
    async execute(message, args, conversas, client, gameStates) {
        const guildId = message.guild.id;
        const gameState = gameStates[guildId];
        const jogadorId = message.author.id;
        
        // 1. Verifica se há um jogo ativo e se a pergunta ativa existe
        if (!gameState || !gameState.jogoAtivo) {
            return message.reply("❌ Não há um jogo Quest ativo neste servidor. Use `.quest iniciar @membros` para começar um novo!");
        }
        
        const perguntaAtiva = gameState.currentQuestion;
        if (!perguntaAtiva) {
            return message.reply("Aguarde. O jogador da vez deve escolher a categoria primeiro.");
        }
        
        // Determina quem é o jogador que deve responder
        const jogadorDaVez = gameState.players[gameState.turnoIndex];
        const isTurnoFinal = gameState.candidatosFinal.length > 0;
        
        // 2. Verifica se quem está respondendo é o jogador certo
        if (isTurnoFinal) {
            // Na pergunta final, apenas o primeiro candidato na lista (o de maior pontuação) pode responder
             if (jogadorId !== gameState.candidatosFinal[0]?.id) {
                return message.reply(`❌ Esta é a Pergunta Final e a tentativa é exclusiva de ${gameState.candidatosFinal[0]?.username}.`);
            }
        } else if (jogadorId !== jogadorDaVez.id) {
             return message.reply(`❌ Calma lá! É a vez de ${jogadorDaVez.username} responder!`);
        }

        // 3. Extrai e normaliza a resposta do usuário
        const respostaUsuario = normalize(args.join(" "));
        
        if (!respostaUsuario) {
             return message.reply("Você precisa digitar uma resposta! Exemplo: `.q sua resposta aqui`");
        }

        // 4. Normaliza as respostas corretas e verifica
        const respostasCorretas = perguntaAtiva.resposta.map(normalize);
        const acertou = respostasCorretas.includes(respostaUsuario);
        
        const pontosGanhos = POINTS[perguntaAtiva.dificuldade] || 0;
        
        // 5. Processa o resultado
        const embedResultado = new EmbedBuilder().setTitle('🎯 Resultado da Resposta');

        if (acertou) {
            gameState.placar[jogadorId] += pontosGanhos;
            const pontuacaoAtual = gameState.placar[jogadorId];
            
            embedResultado
                .setColor(config.colors.green)
                .setDescription(`✅ **CORRETO!** ${message.author.username} acertou a pergunta e ganhou **${pontosGanhos} pontos**!`);
                
            await message.channel.send({ embeds: [embedResultado] });

            // Zera a pergunta ativa para evitar respostas repetidas
            gameState.currentQuestion = null;

            // Lógica de Fim de Jogo
            if (isTurnoFinal) {
                // Se acertou a Pergunta Final, VENCEU.
                return anunciarVitoria(message, gameState, gameStates, message.author, pontuacaoAtual);
            } else if (pontuacaoAtual >= WINNING_SCORE) {
                // Se atingiu o score de vitória no turno normal, VAI para a Pergunta Final
                // Re-avalia os candidatos (apenas por segurança)
                gameState.candidatosFinal = gameState.players.filter(p => gameState.placar[p.id] >= (WINNING_SCORE - POINTS['dificil']));
                
                // 🔑 CORREÇÃO AQUI: Chamada correta com guildId
                return perguntaFinal(message, gameState, gameStates, guildId); 
            } else {
                // Se acertou, passa para o próximo turno normal
                
                // 🔑 CORREÇÃO AQUI: Chamada correta com guildId
                return proximoTurno(message, gameState, gameStates, guildId);
            }

        } else {
            // Errou a pergunta
            embedResultado
                .setColor(config.colors.red)
                .setDescription(`❌ **ERRADO!** ${message.author.username} errou a resposta.`);
                
            await message.channel.send({ embeds: [embedResultado] });
            
            // Revela a resposta correta
            const respostaFormatada = perguntaAtiva.resposta.join(' ou ');
            await message.channel.send(`A resposta correta era: **${respostaFormatada.toUpperCase()}**.`);
            
            // Zera a pergunta ativa
            gameState.currentQuestion = null;
            
            // Lógica de erro no turno final vs. normal
            if (isTurnoFinal) {
                // 🔑 CORREÇÃO AQUI: Não encerra o jogo, apenas chama o próximo turno
                await message.channel.send(`A rodada final terminou. Como ${message.author.username} errou, o jogo volta ao fluxo normal. O próximo jogador fará sua jogada, e a Pergunta Final será tentada novamente quando a rodada retornar ao líder.`);

                // 🔑 CORREÇÃO AQUI: Chamada correta com guildId
                return proximoTurno(message, gameState, gameStates, guildId);
            } else {
                // Se errou no turno normal, passa para o próximo jogador
                
                // 🔑 CORREÇÃO AQUI: Chamada correta com guildId
                return proximoTurno(message, gameState, gameStates, guildId);
            }
        }
    }
};
