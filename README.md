# THE ARCANE AWAKENING

**The Man Beyond Reality** — RPG 3D de fantasia sombria e terror psicológico para navegador, feito para celular e PC.

Você é um empresário rico, arrogante e mimado, herdeiro de um império construído pelo pai. Depois de um acidente na estrada, você desperta numa floresta onde algo preto e enorme te caça — e descobre um mundo de magos, monges, demônios e dimensões que não deviam existir.

## ▶ Jogar

**[Jogar no navegador](https://oliverxnickolas0-ux.github.io/the-arcane-awakening/)**

Sem instalar nada. Funciona no celular e no PC.

## Capítulos

1. **The Perfect Life** — a empresa: 12 funcionários com rotina, humor, memória e diálogos com consequências; rua viva pelas janelas, elevador funcional e estacionamento.
2. **The Last Drive** — direção na chuva, mensagem no celular e o acidente.
3. **The Forgotten Forest** — floresta sombria, destroços em chamas, o demônio body horror, o portal de tentáculos e a maga.
4. **The Ten Questions** — o interrogatório da Seraphine, com rota de aceitação e rota de rejeição.
5. **The Awakening** — o sono mágico.
6. **A Vila dos Monges** — vilarejo com famílias, rotinas, treino de força e velocidade, luta e a primeira magia destrutiva.
7. **Torneio dos Quinze** — vilarejo quase mundo aberto, casas destrutíveis, Guarda Arcana, caça, rotina diária, ciclo de dia e noite com demônios, estilos de luta (Jiu-Jitsu, Boxe, Muay Thai, Karatê e Deus Mago) e 15 magias destrutivas desbloqueadas vencendo os lutadores — incluindo buraco negro, raio, trevas e portais para as 5 dimensões.

## Controles

### Celular
- **Joystick esquerdo** — andar
- **Arrastar o lado direito** — olhar
- **USAR / FALAR** — interagir
- **CORRER** — correr
- **SOCO / CHUTE / DEFESA / AGARRAR** — luta
- **MAGIA** — lançar a magia equipada
- **CÂMERA** — alternar primeira/terceira pessoa

### PC
- **WASD** — andar · **Mouse** — olhar · **E** — interagir
- **Shift** — correr · **F** — magia · **C** — câmera

No vilarejo, **Shift+N** adianta o relógio para o entardecer, para testar a noite.

## Tecnologia

- [Three.js](https://threejs.org/) / WebGL2, em um único `index.html` autocontido — sem build, sem dependências externas em tempo de execução.
- Modelos, animações, som e efeitos são procedurais, gerados em código.
- Pós-processamento próprio: bloom, ACES, aberração cromática, vinheta, grão de filme e distorção localizada ao redor de poderes e portais.
- Qualidade adaptativa para rodar em celular.

## Estrutura do repositório

```
.
├── index.html   # o jogo inteiro (Capítulos 01–07)
├── README.md
└── .nojekyll    # GitHub Pages serve os arquivos como estão
```

## Rodar localmente

Abra o `index.html` no navegador, ou sirva a pasta:

```bash
python3 -m http.server 8000
# depois abra http://localhost:8000
```

## Status

Em desenvolvimento ativo, por fases. O progresso dura a sessão (ainda não há salvamento persistente).
