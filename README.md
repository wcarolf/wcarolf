<div align="center">

<img src="./header.svg" alt="Ana Caroliny - AI Engineering" width="100%" />

![Python](https://img.shields.io/badge/PYTHON-1d8fe0?style=for-the-badge&logo=python&logoColor=white)
![Vibe Coding](https://img.shields.io/badge/VIBE_CODING-12b5cb?style=for-the-badge&logo=claude&logoColor=white)
![OpenAI SDK](https://img.shields.io/badge/OPENAI_SDK-4a7fe8?style=for-the-badge&logo=openai&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OPENROUTER-7a6ae6?style=for-the-badge&logoColor=white)
![Google Colab](https://img.shields.io/badge/COLAB-1d8fe0?style=for-the-badge&logo=googlecolab&logoColor=white)
![Linux](https://img.shields.io/badge/LINUX-12b5cb?style=for-the-badge&logo=linux&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_CODE-4a7fe8?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![Git](https://img.shields.io/badge/GIT-7a6ae6?style=for-the-badge&logo=git&logoColor=white)

</div>

## Sobre mim

| | |
|---|---|
| **Área** | Engenharia de IA |
| **Formação** | Tecnologia em Redes de Computadores |
| **Buscando** | AI Engineer |
| **Local** | São Paulo, SP |

## Stack

| Área | Tecnologias |
|---|---|
| **Linguagem** | Python (POO, estruturas de dados, tratamento de erros, JSON) |
| **IA** | Loop ReAct, function calling, guardrails, engenharia de contexto, OpenAI SDK, OpenRouter |
| **Web e dados** | requests, BeautifulSoup, integração de APIs REST |
| **Desenvolvimento web** | GitHub Pages com vibe coding |
| **Ferramentas** | Git, GitHub, VS Code, Google Colab, Linux |

## Projetos em destaque

### 🧠 [Protocolo A.C.T — Aprender com Tensão](https://github.com/wcarolf/protocolo-aprender-com-tensao) · 🚧 em andamento

Um app de estudos que criei para mim que também é o meu estudo de vibe coding (por que não?). É o meu primeiro projeto web, construído com o Claude: a ideia, os requisitos e as regras de estudo partiram de mim. Nasceu da vontade de estudar enquanto trabalho, aproveitando as brechas.

<div align="center">
<a href="https://wcarolf.github.io/protocolo-aprender-com-tensao/"><img src="https://raw.githubusercontent.com/wcarolf/protocolo-aprender-com-tensao/main/docs/imagens/capa.png" alt="Protocolo A.C.T no computador e a Oficina de Código no celular" width="800" /></a>
</div>

| O que tem | Como funciona |
|---|---|
| **68 exercícios** | Lógica, Python, SQL, JSON, redes/APIs e Engenharia de IA |
| **Foco no PC** | Tela cheia, colar desativado e nenhuma resposta pronta |
| **Descanso obrigatório** | O próximo exercício só abre quando a contagem termina |
| **Caderno de Tensão** | Mostra por que não passou e onde pesquisar |
| **Celular** | Treino de leitura e a **Oficina de Código**: quebrar, prever e escrever Python e SQL |
| **Balões de dica** | Na Oficina, em etapas, sem entregar a resposta |
| **Retorno** | Só no fim do bloco: onde a estrutura do código errou e onde melhorar |
| **Vídeos** | Seleção de estudos em português |

[![Usar o app](https://img.shields.io/badge/USAR_O_APP-1d8fe0?style=for-the-badge&logo=githubpages&logoColor=white)](https://wcarolf.github.io/protocolo-aprender-com-tensao/)
[![Repositório](https://img.shields.io/badge/VER_REPOSIT%C3%93RIO-7a6ae6?style=for-the-badge&logo=github&logoColor=white)](https://github.com/wcarolf/protocolo-aprender-com-tensao)

---

### 🤖 [Autonomous Web Maze Agent](https://github.com/wcarolf/autonomous-web-maze-agent)

Agente autônomo que navega por páginas web e resolve um labirinto online, decidindo a cada passo qual link acessar. Construído sem frameworks de agentes, sobre o SDK da OpenAI conectado ao OpenRouter. Baseado no desafio do laboratório de agentes de Ed Donner.

🔍 **Curiosidade e engenharia reversa:** peguei o código do laboratório de agentes de [Ed Donner](https://www.linkedin.com/in/eddonner/) e destrinchei linha por linha, testando e documentando no Google Colab. O objetivo não era só rodar o notebook, e sim enxergar o que acontece por baixo do capô quando uma LLM interage com o mundo real. A LLM nunca vê o código Python: ela recebe um schema JSON da ferramenta e decide qual URL acessar.

```text
[TAREFA] ──▶ [LLM RACIOCINA]
                  │
        ┌─────────┴─────────┐
        ▼                   ▼
 (precisa de página)   (achou a saída)
        │                   │
        ▼                   ▼
 [tool call: url]      [resposta final]
        │
        ▼
 [read_web_page()]
  ├─ guardrail de domínio
  ├─ requests + BeautifulSoup
  └─ try/except -> erro vira feedback
        │
        ▼
 [resultado volta ao LLM] ──▶ (próximo passo, máx. 25)
```

| Conceito | Como foi aplicado |
|---|---|
| **Loop ReAct** | Alterna raciocínio do modelo e observação do ambiente até a condição de parada |
| **Function calling** | Schema JSON descreve a ferramenta de leitura web e o modelo decide quando usá-la |
| **Guardrails** | Validação de URL para restringir o agente ao domínio do labirinto |
| **Tolerância a falhas** | Erros voltam ao modelo como feedback para ele corrigir a rota |
| **Controle de execução** | Limite de passos contra loops infinitos e gasto excessivo de API |

[![Repositório](https://img.shields.io/badge/VER_REPOSIT%C3%93RIO-7a6ae6?style=for-the-badge&logo=github&logoColor=white)](https://github.com/wcarolf/autonomous-web-maze-agent)
[![Open In Colab](https://img.shields.io/badge/ABRIR_NO_COLAB-12b5cb?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/drive/1oo4GJg_RPw-NOrLufhBOiuy3SixUi1Eh?usp=sharing)

## Roadmap

- [x] Agente ReAct com function calling e guardrails
- [x] Primeiro app web no ar (Protocolo A.C.T)
- [ ] Protocolo A.C.T: ajustar exercícios e tempos com o uso real
- [ ] Avaliação: múltiplas execuções com taxa de sucesso, passos e custo
- [ ] Agente de pesquisa com busca na web e saída estruturada
- [ ] RAG: agente que responde com base em documentos
- [ ] Containerização com Docker

## Contato

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LINKEDIN-1d8fe0?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anacarolinyfmachado)
[![GitHub](https://img.shields.io/badge/GITHUB-7a6ae6?style=for-the-badge&logo=github&logoColor=white)](https://github.com/wcarolf)

<img src="./footer.svg" alt="" width="100%" />

</div>
