# Propostas de melhoria de Performance

**[Evidências](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/tree/main/docs/Lighthouse)**

O relatório do Lighouse indicou um intervalo de 93-94 de 100 pontos possíveis, o que demonstra que a aplicação tem uma performance bem aceitável. Ainda assim, identificamos abaixo possíveis ajustes que irão melhorar a performance.

Com base nos resultados de performance obtidos utilizando o plugin lighthouse,
foram separadas algumas sugestões de melhoria para aperfeiçoar a performance:

* Realizar o Minify dos arquivos javascript([Link](https://web.dev/unminified-javascript/?utm_source=lighthouse&utm_medium=devtools))
* Remover arquivos javascript não usados
* Servir assets estáticos com um cache eficiente([Link](https://web.dev/uses-long-cache-ttl/?utm_source=lighthouse&utm_medium=devtools))
* Remover módulos de Javascript duplicados
* Evitar servir códigos Javascript legado em browsers modernos([Link](https://philipwalton.com/articles/deploying-es2015-code-in-production-today/))
