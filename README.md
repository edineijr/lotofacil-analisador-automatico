# Analisador Estatístico Lotofácil

Aplicação web leve e responsiva (HTML5, CSS3 e JavaScript puro) projetada para analisar os **10 últimos sorteios da Lotofácil**, calcular métricas de frequência e atraso das dezenas (`01` a `25`) e gerar **até 5 combinações filtradas** com cópia rápida para o celular.

> **Aviso importante:** Este projeto tem finalidade educacional e de análise combinatória/estatística. Cada sorteio da Lotofácil é um evento independente; nenhum filtro ou algoritmo garante premiação nem altera a probabilidade matemática real de uma aposta simples de 15 dezenas.

---

## Como o Projeto Funciona

Ao abrir a página (no navegador do celular Android ou no desktop), o fluxo acontece em etapas rápidas e não bloqueantes:

1. **Renderização imediata:** O app carrega o histórico salvo no `localStorage` ou a base de segurança local e já renderiza o painel e as combinações em fração de segundo.
2. **Sincronização com limite de tempo (`timeout`):** Em paralelo/logo após a abertura, o app tenta consultar endpoints públicos de resultados com tempo limite curto e trava de segurança, evitando que a tela fique presa caso haja bloqueio de CORS, lentidão na rede ou falha externa.
3. **Análise dos 10 últimos sorteios:** Calcula para cada dezena de `01` a `25`:
   * **Frequência:** quantas vezes saiu na janela de 10 concursos.
   * **Atraso:** há quantos concursos consecutivos não aparece desde o último sorteio em que esteve presente.
   * **Médias históricas da janela:** média de pares/ímpares, soma das 15 dezenas e repetição em relação ao concurso anterior.
4. **Geração filtrada (máx. 5 jogos):** Sorteia combinações de 15 dezenas com leve ponderação estatística e aprova apenas jogos que atendem aos filtros configurados.
5. **Contingência manual:** Caso a rede bloqueie fontes externas, permite inserir o número do concurso e as 15 dezenas manualmente e recalcular tudo na hora.

---

## Arquitetura e Estrutura do Agente / Aplicação

Mesmo rodando em um único arquivo `index.html`, o código é organizado em módulos lógicos bem definidos:

```text
.
├── index.html                  # Interface mobile-first + estilização + lógica JavaScript
└── README.md                   # Documentação do projeto e da lógica estatística
