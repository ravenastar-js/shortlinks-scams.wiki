## ![icon](https://cdn.discordapp.com/emojis/1199841389400293457.png?size=16&quality=lossless) Muitos golpistas no Discord usam hiperlinks ( `[texto](link)` ) para enganar usuários, o Regex abaixo tem o objetivo de bloquear hiperlinks, basta usar no AutoMod do Discord... 

### ![icon](https://cdn.discordapp.com/emojis/1199841947980939324.png?size=16&quality=lossless) REGEX PARA BLOQUEAR HIPERLINKS
```
\\[([^\\]]+)\\]\\((https?:\\/\\/[^\\)]+)\\)
```

![icon](https://cdn.discordapp.com/emojis/1199841389400293457.png?size=16&quality=lossless) **Esta expressão regular faz o seguinte:**

- `\\[([^\\]]+)\\]`: Captura qualquer texto dentro dos colchetes `[]`, desde que haja pelo menos um caractere.
  - `\\[`: Literalmente corresponde ao caractere `[` (com escape duplo para o AutoMod).
  - `([^\\]]+)`: Grupo de captura que corresponde a qualquer caractere exceto `]` (colchete direito), um ou mais caracteres (com escape).
  - `\\]`: Literalmente corresponde ao caractere `]` (com escape duplo).

- `\\((https?:\\/\\/[^\\)]+)\\)`: Captura qualquer texto dentro dos parênteses `()`, desde que seja um link começando com "http://" ou "https://".
  - `\\(`: Literalmente corresponde ao caractere `(` (com escape duplo).
  - `(https?:\\/\\/[^\\)]+)`: Grupo de captura que corresponde a:
    - `http://` ou `https://` (o `s?` torna o "s" opcional)
    - `\\/\\/` para as barras (com escapes)
    - Qualquer caractere exceto `)` (com escape), um ou mais caracteres
  - `\\)`: Literalmente corresponde ao caractere `)` (com escape duplo).

![icon](https://cdn.discordapp.com/emojis/1225320407654203505.png?size=16&quality=lossless) Com este regex, a string `[texto](link)` será capturada, mas `[texto](texto)` ou `[]()` não será.

https://support.discord.com/hc/en-us/articles/10069840290711-Filter-Messages-Using-Regular-Expressions-Regex