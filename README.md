# TING: Trybe Is Not Google

Programa em Python que importa arquivos de texto, guarda o conteúdo de cada um numa fila e permite buscar palavras em todos os arquivos, mostrando em quais linhas elas aparecem.

## Contexto

Projeto acadêmico desenvolvido no curso de **Desenvolvimento Web Full Stack da Trybe** (março de 2023).

A Trybe forneceu a classe abstrata da fila (`abstract_queue.py`), a fila de prioridade (`priority_queue.py`), os arquivos de exemplo (`statics/`) e a configuração de testes e lint. Minha parte foi implementar a fila, a importação e o processamento dos arquivos e a busca de palavras. O objetivo era praticar:

- estruturas de dados (fila e fila de prioridade) e classes abstratas;
- leitura de arquivos e validação de entrada;
- busca em texto linha a linha.

### O que foi desenvolvido por mim

| Arquivo | O que faz |
| --- | --- |
| `ting_file_management/queue.py` | Fila (FIFO) que herda de `AbstractQueue`, com `enqueue`, `dequeue` e busca por posição |
| `ting_file_management/file_management.py` | Lê um arquivo `.txt` e devolve suas linhas, validando a extensão e se o arquivo existe |
| `ting_file_management/file_process.py` | Adiciona arquivos à fila (sem duplicar), remove o primeiro arquivo e mostra os metadados de uma posição |
| `ting_word_searches/word_search.py` | Busca uma palavra em todos os arquivos da fila |

## Principais funcionalidades

- **Importação de arquivos `.txt`**: devolve a lista de linhas. Para extensão inválida ou arquivo inexistente, mostra uma mensagem de erro e devolve uma lista vazia.
- **Processamento**: guarda na fila o nome do arquivo, a quantidade de linhas e o conteúdo. Arquivos já processados não são adicionados de novo.
- **Consulta de metadados** por posição na fila, com mensagem de erro para posição inválida.
- **Busca de palavras** em todos os arquivos da fila, sem diferenciar maiúsculas e minúsculas:
  - `exists_word`: diz em quais linhas de cada arquivo a palavra aparece;
  - `search_by_word`: faz o mesmo e também traz o conteúdo da linha.
- **Fila de prioridade** (fornecida pela Trybe): arquivos com menos de 5 linhas saem antes dos demais.

Exemplo de resultado de `exists_word("pedro", fila)`:

```python
[{"palavra": "pedro", "arquivo": "statics/nome_pedro.txt",
  "ocorrencias": [{"linha": 1}, {"linha": 3}]}]
```

> A busca é feita por **trecho de texto** (substring), linha a linha, em memória. Não há índice invertido nem busca por palavra inteira: procurar "a" encontra todas as linhas que contêm a letra "a".

## Tecnologias

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

O projeto usa só a biblioteca padrão do Python (`abc`, `os`, `sys`). Flake8 e Black estão configurados para lint e formatação.

## Estrutura do projeto

```
.
├── ting_file_management/
│   ├── abstract_queue.py       # classe abstrata da fila (fornecida pela Trybe)
│   ├── queue.py                # fila FIFO (desenvolvido por mim)
│   ├── priority_queue.py       # fila de prioridade (fornecida pela Trybe)
│   ├── file_management.py      # importação de .txt (desenvolvido por mim)
│   └── file_process.py         # processar, remover e consultar arquivos (desenvolvido por mim)
├── ting_word_searches/
│   └── word_search.py          # busca de palavras (desenvolvido por mim)
├── statics/                    # arquivos de texto de exemplo
├── tests/
├── setup.py
├── requirements.txt
└── dev-requirements.txt
```

## Como rodar localmente

> O projeto é de 2023. No **Python 3.12**, o `pip install -r dev-requirements.txt` falha, porque o `black==20.8b1` depende do `typed-ast`, que não compila nessa versão. Para usar o projeto basta instalar o pacote e o pytest, como abaixo.

```bash
git clone https://github.com/GustavoAnatnas/Project-Trybe-is-not-Google.git
cd Project-Trybe-is-not-Google

python -m venv .venv
source .venv/bin/activate      # no Windows: .venv\Scripts\activate
pip install -e . pytest
```

O projeto não tem interface nem linha de comando. Ele é usado como biblioteca. Exemplo, no Python aberto na raiz do projeto:

```python
from ting_file_management.queue import Queue
from ting_file_management.file_process import process
from ting_word_searches.word_search import search_by_word

fila = Queue()
process("statics/novo_paradigma_globalizado-min.txt", fila)
search_by_word("execução", fila)
```

> **Atenção:** a função `remove` de `file_process.py` tira o arquivo da fila **e também o apaga do disco** (`os.remove`). Não use essa função com os arquivos de `statics/` se quiser mantê-los.

## Como rodar os testes

```bash
python -m pytest
```

O repositório tem apenas `tests/priority_queue/test_priority_queue.py`, que ainda está vazio (contém só uma docstring). Ele passa, mas não verifica nada. Os testes da fila, da importação e da busca não fazem parte deste repositório.

Todos os exemplos deste README foram executados no Python 3.12 em dezembro de 2026.

## O que aprendi

- **Estruturas de dados na prática**: implementar uma fila sobre uma classe abstrata e entender como a fila de prioridade reaproveita duas filas comuns.
- **Busca em texto**: percorrer documentos linha a linha, ignorar diferença entre maiúsculas e minúsculas e devolver os resultados de forma estruturada (arquivo, linha e conteúdo). Isso também mostrou os limites de uma busca simples por substring, sem índice.
- **Validação de entrada**: tratar extensão inválida, arquivo inexistente, arquivo duplicado e posição fora da fila sem derrubar o programa.
- **Contratos com classes abstratas**: usar `ABC` e `abstractmethod` para garantir que toda fila implemente os mesmos métodos.
