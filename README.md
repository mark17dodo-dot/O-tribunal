# O Tribunal
Jogo fictício de julgamento, com até 12 jurados e um organizador. Não usa banco de dados nem dependências externas.

## Publicar
1. Crie um repositório no GitHub e envie os arquivos extraídos deste ZIP (package.json e server.js na raiz).
2. No Render, escolha New > Web Service, conecte o repositório e selecione Node.
3. Build Command: npm install. Start Command: npm start. Escolha o plano disponível e publique.
4. Abra o endereço fornecido pelo Render. O organizador cria uma sala; jurados abrem o mesmo endereço e digitam o código.

## Teste local
Com Node 20 ou superior: npm start. Abra http://localhost:3000 em janelas separadas (ou navegadores diferentes).

## Regras e limites
Organizador avança as etapas; jurados marcam notas privadas e votam. A votação termina automaticamente quando todos votam, ou manualmente pelo organizador. Maioria simples dos votos registrados; empate inconclusivo. É uma regra didática, não uma reprodução do processo penal brasileiro. Salas ficam em memória: reiniciar o servidor apaga partidas. Use uma única instância. Hospedagem gratuita pode suspender o serviço. Sessão permanece na mesma aba após recarregar; não há recuperação em outro dispositivo. Não há publicação automática nem integração com IA: os personagens usam roteiro fixo. Use apelidos, não dados pessoais.

## Versão 2
Seis casos sorteados pelo servidor ao criar a sala. O organizador pode marcar a opção de participar como jurado (conta no limite de 12). O caderno tem pistas e distratores misturados, desbloqueados ao longo do julgamento. Os votos individuais e a solução não são divulgados antes do encerramento. O armazenamento continua em memória; reiniciar o servidor encerra as salas.

## Versão 3
Caderno integral desde a sala de espera, com novos distratores narrativos e retratos vetoriais variados. A lista pode antecipar detalhes das provas; a solução final continua reservada ao veredito.

V4: seis casos de 23 etapas, documentos consultáveis e retratos vetoriais revisados.
