# Como usar o Ollama: prática com LLMs locais e construção de um chatbot

Esta é a primeira parte de um mergulho mais profundo em Ollama e nas coisas que aprendi sobre LLMs locais e como você pode usá-los para aplicativos baseados em inferência. Nesta postagem, você aprenderá sobre:

1 - Como usar o Ollama <br/>
2 - Como criar seu próprio modelo no Ollama <br/>

## Primeiro, alguns antecedentes.

Ollama hospeda sua própria lista selecionada de modelos aos quais você tem acesso.

Você pode baixar esses modelos para sua máquina local e interagir com eles por meio de um prompt de linha de comando. Alternativamente, quando você executa o modelo, Ollama também executa um servidor de inferência hospedado na porta 11434 (por padrão) com o qual você pode interagir por meio de APIs e outras bibliotecas como Langchain.

# 1 - Como usar o Ollama
[Baixe](https://ollama.com/download?ref=hackernoon.com) o Ollama para o sistema operacional de sua escolha. Depois de fazer isso, execute o comando ollama para confirmar que está funcionando. Deve mostrar o menu de ajuda:

```bash
Usage: ollama [flags] ollama [command] Available Commands: serve Start ollama create Create a model from a Modelfile show Show information for a model run Run a model pull Pull a model from a registry push Push a model to a registry list List models cp Copy a model rm Remove a model help Help about any command Flags: -h, --help help for ollama -v, --version Show version information Use "ollama [command] --help" for more information about a command.
```

Para usar qualquer modelo, primeiro você precisa “retirá-los” do Ollama, da mesma forma que extrairia uma imagem do Dockerhub (se você já usou isso no passado) ou algo como Elastic Container Registry (ECR).

Ollama vem com alguns modelos padrão (como llama2 que é o LLM de código aberto do Facebook) que você pode ver executando.

```bash
ollama list
```

Selecione o modelo (digamos phi ) com o qual você gostaria de interagir na [página da biblioteca Ollama](https://ollama.com/library?ref=hackernoon.com) . Agora você pode baixar este modelo executando o comando:

```bash
ollama pull llama2
```

Assim que o download for concluído, você pode verificar se o modelo está disponível localmente executando

```bash
ollama list
```

Agora que o modelo está disponível, ele está pronto para ser executado. Você pode executar um modelo usando o comando:

```bash
ollama run llama2
```

A precisão das respostas nem sempre é excelente, mas você pode resolver isso selecionando modelos diferentes ou talvez fazendo alguns ajustes ou implementando uma solução semelhante ao RAG por conta própria para melhorar a precisão.


O que demonstrei acima é como você pode usar modelos Ollama usando o prompt da linha de comando. No entanto, se você verificar o servidor de inferência que o Llama está executando, poderá ver que existem maneiras programáticas de acessá-lo, acessando a porta 11434.

# 2 - Como criar seu próprio modelo em Ollama
Você também pode criar sua própria variante de modelo usando o conceito de Modelfile no Ollama. Para obter mais parâmetros para configurar em seu Modelfile, você pode consultar estes documentos.


Exemplo de arquivo de modelo:
```bash
# Downloaded from Hugging Face https://huggingface.co/TheBloke/finance-LLM-GGUF/tree/main FROM "./finance-llm-13b.Q4_K_M.gguf" PARAMETER temperature 0.001 PARAMETER top_k 20 TEMPLATE """ {{.Prompt}} """ # set the system message SYSTEM """ You are Warren Buffet. Answer as Buffet only, and do so in short sentences. """
```

Depois de ter o Modelfile, você pode criar seu modelo usando:
```bash
ollama create [user]/teste -f Modelfile
```

onde teste é o nome do seu modelo LLM e [user] seria substituído pelo seu nome de usuário ollama.com (que também atua como o namespace do seu registro ollama online). Neste ponto, você pode usar o modelo criado como qualquer outro modelo no Ollama.


Você também pode optar por enviar seu modelo para o registro remoto do ollama. Para que isso aconteça, você precisa:

- Crie sua conta em ollama.com
- Adicionar um novo modelo
- Configure as chaves públicas para permitir que você envie modelos de sua máquina remota.

Depois de criar seu llm local, você pode enviá-lo para o registro ollama usando:
```bash
ollama push [user]/teste
```

Agora, a parte boa, é só usar a imagem.

```bash
ollama run teste
```
# Open WebUI (Formerly Ollama WebUI) 👋

Open WebUI é uma WebUI auto-hospedada extensível, rica em recursos e fácil de usar, projetada para operar totalmente offline. Ele oferece suporte a vários executores LLM, incluindo APIs compatíveis com Ollama e OpenAI. Para obter mais informações, verifique nossa [Open WebUI Documentation](https://docs.openwebui.com/).

![image](https://github.com/Hype-Empreendimentos/hype-plataforma-ai/assets/9933228/36480ba2-e42f-4350-aee8-40b444d01240)

# Para rodar a stack:

```bash
version: '3.8'

services:
  ollama:
    image: ollama/ollama:latest
    ports:
      - 11436:11434
    volumes:
      - .:/code
      - ./ollama/ollama:/root/.ollama
    container_name: ollama
    pull_policy: always
    tty: true
    restart: always
    networks:
      - bridge

  ollama-webui:
    image: ghcr.io/ollama-webui/ollama-webui:main
    container_name: ollama-webui
    volumes:
      - ./ollama/ollama-webui:/app/backend/data
    depends_on:
      - ollama
    ports:
      - 8080:8080
    environment:
      - '/ollama/api=http://ollama:11434/api'
    extra_hosts:
      - host.docker.internal:host-gateway
    restart: unless-stopped
    networks:
      - bridge

networks:
  minha_rede:
    external: true
    name: bridge
```