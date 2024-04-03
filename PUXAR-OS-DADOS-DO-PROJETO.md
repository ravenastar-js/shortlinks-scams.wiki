---
### COMO PUXAR OS DADOS DO PROJETO ( NODE.JS / JAVASCRIPT )
<a href="https://www.npmjs.com/package/axios" target="_blank"><img src="https://img.shields.io/badge/-axios-c40404?style=flat-square&labelColor=c40404&logo=npm&logoColor=white&link=https://www.npmjs.com/package/axios" height="25"/></a>
```javascript
const axios = require("axios")
const url = `https://raw.githubusercontent.com/ravenastar-js/shortlinks-scams/main/scams/shortlinks.json`

const fetchData = async () => {
    const response = await axios.get(url);
    return response.data;
};

fetchData()
```

<a href="https://www.npmjs.com/package/ravenastar" target="_blank"><img src="https://img.shields.io/badge/-ravenastar-c40404?style=flat-square&labelColor=c40404&logo=npm&logoColor=white&link=https://www.npmjs.com/package/ravenastar" height="25" /></a>

```javascript
const blocklist = require('ravenastar')
console.log(blocklist.all) 
```
> [!IMPORTANT]  
> Ao usar `ravenastar` sempre que houver atualizações, terá que atualizar para versão mais recente para conseguir usar a base de dados atualizada.