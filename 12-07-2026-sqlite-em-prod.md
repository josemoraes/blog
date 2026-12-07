Há quem veja no SQLite apenas como uma alternativa para bancos de dados locais para apps móveis, ou instância de vida curta para ser utilizada em suítes de teste.
Ao longo dos anos venho explorando sua aplicabilidade em contextos de uso real, e o uso que achei mais interessante, foi usá-lo na camada de cache.
Considere que na maior parte das vezes, a camada de caching exige por si só:
- O uso de um formato específico de dados, como por exemplo chave-valor que é a estrutura de dados mais comum em serviços como Redis e Memcache;
- Latência por round-trip de rede (mesmo que baixa, ela existe); e
- E o custo para funcionar e manter esse recurso disponível.

Considerando estes aspectos e esta aplicação, uma base SQLite permitiria:
- Utilizar a mesma estrutura de dados de um banco SQL;
- Latência zero, por estar disponível na mesma máquina; e
- Sem custo adicional com infraestrutura de caching (com exceção do gasto em disco, que na maioria dos casos comuns não é grande).

Porém, é necessário deixar claro que toda decisão para escolha de uma ferramenta, necessita entendimento do cenário em que ela será utilizado, tão quanto, suas limitações.
O tradeoff existe, e portanto, o trabalho de um profissional que toma a decisão por usá-la deve ser tomada com base em dados reais.

Um exemplo de arquitetura que funciona:

### Fluxo de escrita

![Fluxo de escrita](./12-07-2026-sqlite-em-prod-fluxo-escrita.svg)

### Fluxo de leitura

![Fluxo de leitura](./12-07-2026-sqlite-em-prod-fluxo-leitura.svg)

Caso você isole a leitura de dados em repositórios, isso vai permitir operar na camada de caching e na camada do banco de maneira transparente.

É muito importante ressaltar que SQLite performa bem em aplicações read-heavy, e com WAL mode habilitado, você consegue manter a operação de leitura disponível enquanto acontecem escritas.
E seu uso é recomendado para aplicações de até médio porte e que permita seu uso não compartilhado em regiões (o que, em um chute educado, representa 80% da web atual).

Faça o teste você mesmo, e descubra que às vezes, a decisão por uma tecnologia é condicionada por hábito e pela nossa falta de compreensão das capacidades e aplicabilidades de outras ferramentas.

Caso queira ver alguns benchmarks, recomendo a leitura do texto: [SQLite in Production 2026: Real Benchmarks, Limits, and When to Migrate to Postgres](https://sesamedisk.com/sqlite-in-production-2026-benchmarks-limits/).
