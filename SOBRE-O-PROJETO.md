> [!CAUTION]
> NÃO ACESSAR LINKS ENCURTADOS DESSE PROJETO SEM UMA VERIFICAÇÃO PRÉVIA OU SEM CONHECIMENTO.

> [!WARNING]  
> OS LINKS SÃO ANALISADOS E ADICIONAMOS MANUALMENTE NESSE PROJETO EVITANDO FALSO POSITIVO, TODOS OS LINKS LISTADOS EM [**SHORTLINKS_SCAMS**](/ravenastar-js/shortlinks-scams/tree/main/scams/shortlinks.json) FORAM ENVIADOS POR GOLPISTAS EM SERVIDORES DE DISCORD.

> [!NOTE]
> REGISTRAREMOS NESSE PROJETO LINKS ENCURTADOS COMUMENTE ENVIADOS POR GOLPISTA NO DISCORD, VEJA O EXEMPLO DA IMAGEM ABAIXO:

<img src="https://i.imgur.com/8KHcjBx.png" width="950">

> [!IMPORTANT] 
> **️NÃO PRETENDEMOS REMOVER OS LINKS ENCURTADOS, MESMO QUE ELES NÃO DIRECIONEM MAIS PARA UM(A) IP/PÁGINA DA WEB VÁLIDA, POIS SÃO E AINDA FORAM CRIADOS PARA PHISHING/SCAM. SE O LINK ENCURTADO NÃO É MAIS REDIRECIONADO PARA UMA PÁGINA MALICIOSA, FAVOR INFORMAR PARA A EQUIPE DO PROJETO NO [**SERVIDOR DE SUPORTE**](https://discord.gg/PGmfDBSXC7).**

> [!TIP]
> EVIDÊNCIAS DE QUE OS LINKS ENCURTADOS TEM/TINHA RELAÇÃO COM PÁGINAS MALICIOSAS SERÁ REGISTRADA NA OPÇÃO REPORT DE [**SHORTLINKS_SCAMS**](/ravenastar-js/shortlinks-scams/tree/main/scams/shortlinks.json) DESSE PROJETO A FIM DE UMA POSSÍVEL ANÁLISE/INVESTIGAÇÃO NA VERACIDADE DAS INFORMAÇÕES.

# SUMÁRIO

### `shortlinks_scams`
- Links encurtados usados em ataques de phishing/scam no Discord, acompanhados de evidências e descrição.

### `regex_block_domain_shortlinks`
- Lista de domínios de encurtadores de links populares utilizados por golpistas para burlar os sistemas de detecção do Discord.
- Inclui tanto serviços com boa reputação (de empresas conhecidas) quanto serviços de origem desconhecida.

> **Observação:** Golpistas frequentemente abusam de encurtadores de links de empresas conhecidas e com boa reputação para aplicar golpes.

### `regex_block_hyperlink`
- Bloqueia o formato Markdown `[texto](link)` utilizado por golpistas para enganar usuários.
- Para implementação no AutoMod do Discord, consulte o guia na WIKI:  
  [BLOCK HIPERLINKS](https://github.com/ravenastar-js/shortlinks-scams/wiki/BLOCK-HIPERLINKS)

### `keywords_scams`
- Compilação de palavras-chave encontradas em mensagens de spam associadas a golpes no Discord.