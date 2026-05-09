# 📖 Glossário — Python

---

**1 - Variável:** Espaço nomeado na memória que armazena um valor. Em Python, variáveis são criadas no momento da atribuição e não precisam de declaração de tipo explícita. O tipo é inferido dinamicamente.

**2 - Tipo de Dado:** Define a natureza de um valor. Os tipos primitivos em Python são `int`, `float`, `str`, `bool` e `NoneType`. Python é dinamicamente tipado, mas fortemente tipado: não converte tipos automaticamente em operações.

**3 - Lista:** Estrutura de dados mutável, ordenada e indexada que armazena elementos de qualquer tipo. Equivalente ao array de C, porém com tamanho dinâmico e métodos embutidos.

**4 - Dicionário:** Estrutura de dados que armazena pares chave-valor. Desde o Python 3.7, os dicionários mantêm a ordem de inserção. O acesso a um valor é feito pela chave: `dicionario["chave"]`.

**5 - Função:** Bloco de código reutilizável definido com `def`. Pode receber parâmetros e retornar valores. Em Python, funções são objetos de primeira classe, podendo ser passadas como argumentos.

**6 - Classe:** Modelo (template) para criar objetos. Define atributos (dados) e métodos (comportamentos). Em Python, tudo é um objeto, incluindo as próprias classes.

**7 - Decorator:** Função de alta ordem que envolve outra função para estender seu comportamento sem modificá-la diretamente. Aplicado com a sintaxe `@nome_do_decorator` antes da definição da função.

**8 - Generator:** Função que usa `yield` para retornar valores um a um sob demanda, sem criar uma lista completa na memória. Ideal para processar grandes sequências de dados de forma eficiente.

**9 - Módulo:** Arquivo `.py` contendo código Python reutilizável (funções, classes, variáveis). Importado com `import nome_modulo`. A biblioteca padrão do Python possui centenas de módulos prontos.

**10 - Exceção:** Erro detectado durante a execução do programa. Tratada com blocos `try/except/finally`. Python possui hierarquia de exceções, e exceções customizadas são criadas herdando de `Exception`.

**11 - List Comprehension:** Sintaxe concisa para criar listas a partir de iteráveis: `[expressao for item in iteravel if condicao]`. Mais legível e geralmente mais rápido que um laço `for` equivalente.

**12 - Type Hints:** Anotações opcionais de tipo introduzidas no Python 3.5 (PEP 484). Não são verificadas em tempo de execução, mas permitem o uso de ferramentas de análise estática como `mypy`. Exemplo: `def soma(a: int, b: int) -> int:`.
