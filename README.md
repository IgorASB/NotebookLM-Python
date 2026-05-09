# 🐍 Python — NotebookLM

Material de estudo sobre **Python** gerado e organizado com auxílio do [Google NotebookLM](https://notebooklm.google.com/). O repositório reúne resumos, glossário, prompts reutilizáveis e fontes de referência para apoiar o aprendizado de Python do zero ao avançado.

> 🔗 **Acesse o NotebookLM público deste projeto:**
> [https://notebooklm.google.com/notebook/02e9a57c-e997-423f-92dc-0455a3449387](https://notebooklm.google.com/notebook/02e9a57c-e997-423f-92dc-0455a3449387)

---

## 📁 Estrutura do Repositório

```
NotebookLM-Python/
├── fontes/
│   └── fontes-utilizadas.md       # Livros, sites, vídeos e docs de referência
├── miniguia/
│   ├── resumos.md                 # Resumos dos principais tópicos de Python
│   ├── glossario.md               # Glossário de termos e conceitos
│   └── prompts-reutilizaveis.md   # Prompts prontos para usar no NotebookLM
└── prompts/
    └── prompts-e-respostas.md     # Histórico de perguntas e respostas geradas
```

---

## 📚 Tópicos Abordados

### 1. Fundamentos da Linguagem Python
- Sintaxe básica e tipos de dados primitivos (`int`, `float`, `str`, `bool`)
- Operadores: aritméticos, lógicos, relacionais, bit a bit e de identidade
- Estruturas condicionais: `if`, `elif`, `else`, operador ternário
- Laços de repetição: `for`, `while`, `break`, `continue`, `else` em loops
- Funções: definição, parâmetros, `*args`, `**kwargs`, funções lambda

### 2. Estruturas de Dados Nativas
- **Listas** — mutáveis, indexadas, com slicing e list comprehension
- **Tuplas** — imutáveis, eficientes para dados fixos
- **Dicionários** — pares chave-valor, `dict comprehension`, métodos `.get()`, `.items()`
- **Conjuntos (Sets)** — operações de união, interseção e diferença
- **Strings** — métodos nativos, f-strings, formatação e manipulação

### 3. Orientação a Objetos (POO)
- Classes, objetos, atributos e métodos
- `__init__`, `__str__`, `__repr__` e outros métodos especiais (dunder methods)
- Herança simples e múltipla, `super()`
- Encapsulamento: convenções com `_` e `__`
- Polimorfismo e sobrescrita de métodos
- Dataclasses com `@dataclass`

### 4. Programação Funcional e Avançada
- Funções de alta ordem: `map()`, `filter()`, `reduce()`
- Decorators: criação e uso prático com `@functools.wraps`
- Generators e `yield` — iteradores eficientes em memória
- Context Managers com `with` e `__enter__`/`__exit__`
- Type hints e anotações de tipo (PEP 484)

### 5. Módulos e Ecossistema Python
- Módulos nativos: `os`, `sys`, `math`, `datetime`, `collections`, `itertools`
- Gerenciamento de pacotes com `pip` e ambientes virtuais (`venv`)
- Introdução ao `FastAPI` — criação de APIs REST
- Manipulação de dados com `json`, `csv` e arquivos binários
- Testes com `unittest` e `pytest`

### 6. Algoritmos e Estruturas de Dados em Python
- **Pilhas e Filas** — implementação com listas e `collections.deque`
- **Listas Ligadas** — implementação orientada a objetos
- **Árvores Binárias** — inserção, busca e travessia
- **Algoritmos de Ordenação** — Bubble Sort, Merge Sort, Quick Sort
- **Busca** — Linear, Binária e uso de `bisect`
- **Complexidade** — análise de O(n), O(log n), O(n²)

---

## 📖 Fontes Utilizadas no NotebookLM

> 📌 **Total de fontes carregadas no notebook: 6 fontes**

| # | Tipo | Título / Descrição | Link |
|---|------|--------------------|------|
| 1 | 📄 PDF | Python Fluente — Luciano Ramalho (O'Reilly) | [Acessar](https://pythonfluente.com/) |
| 2 | 🌐 Site | Documentação Oficial Python 3 — python.org | [Acessar](https://docs.python.org/3/) |
| 3 | 🌐 Site | Real Python — Tutoriais e artigos avançados | [Acessar](https://realpython.com/) |
| 4 | 🎥 YouTube | Curso de Python — Gustavo Guanabara (Curso em Vídeo) | [Assistir](https://www.youtube.com/playlist?list=PLHz_AreHm4dlKP6QQCekuIPky1CiwmdI6) |
| 5 | 🌐 Site | PEP 8 — Guia de Estilo para Código Python | [Acessar](https://peps.python.org/pep-0008/) |
| 6 | 📄 PDF | Automate the Boring Stuff with Python — Al Sweigart | [Acessar](https://automatetheboringstuff.com/) |

---

## ❓ Perguntas-Chave para Explorar no NotebookLM

Use estas perguntas diretamente no notebook para aprofundar seu estudo:

1. 🔍 **Qual a diferença entre listas e tuplas em Python? Quando usar cada uma?**
2. 🔍 **Como funciona o gerenciamento de memória em Python? O que é o Garbage Collector?**
3. 🔍 **O que são generators e qual a vantagem de usar `yield` ao invés de `return`?**
4. 🔍 **Como funcionam os decorators? Como criar um decorator personalizado?**
5. 🔍 **Explique herança múltipla em Python e como o MRO (Method Resolution Order) resolve conflitos.**
6. 🔍 **Qual a diferença entre `==` e `is` em Python?**
7. 🔍 **Como funciona o GIL (Global Interpreter Lock) e como ele afeta a programação concorrente?**
8. 🔍 **O que são type hints e como usá-los com `mypy` para checagem estática de tipos?**
9. 🔍 **Como implementar uma API REST básica com FastAPI do zero?**
10. 🔍 **Quais as melhores práticas do PEP 8 para escrever código Python legível e profissional?**

---

## 🤖 Sobre o NotebookLM

Este projeto utiliza o **Google NotebookLM** como ferramenta de estudo inteligente. Os prompts e respostas foram gerados a partir das fontes carregadas na plataforma, permitindo explorar conteúdos de Python de forma interativa, com respostas baseadas exclusivamente nas fontes selecionadas.

🔗 **Acesse o notebook:** [https://notebooklm.google.com/notebook/02e9a57c-e997-423f-92dc-0455a3449387](https://notebooklm.google.com/notebook/02e9a57c-e997-423f-92dc-0455a3449387)

---

## 👤 Autor

**Igor Amaral** — Estudante de Ciência da Computação

[![GitHub](https://img.shields.io/badge/GitHub-IgorASB-181717?style=flat&logo=github)](https://github.com/IgorASB)
