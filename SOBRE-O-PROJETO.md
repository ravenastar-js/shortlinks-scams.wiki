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
- Links encurtados phishing/scam enviados por golpistas no Discord com evidências e o motivio/descrição.

### `regex_block_domain_shortlinks`
- Lista de links encurtados populares que os golpistas usam pra burlar o sistema de detecção de phishing/scam do Discord, contém domínio de links encurtados com boa reputação ( empresas conhecias ) e reputação desconhecia.

> golpistas também usam encurtadores de links de empresas conhecidas com boa reputação para aplicar golpes.

### `regex_block_hyperlink`
- Golpistas no Discord frequentemente utilizam hiperlinks no formato `[texto](link)` para enganar usuários.
- Este regex foi desenvolvido para bloquear esse tipo de formatação de hiperlinks.
- Para implementação no AutoMod do Discord, consulte o exemplo na WIKI:  
  [BLOCK HIPERLINKS](https://github.com/ravenastar-js/shortlinks-scams/wiki/BLOCK-HIPERLINKS)

### `keywords_scams`
- Palavras-chave usadas no spam de mensagens dos golpistas quando vão enviar os golpes.