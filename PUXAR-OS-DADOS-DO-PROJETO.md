---
### Como puxar os dados do projeto ( node.js / javascript ):
```javascript
const axios = require("axios")
let url = `https://raw.githubusercontent.com/ravenastar-js/shortlinks-scams/main/scams/shortlinks.json`

const fetchData = async () => {
    const response = await axios.get(url);
    return response.data;
};

fetchData()
```
<a href="https://www.npmjs.com/package/axios" target="_blank"><img src="https://img.shields.io/badge/-axios-c40404?style=flat-square&labelColor=c40404&logo=npm&logoColor=white&link=https://www.npmjs.com/package/axios"/></a>