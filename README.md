# Anonimizador Local com IA

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25608351.svg)](https://doi.org/10.5281/zenodo.25608351)

**Anonimize processos e documentos jurídicos no seu próprio computador, com IA local, antes de usar qualquer IA na nuvem.**

Um projeto focado em segurança, pensado para o **advogado autônomo**: quem cuida sozinho do sigilo dos clientes, não tem equipe de TI e precisa de uma ferramenta que funcione sem servidor, sem conta, sem assinatura e sem enviar documento nenhum para a internet.

É um único arquivo HTML. Abre com dois cliques no navegador, funciona offline e conversa apenas com uma IA que roda na sua máquina, pelo [LM Studio](https://lmstudio.ai).

## Requisitos

**A ferramenta funciona em qualquer computador. A IA local é opcional e é ela que pede mais máquina.**

| Para usar | Computador mínimo |
|---|---|
| **Só as regras** (sem IA) | Qualquer computador com Chrome ou Edge (Windows, Mac ou Linux). Nada para instalar |
| **IA local, mais lenta** | 16 GB de RAM, sem placa de vídeo. Funciona, mas um documento de várias páginas pode levar minutos; modelos menores (3 a 4 bilhões de parâmetros) ajudam |
| **IA local, rápida (recomendado)** | Placa de vídeo NVIDIA com 6 a 8 GB (ex.: RTX 3050, 3060, 4050, 4060) e 16 a 32 GB de RAM. Poucos segundos por página |
| **Mac** | Apple Silicon (M1 a M4) com 16 GB de memória ou mais |

- **Espaço em disco para a IA:** cerca de 1 GB para o LM Studio e de 2 a 5 GB para o modelo.
- **Não funciona em celular:** use um computador.
- **Para conferir a sua máquina no Windows:** em *Configurações > Sistema > Sobre* aparece a memória RAM; no *Gerenciador de Tarefas > Desempenho > GPU* aparecem a placa de vídeo e a memória dela.

Detalhes, medições reais e sugestões de modelos: [docs/HARDWARE_E_MODELOS.md](docs/HARDWARE_E_MODELOS.md).

---

## Por que este projeto existe

Ferramentas de IA na nuvem ajudam muito na redação e na análise, mas colar um processo inteiro nelas expõe nomes, CPFs, endereços e fatos dos clientes. Para o advogado, isso esbarra no **sigilo profissional** e na **LGPD**.

A saída mais segura é simples: **tirar os dados pessoais antes**, aqui no computador, e só então usar a IA externa. Depois, trocar os rótulos de volta pelos dados verdadeiros, também localmente.

O Anonimizador faz exatamente isso, com três camadas:

1. **Regras** (expressões regulares) para dados com formato conhecido: CPF, CNPJ, RG, CNH, RENAVAM, placa, telefone, e-mail, endereço, CEP, conta bancária, data de nascimento, número de processo e OAB.
2. **Detecção de nomes** pelos padrões do texto jurídico: "Autor:", "Réu:", qualificação ("FULANO DE TAL, brasileiro, casado..."), "NOME - CPF" (certidões do eproc).
3. **IA local** como segunda passada: um modelo de linguagem rodando no LM Studio lê o documento em trechos e aponta pessoas que as regras não pegam (primeiro nome sozinho, testemunhas, apelidos).

## O que ele faz

- Converte **PDF, Word (.docx), HTML, TXT e MD** em **Markdown** ou texto simples. Títulos, parágrafos, listas e tabelas são preservados, e cabeçalhos e rodapés repetidos são removidos.
- Substitui cada dado por um **rótulo numerado e consistente**: `[NOME 1]`, `[CPF 1]`, `[ENDERECO 1]`... A mesma pessoa recebe sempre o mesmo rótulo.
- Gera uma **chave de reidentificação** (arquivo `.json`) que liga cada rótulo ao dado verdadeiro. A chave fica com você e nunca vai no texto.
- **Reidentifica**: cole a resposta de outra IA e os rótulos voltam a ser os dados reais, no seu computador.
- **Pacote**: junta vários arquivos num documento só, com rótulos comuns e uma chave.
- Mostra, para revisão, os **nomes achados pela IA** e os **possíveis nomes que ficaram visíveis**.

## Como funciona

```mermaid
flowchart LR
    A[Documento<br>PDF, Word, texto] --> B[Leitura e conversão<br>no navegador]
    B --> C[Regras e padrões<br>CPF, endereço, nomes]
    B --> D[IA local<br>LM Studio, 127.0.0.1]
    D -->|nomes extras| C
    C --> E[Texto anonimizado<br>.md]
    C --> F[Chave .json<br>fica com você]
    E -.->|se quiser| G[IA na nuvem]
    G -.->|resposta com rótulos| H[Reidentificar<br>no navegador]
    F --> H
```

Tudo o que está à esquerda da linha pontilhada acontece **no seu computador**. O único endereço com que a página conversa é o do LM Studio, em `127.0.0.1` (a própria máquina).

## Início rápido

### 1. A ferramenta

1. **Baixe** o Anonimizador: [Anonimizador_IA.html](https://github.com/jardimadv-maker/anonimizador-local-ia/releases/latest/download/Anonimizador_IA.html).
2. **Abra** o arquivo baixado com dois cliques (Chrome ou Edge).

Já funciona, só com as regras.

### 2. A IA local (Windows)

1. **Instale o LM Studio** (gratuito) em [lmstudio.ai](https://lmstudio.ai), abra uma vez e espere a tela inicial carregar.
2. **Baixe o configurador**: [Configurar_IA_Local.bat](https://github.com/jardimadv-maker/anonimizador-local-ia/releases/latest/download/Configurar_IA_Local.bat).
3. **Dê dois cliques nele.** Ele confere o computador, usa a placa de vídeo se houver, oferece baixar um modelo adequado (responda **S**), liga o servidor local com configuração segura e faz um teste.
4. **Abra o Anonimizador:** o selo no topo deve mostrar **"IA local: conectada"**.

Nas próximas vezes, basta abrir o LM Studio antes de usar o Anonimizador.

**Avisos do Windows ao baixar e abrir o configurador:** o navegador pode dizer que o arquivo "pode ser perigoso" (clique em **Manter**), e o Windows pode mostrar "O Windows protegeu o computador" (clique em **Mais informações** e depois em **Executar assim mesmo**). Isso acontece com qualquer arquivo .bat baixado da internet. O configurador é um texto simples, que você pode abrir no Bloco de Notas e ler antes de rodar.

**Mac e Linux:** siga o passo a passo manual em [docs/LM_STUDIO.md](docs/LM_STUDIO.md).

Qual computador e qual modelo usar: [docs/HARDWARE_E_MODELOS.md](docs/HARDWARE_E_MODELOS.md).

## Uso passo a passo

1. Abra `Anonimizador_IA.html`. O selo no canto superior mostra **"IA local: conectada"** ou **"desligada"**.
2. Arraste os arquivos para a área indicada (ou clique para escolher).
3. Em **Opções**:
   - escolha Markdown ou texto;
   - marque o que deve ser ocultado (número do processo e OAB vêm desmarcados);
   - deixe marcada **"Usar a IA local"**;
   - marque **"Juntar todos os arquivos num único pacote"** se for enviar tudo junto;
   - em **"Outros nomes para ocultar"**, coloque nomes que você já sabe que precisam sair.
4. Clique em **Processar**. A IA lê o documento em trechos; com placa de vídeo, são poucos segundos por página.
5. **Revise**:
   - **Nomes achados pela IA**: desmarque o que não for pessoa e clique em **Refazer** (a IA não lê de novo);
   - **Possíveis nomes que ficaram visíveis**: marque os que devem sair e clique em **Ocultar os marcados e refazer**;
   - a **prévia** do texto final.
6. Baixe o **resultado** e a **chave (.json)**.
7. Para desfazer a anonimização de uma resposta: aba **Reidentificar**, escolha a chave (da sessão ou o arquivo `.json`), cole o texto e clique em **Reidentificar**.

## Segurança em resumo

- **Nenhum documento sai do computador.** A leitura, a conversão, a anonimização e a reidentificação rodam no navegador.
- **Funciona offline.** Os leitores de PDF ([pdf.js](https://github.com/mozilla/pdf.js) 3.11.174) e Word ([mammoth](https://github.com/mwilliamson/mammoth.js) 1.8.0) estão embutidos no arquivo, e o Anonimizador confere a impressão digital SHA-512 de cada um antes de executar. Se o arquivo for adulterado, o leitor não roda.
- **A IA é local.** O LM Studio deve escutar só em `127.0.0.1`, e o Anonimizador recusa qualquer endereço de IA fora do próprio computador. A IA só pode **acrescentar** nomes que aparecem de fato no texto.
- **A chave é sua.** Ela contém os dados verdadeiros, fica só na memória da página e no `.json` que você baixar. Nada é guardado no navegador além da configuração da IA (endereço e modelo).
- **Desligue o registro de conteúdo do LM Studio** (veja [docs/LM_STUDIO.md](docs/LM_STUDIO.md)). Por padrão ele pode gravar as mensagens em arquivos de log, sem criptografia.

Detalhes, modelo de ameaça e boas práticas: [docs/SEGURANCA.md](docs/SEGURANCA.md).

## Limitações

- **A anonimização é automática e pode falhar.** Apelidos raros, sobrenomes isolados e fatos muito específicos (data e local exatos, valores incomuns) podem identificar alguém. **Revise sempre antes de compartilhar.**
- **Tabelas:** os dados são ocultados pelo título da coluna ou da linha ("Nome", "RG", "Nascimento"...). Nomes sob outros títulos, como "Testemunha" ou "Filiação", podem continuar visíveis; confira a lista "Possíveis nomes que ficaram visíveis".
- **PDF digitalizado (só imagem) não é lido.** Não há OCR; o Anonimizador avisa quais páginas ficaram sem texto.
- **Arquivo .doc (Word antigo) não é aceito.** Salve como .docx.
- **Juridicamente, é pseudonimização.** Como você guarda a chave, os dados ainda são pessoais para a LGPD, mas quem recebe só o texto não consegue reverter.
- A IA local é um modelo pequeno: ela ajuda a achar nomes, mas não substitui a sua revisão.

## Correções importantes

**Versão 1.2.3.** Até a versão 1.2.2, dados que estavam numa **tabela dentro de um PDF** podiam **continuar visíveis**, quase sempre sem aviso: nomes, RG, CNH, placa, conta e data de nascimento, principalmente quando o título ficava no alto da coluna. O PDF não guarda as colunas, só a posição de cada texto; agora elas são remontadas. Número de OAB (quando marcado) e "Nascido em" em tabela também passaram a ser ocultados.

**Versão 1.2.2.** Até a versão 1.2.1, também podiam continuar visíveis:

- RG, CNH, RENAVAM, placa, agência, conta e data de nascimento (e CPF ou CNPJ sem pontuação) quando o rótulo estava em **negrito** ou numa **tabela** do Word;
- dados em células de tabela com mais de um parágrafo;
- nomes com uma palavra iniciada por "E" (como "Eduarda") ou, em maiúsculas, por "DA", "DE" ou "DO" (como "DORNELES").

Se você usou uma versão anterior, **baixe a nova e confira os textos que já anonimizou**.

## Perguntas frequentes

**Preciso de internet?** Não. Nem para abrir, nem para ler PDF e Word, nem para a IA local.

**Preciso de placa de vídeo?** Não para as regras. Para a IA local, ajuda muito: com uma placa NVIDIA de 6 GB, a leitura de um processo fica de 3 a 50 vezes mais rápida do que só no processador. Veja [docs/HARDWARE_E_MODELOS.md](docs/HARDWARE_E_MODELOS.md).

**O selo diz "IA local: desligada".** Abra o LM Studio, carregue (ou deixe disponível) um modelo e ligue o servidor local com CORS. Detalhes em [docs/LM_STUDIO.md](docs/LM_STUDIO.md).

**Perdi a chave.** O texto anonimizado continua utilizável, mas não pode mais ser reidentificado automaticamente. Por isso, baixe sempre o `.json`.

**Posso usar com qualquer IA na nuvem?** Sim. O texto anonimizado traz uma instrução no topo pedindo que os rótulos sejam mantidos, o que facilita a reidentificação da resposta.

## Aviso

Esta é uma ferramenta de apoio. Ela não constitui aconselhamento jurídico nem garante anonimização completa, e é fornecida "no estado em que se encontra", sem garantias, nos termos da licença. A responsabilidade pela revisão do material antes de qualquer compartilhamento é de quem o compartilha.

## Como citar

JARDIM, Daniel Fleischer. **Anonimizador Local com IA**. Versão 1.2.3. Zenodo, 2026. Software. DOI: [10.5281/zenodo.25608351](https://doi.org/10.5281/zenodo.25608351).

O botão *Cite this repository*, na página do projeto no GitHub, traz a citação em outros formatos.

Texto de apresentação: JARDIM, Daniel Fleischer. **Do PDF ao Markdown**: um conversor e anonimizador local para a advocacia. Zenodo, 2026. Preprint. DOI: [10.5281/zenodo.25609283](https://doi.org/10.5281/zenodo.25609283).

Versão para a saúde: [Anonimizador Saúde](https://github.com/jardimadv-maker/anonimizador-saude-local-ia), DOI [10.5281/zenodo.25614400](https://doi.org/10.5281/zenodo.25614400).

## Autor

Daniel Fleischer Jardim, advogado (OAB/RS 55.402), Porto Alegre.

- ORCID: [0009-0004-8222-5306](https://orcid.org/0009-0004-8222-5306)
- LinkedIn: [daniel-fleischer-jardim-426604314](https://www.linkedin.com/in/daniel-fleischer-jardim-426604314/)
- Página do autor: [jardimadv-maker.github.io](https://jardimadv-maker.github.io/)

## Licença e créditos

Copyright 2026 Daniel Fleischer Jardim.

Distribuído sob a [Licença Apache 2.0](LICENSE).

Inclui, embutidos e sem modificação:
- [pdf.js](https://github.com/mozilla/pdf.js) 3.11.174, Mozilla Foundation, Apache 2.0 ([licença](licencas/pdfjs-LICENSE.txt));
- [mammoth.js](https://github.com/mwilliamson/mammoth.js) 1.8.0, Michael Williamson, BSD 2-Clause ([licença](licencas/mammoth-LICENSE.txt)).

Veja [NOTICE](NOTICE) e [TERCEIROS.md](TERCEIROS.md).
