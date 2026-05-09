# 📝 Resumos — Python

---

## 1. Fundamentos da Linguagem Python

A base do Python engloba uma sintaxe simples e legível, com tipos de dados primitivos como `int`, `float`, `str` e `bool`. O controle de fluxo é feito com estruturas condicionais (`if`, `elif`, `else`) e laços de repetição (`for`, `while`), que suportam `break`, `continue` e até cláusula `else`. As funções são definidas com `def`, aceitam parâmetros posicionais, nomeados, `*args` e `**kwargs`, e também podem ser escritas de forma compacta com `lambda`.

---

## 2. Estruturas de Dados Nativas

Python oferece quatro estruturas nativas extremamente poderosas:

**Listas:** Mutáveis, indexadas e ordenadas. Suportam slicing (`lista[1:4]`), métodos como `.append()`, `.pop()`, `.sort()` e list comprehension (`[x**2 for x in range(10)]`).

**Tuplas:** Imutáveis e eficientes. Ideais para dados que não devem ser alterados. Suportam desempacotamento: `a, b, c = (1, 2, 3)`.

**Dicionários:** Pares chave-valor. Permitem `dict comprehension`, acesso seguro com `.get()`, iteração com `.items()`, `.keys()` e `.values()`.

**Conjuntos (Sets):** Coleções sem duplicatas. Suportam operações de união (`|`), interseção (`&`), diferença (`-`) e diferença simétrica (`^`).

---

## 3. Orientação a Objetos (POO)

Python é uma linguagem multiparadigma com suporte completo à orientação a objetos. Classes são definidas com `class`, o construtor é o método `__init__` e `self` referencia a instância atual. Os métodos especiais (dunder methods) como `__str__`, `__repr__`, `__len__`, `__eq__` permitem customizar comportamentos nativos dos objetos.

A herança é feita passando a classe pai entre parênteses: `class Filho(Pai)`. Python suporta herança múltipla e usa o MRO (Method Resolution Order) com o algoritmo C3 para resolver conflitos. A função `super()` é usada para chamar métodos da classe pai. O encapsulamento usa convenções: `_atributo` indica uso interno e `__atributo` aplica name mangling.

---

## 4. Programação Funcional e Avançada

Python suporta o paradigma funcional com funções de alta ordem: `map()` aplica uma função a cada elemento, `filter()` filtra por condição e `reduce()` (do módulo `functools`) acumula valores.

Decorators são funções que recebem outra função e retornam uma versão modificada dela. São amplamente usados para logging, autenticação e controle de acesso. A sintaxe `@meu_decorator` acima de uma função é um açúcar sintático para `funcao = meu_decorator(funcao)`.

Generators usam `yield` no lugar de `return` para produzir valores preguiçosamente (lazy evaluation), sem carregar tudo na memória. Isso é ideal para processar grandes volumes de dados. Context Managers (`with`) garantem a execução de código de limpeza (como fechar arquivos) mesmo em caso de exceção.

---

## 5. Módulos e Ecossistema Python

Python possui uma biblioteca padrão rica: `os` e `sys` para interação com o sistema operacional, `math` para funções matemáticas, `datetime` para datas e horas, `collections` para estruturas especializadas (`deque`, `Counter`, `defaultdict`) e `itertools` para iteradores eficientes.

O gerenciamento de pacotes é feito com `pip` e ambientes virtuais com `venv`, isolando dependências por projeto. Para desenvolvimento web e APIs, o **FastAPI** se destaca por sua velocidade e suporte nativo a type hints e validação automática com Pydantic.

---

## 6. Algoritmos e Estruturas de Dados em Python

As estruturas de dados clássicas são implementadas com facilidade em Python. Pilhas usam listas com `.append()` e `.pop()`. Filas usam `collections.deque` com `.appendleft()` e `.pop()` para eficiência O(1). Listas ligadas e árvores binárias são implementadas com classes e referências entre objetos.

Os principais algoritmos de ordenação (Bubble Sort, Merge Sort, Quick Sort) podem ser implementados do zero para fins didáticos, mas a função nativa `sorted()` e o método `.sort()` usam o Timsort, um algoritmo híbrido altamente otimizado. A busca binária é implementada facilmente com o módulo `bisect` para listas ordenadas.
