## ![icon](https://cdn.discordapp.com/emojis/1199841389400293457.png?size=16&quality=lossless) Muitos golpistas no Discord usam hiperlinks ( `[texto](link)` ) para enganar usuários, o Regex abaixo tem o objetivo de bloquear hiperlinks,  basta usar no AutoMod do Discord... 

### ![icon](https://cdn.discordapp.com/emojis/1199841947980939324.png?size=16&quality=lossless)  REGEX PARA BLOQUEAR HIPERLINKS
> usar no AutoMod do Discord
```
\[([^\]]+)\]\((https?:\/\/[^\)]+)\)
```
![icon](https://cdn.discordapp.com/emojis/1199841389400293457.png?size=16&quality=lossless) **Esta expressão regular faz o seguinte:**

- `\[([^\]]+)\]`: Captura qualquer texto dentro dos colchetes `[]`, desde que haja pelo menos um caractere.
  - `\[`: Literalmente corresponde ao caractere `[`.
  - `([^\]]+)`: Grupo de captura que corresponde a qualquer caractere exceto `]` (colchete direito), um ou mais caracteres.
  - `\]`: Literalmente corresponde ao caractere `]`.

- `\((https?:\/\/[^\)]+)\)`: Captura qualquer texto dentro dos parênteses `()`, desde que seja um link começando com "http://" ou "https://".
  - `\(`: Literalmente corresponde ao caractere `(`.
  - `(https?:\/\/[^\)]+)`: Grupo de captura que corresponde a qualquer texto que comece com "http://" ou "https://". O `s?` indica que o "s" é opcional para cobrir ambos os casos (http e https). O restante do grupo de captura corresponde a qualquer caractere exceto `)` (parêntese direito), um ou mais caracteres.
  - `\)`: Literalmente corresponde ao caractere `)`.

![icon](https://cdn.discordapp.com/emojis/1225320407654203505.png?size=16&quality=lossless) Com este regex, a string `[texto](link)` será capturada, mas `[texto](texto)` ou `[]()` não será.

https://support.discord.com/hc/en-us/articles/10069840290711-Filter-Messages-Using-Regular-Expressions-Regex