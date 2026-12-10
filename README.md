# Jogo da Velha Evolutivo — Neuroevolução Profunda

Simulador interativo em HTML/CSS/JavaScript puro (`index.html`) onde duas populações de redes neurais profundas (**Rede A · X · ofensiva** e **Rede B · O · defensiva**) evoluem por neuroevolução em um jogo da velha expansível e configurável.

## Como Funciona

* **Redes Neurais (`Float32Array`):** cada rede possui entradas espaciais (5 canais por casa: minhas peças, peças do oponente, casas livres, bloqueios e peça que vai sumir no próximo lance no modo decaimento) mais escalares de contexto, camadas ocultas `[36, 24]` com `LeakyReLU` e saída com um valor por casa (exibido como confiança via `softmax`).
* **Evolução Condicional a Derrotas:** novos descendentes (`breed`) só são gerados para a Rede A ou Rede B quando a respectiva campeã atual sofre ao menos uma derrota na avaliação da geração; se ela se mantém invicta, nenhum novo descendente é criado para aquele lado naquela geração.
* **Seleção e Genética:** população por lado, elite, torneio, crossover por neurônio, intensidade de mutação (`σ`) auto-adaptativa, pulso de mutação (3 gerações), catástrofe genética (renova 40%) e mutação adaptativa em caso de estagnação.
* **Fases e Modificadores:**
  * Fases base de `3x3` a `5x5`, com opção de adicionar bloqueios extras manualmente.
  * **Sabotador:** bloqueia uma casa livre ou remove uma peça a cada `N` jogadas.
  * **Bloqueios dinâmicos:** reposiciona bloqueios existentes a cada `X` jogadas.
  * **Decaimento:** limita o número máximo de peças ativas por jogador (removendo a mais antiga).
  * **Handicap e Meta de Adaptação:** alternância espelhada ou saída em 2º lugar, além de meta percentual em janela móvel das últimas 10 gerações contra jogador aleatório (sem troca automática de fase).
* **Abas e Ferramentas:** **Laboratório**, **Linhagem**, **Hall da Fama** (com Duelo de Épocas e restauração), **Gráfico & Fases**, **Arena** (humano × campeã) e **Registro**, além de exportação/importação em JSON e salvamento no navegador.

## Como Executar

1. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (Chrome, Edge, Firefox etc.).
2. A simulação inicia em **Aguardando início**; clique em **▶ Iniciar**, **Avançar 1 jogada** ou **Avançar 1 geração**, e ajuste a velocidade (incluindo **Modo Treino Turbo**).

## Subir no GitHub

```powershell
cd D:\velha-evolutiva
git add index.html README.md
git commit -m "Adiciona README do Jogo da Velha Evolutivo"
git push
