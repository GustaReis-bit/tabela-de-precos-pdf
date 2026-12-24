# Tabela de preços: do PDF à planilha

Protótipo em n8n que lê a tabela de preços de um fornecedor em PDF e gera uma planilha com produto, variação e preço. Feito para o case prático de Analista de IA e Automação de Processos.

**Ideia central:** a IA lê, as regras conferem e a pessoa decide.

## Como funciona

1. **Enviar PDF:** um formulário recebe o arquivo.
2. **Extrair texto por página:** o n8n extrai o texto do PDF, sem IA.
3. **IA copia os preços (Gemini):** o modelo lê o PDF inteiro, inclusive páginas escaneadas, e devolve os preços exatamente como estão impressos, em JSON.
4. **Conferir com regras:** um código converte os preços em números, procura cada um no texto da página, marca o que é suspeito e aplica as correções publicadas pelo fornecedor.
5. **Gerar planilha:** cria o arquivo Excel, com as linhas marcadas como Revisar no topo e o resto na ordem do PDF.
6. **Baixar planilha:** devolve o arquivo para quem enviou o PDF.

## Colunas da planilha

Código, Produto, Variação, Preço (R$), Situação, Observação, Medidas (cm), Página e Preço impresso.

| Situação | Significado |
| --- | --- |
| OK | O preço está no texto da página e é coerente com as outras variações |
| Corrigido | O próprio fornecedor publicou uma correção no PDF |
| Sem preço | "Sob consulta" ou traço no lugar do valor |
| Revisar | Fora do padrão, não encontrado, repetido, faltando ou de página escaneada |

## Como executar

1. No n8n, crie um fluxo vazio e importe `fluxo-n8n.json` (menu "..." > Import from file).
2. No nó **IA copia os preços (Gemini)**, escolha uma credencial "Google Gemini(PaLM) Api". A chave é criada no Google AI Studio e não faz parte deste repositório.
3. Clique em **Execute**, envie o PDF no formulário e espere a planilha.

## Resultado com o PDF de exemplo

Em duas execuções em 23/12/2026, com `gemini-3.6-flash`, saíram 104 linhas: 92 OK, 1 Corrigido, 3 Sem preço e 8 Revisar. Nas duas, produto, variação e preço bateram com uma transcrição de referência. A primeira levou 2 min 38 s.

## Limites conhecidos

- Foi testado com um único PDF. Falta testar com tabelas de outros fornecedores.
- Na página escaneada não há texto para comparar, então todas as linhas dela vão para revisão.
- Se a IA trocar dois preços do mesmo produto, a regra das grades de tecido marca um deles. Em produtos sem essa ordem, uma troca pode passar.
- O IPI de 5% e o acréscimo de 8% para tecido do cliente não entram no preço.
- No nível gratuito do Gemini, o Google pode usar os dados enviados para melhorar seus produtos. Com tabelas reais, use o nível pago ou outro modelo aprovado pela empresa.
