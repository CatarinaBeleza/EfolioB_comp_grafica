# Galeria de Arte da estudante — Catarina Beleza - Portefólio

Portefólio interativo em 3D, em tempo real, feito com Three.js (r160) e WebGL.

O percurso académico da Licenciatura em Engenharia Informática (32 unidades curriculares) é apresentado como uma galeria de museu clássica. Cada cadeira é um quadro com uma ilustração gerada em canvas e uma placa. A estudante surge como uma personagem **2D** dentro de um mundo **3D**: é uma "obra inacabada". No fim do corredor há uma porta que só abre quando todas as disciplinas tiverem sido feitas com sucesso.

## Como correr

Na pasta `portfolio/`, corre-se **um único comando**:

```bash
python3 -m http.server 8000
```

Depois abre-se [http://localhost:8000](http://localhost:8000) no browser. No Windows, se `python3` não existir, usa-se `py -m http.server 8000`.

O projeto não tem dependências nem passo de compilação. O Three.js está incluído localmente (`portfolio/three.min.js`) e todas as texturas são geradas no arranque. Também funciona com duplo clique em `portfolio/index.html` (protocolo `file://`). O servidor só é recomendado por ser o modo mais previsível em todos os browsers.

### Controlos

|Tecla|Ação|
|-|-|
|`W` / `S` ou `↑` / `↓`|andar para a frente e para trás (`Shift` = mais rápido)|
|`A` / `D` ou `←` / `→`|ir ao quadro mais próximo desse lado|
|`Espaço` / `Enter`|ir ao quadro mais próximo (ou à porta, se estiver perto do fim)|
|`Esc`|fechar o painel|
|clique num quadro, placa ou porta|ir até lá|

Os botões do topo controlam a música, a qualidade gráfica (sombras e resolução), a Saída e o regresso ao início.

## Requisitos do browser

* **WebGL 2**, com aceleração por hardware ativa. Recomenda-se uma GPU dedicada ou integrada recente.
* Browser recente, por causa de `CanvasRenderingContext2D.roundRect()` usado nas ilustrações:

  * Chrome / Edge 99 ou superior
  * Firefox 112 ou superior
  * Safari 16 ou superior
* Ecrã de 1280×720 ou maior (a interface adapta-se, mas foi pensada para computador).
* **Internet: opcional.** Só é usada pela música do YouTube. Sem ligação, o sintetizador Bossa Nova toca automaticamente. O áudio só começa depois da primeira interação (regra de autoplay dos browsers).
* Em máquinas mais fracas, o botão "Qualidade: Leve" desliga as sombras e fixa o pixel ratio em 1.

## Estrutura da entrega

```
efolioB\_2400109/
├── README.md           este ficheiro
├── Principais\_destaques.pdf        três destaques com notas técnicas
├── Processo.pdf         registo da evolução do trabalho
├── Declaracao\_de\_autoria.pdf       ferramentas, IA e recursos de terceiros, com licenças
├── LICENCAS/           texto das licenças de terceiros
├── portfolio/
│   ├── index.html      o portefólio (HTML + CSS + JS num só ficheiro)
│   └── three.min.js    Three.js r160 (MIT)
└── docs/
    ├── capturas/       capturas de ecrã dos atalhos
    └── medicoes/       resultados em bruto das medições (JSON) e script de medição
```

