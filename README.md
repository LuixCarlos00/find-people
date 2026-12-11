# Find People

Aplicativo desktop para consultar empresas e pessoas em **fontes públicas brasileiras**: dados cadastrais e
quadro societário de um CNPJ, a rede de empresas ligadas a ele, consultas de CNPJ em lote e busca de
registros no Portal da Transparência e no Jusbrasil, com um **web crawler** que percorre as páginas de resultado.

> Este repositório é a **vitrine** do projeto: README, telas e apresentação.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/Tkinter-3776AB?logo=python&logoColor=white)
![asyncio](https://img.shields.io/badge/asyncio_%2B_aiohttp-2C5BB4)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![BrasilAPI](https://img.shields.io/badge/BrasilAPI-009C3B)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-555555)
![Web Crawler](https://img.shields.io/badge/Web_Crawler-6E40C9)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)

<!-- FOTO: docs/imagens/01-consulta-cnpj.png (aba Consulta CNPJ com uma empresa carregada) -->

---

## O que ele faz

| Aba | O que tem |
|---|---|
| **Consulta CNPJ** | Dados cadastrais pela BrasilAPI: situação, endereço, capital social, Simples/MEI, sócios, atividades (CNAE) e o JSON bruto. Copia o resumo ou salva o JSON |
| **Rede de empresas** | A partir de um CNPJ, consulta os sócios que são **empresas**, e os sócios delas, até a profundidade escolhida (1 a 4 andares). Mostra tudo em árvore e exporta CSV |
| **Lote de CNPJs** | Cola uma lista em qualquer formato (inclusive CSV) ou importa `.txt`/`.csv`; mostra válidos e inválidos e o tempo estimado antes de começar, e exporta CSV completo |
| **Busca de pessoa** | Procura registros públicos pelo nome no Portal da Transparência ou no Jusbrasil. Do quadro de sócios dá para mandar um sócio para essa aba com um clique; a busca só começa quando o usuário confirma, uma pessoa por vez |

## Telas

<!-- FOTOS: 02-rede-empresas.png, 03-lote-cnpj.png, 04-socios.png, 05-busca-pessoa.png em docs/imagens -->
> Prints das telas em breve.

## Destaques de engenharia

- **Consultas em paralelo com controle de ritmo:** `asyncio` + `aiohttp` com número de requisições simultâneas configurável, nova tentativa automática e respeito ao limite das APIs (HTTP 429).
- **Fila e cache compartilhados** entre as abas de CNPJ: o mesmo CNPJ não é consultado duas vezes e as abas não disputam o limite da API.
- **Rede de empresas como um crawler de grafo:** parte de um CNPJ e segue os sócios que são empresas, andar por andar, com profundidade e número máximo de empresas definidos pelo usuário, para não sair consultando sem fim.
- **Comparação de nomes fonética para o português:** `Souza` = `Sousa`, `Filipe` = `Philippe`, `Kátia` = `Cátia`, com modo estrito e modo flexível.
- **Fonte de CNPJ trocável:** migrou do CNPJ.ws para a BrasilAPI sem mexer nas telas, porque as duas fontes viram o mesmo modelo `Empresa`.
- **Web crawler com Playwright:** abre a busca do Jusbrasil num navegador controlado por código, segue a paginação (botão de próxima página ou parâmetro na URL), lê os resultados do JSON embutido na página, coleta os links de cada perfil e extrai o texto deles com BeautifulSoup. Entre uma página e outra, faz pausas aleatórias para não sobrecarregar o site.
- **Interface sem travar:** cada consulta roda fora da thread da tela, com progresso e log.
- **Instalação de um comando** no Windows: traz Python, bibliotecas e navegador e cria os atalhos.
- **Testes automatizados** com pytest para validação, fila, clientes de API e rede.

## Arquitetura

```
src/
├── app_tk.py              # janela principal: cabeçalho + abas
├── ui/                    # telas (uma por aba), tema, tabela ordenável, log
│   └── servico_cnpj.py    # fila + cache + limite compartilhados pelas abas de CNPJ
├── fila_cnpj.py           # fila de consultas, sem interface (testável)
├── brasil_api.py          # cliente da BrasilAPI → modelo Empresa
├── cnpj_ws.py             # modelo Empresa, validação, formatação e limite de requisições
├── cpf_finder.py          # motor de busca no Portal da Transparência
└── jusbrasil*.py          # busca no Jusbrasil (HTTP e Playwright)
tests/                     # pytest
```

## Uso responsável

O app só consulta **fontes públicas** e mostra os dados como cada fonte já os publica (o Portal da
Transparência, por exemplo, exibe o CPF mascarado). Ele não substitui uma consulta oficial à Receita Federal.
Dados pessoais são protegidos pela **LGPD** (Lei Geral de Proteção de Dados): use apenas para finalidades legítimas.

## Créditos

O projeto partiu de um script de linha de comando criado por [Ziron](https://github.com/zr0n) (licença MIT).
A partir dele, [Luiz Carlos](https://github.com/LuixCarlos00) construiu a interface gráfica, as abas de
CNPJ, a rede de empresas, a consulta em lote, a busca no Jusbrasil, a comparação fonética de nomes,
o instalador e os testes.

---

Feito por [Luiz Carlos](https://luizcarlos-cv.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/luixcarlos00)
