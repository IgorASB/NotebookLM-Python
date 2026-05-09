# 📋 Prompts Testados — Python

Coleção de prompts testados com suas respectivas respostas geradas pelo NotebookLM, organizados para referência e estudo.

---

## Prompt 1 — Diferença entre Lista, Tupla e Dicionário

### 🔹 Pergunta

> Qual a diferença entre lista, tupla e dicionário em Python? Crie uma tabela resumo e um exemplo de uso de cada.

### 🔹 Resposta

As três são estruturas de dados nativas do Python, mas com características e usos distintos.

A **lista** é mutável e ordenada. Você pode adicionar, remover e alterar seus elementos a qualquer momento. É a estrutura mais versátil para coleções de itens do mesmo tipo. A **tupla** é imutável e ordenada. Uma vez criada, seus elementos não podem ser alterados. Isso a torna mais eficiente em memória e adequada para dados que representam um registro fixo. O **dicionário** é mutável e mapeado por chave-valor. Desde o Python 3.7, mantém a ordem de inserção e é ideal para representar entidades com atributos nomeados.

### Tabela Resumo

| Estrutura | Mutável | Ordenada | Indexação | Uso Ideal |
| :--- | :---: | :---: | :--- | :--- |
| **Lista** | ✅ Sim | ✅ Sim | Por índice numérico | Coleção de itens do mesmo tipo |
| **Tupla** | ❌ Não | ✅ Sim | Por índice numérico | Dados fixos, retorno de funções |
| **Dicionário** | ✅ Sim | ✅ Sim* | Por chave | Representar objetos com atributos |

*Ordenado por inserção desde Python 3.7.

```python
# Lista — coleção de notas de um aluno
notas = [8.5, 9.0, 7.5, 10.0]
notas.append(9.5)
print(f"Média: {sum(notas) / len(notas):.2f}")

# Tupla — coordenadas geográficas (imutáveis)
localizacao = (-16.6869, -49.2648)  # Goiânia
lat, lon = localizacao
print(f"Latitude: {lat}, Longitude: {lon}")

# Dicionário — dados de um usuário
usuario = {"nome": "Igor", "curso": "Ciência da Computação", "periodo": 3}
print(f"Aluno: {usuario['nome']} — {usuario['curso']}")
```

---

## Prompt 2 — Como Funcionam os Decorators

### 🔹 Pergunta

> O que são decorators em Python? Como criar um decorator personalizado? Mostre um exemplo prático.

### 🔹 Resposta

Um **decorator** é uma função que recebe outra função como argumento, adiciona algum comportamento a ela e retorna uma nova função. É um padrão que segue o princípio de **composição de funções**: em vez de modificar o código original, você envolve a função com uma camada extra de lógica.

A sintaxe `@meu_decorator` acima de uma função é um açúcar sintático. `@meu_decorator def funcao():` é equivalente a escrever `funcao = meu_decorator(funcao)` após a definição.

O uso mais correto é combinar decorators com `@functools.wraps`, que preserva o nome e a docstring da função original, evitando que a função decorada "perca sua identidade".

```python
import functools
import time

def medir_tempo(func):
    """Decorator que mede o tempo de execução de uma função."""
    @functools.wraps(func)  # Preserva nome e docstring da função original
    def wrapper(*args, **kwargs):
        inicio = time.perf_counter()
        resultado = func(*args, **kwargs)  # Chama a função original
        fim = time.perf_counter()
        print(f"⏱️ {func.__name__!r} executou em {fim - inicio:.4f}s")
        return resultado
    return wrapper

@medir_tempo
def calcular_soma(n: int) -> int:
    """Soma todos os números de 0 até n."""
    return sum(range(n))

# Uso
resultado = calcular_soma(1_000_000)
print(f"Resultado: {resultado}")
# Saída: ⏱️ 'calcular_soma' executou em 0.0312s
#        Resultado: 499999500000
```

---

## Prompt 3 — Generators e a Palavra-chave yield

### 🔹 Pergunta

> O que é um generator em Python? Qual a diferença entre usar `return` e `yield`? Quando usar generators?

### 🔹 Resposta

Um **generator** é uma função especial que, ao invés de calcular todos os valores de uma vez e retorná-los em uma lista, produz um valor de cada vez sob demanda. Isso é chamado de **lazy evaluation** (avaliação preguiçosa). O Python "pausa" a execução da função no ponto do `yield`, retorna o valor ao chamador e retoma a execução a partir daí na próxima chamada.

A principal vantagem é a **eficiência de memória**: um generator que produz 1 milhão de números não ocupa espaço para todos eles de uma vez — ele processa um por vez. Isso é ideal para processar arquivos grandes, streams de dados ou sequências infinitas.

```python
# Comparação: lista vs generator

# Lista — carrega TUDO na memória de uma vez
def quadrados_lista(n):
    return [x**2 for x in range(n)]

# Generator — produz um valor de cada vez, sob demanda
def quadrados_generator(n):
    for x in range(n):
        yield x**2  # Pausa aqui, retorna x**2, retoma na próxima iteração

# Uso prático: processando 10 milhões de números
import sys

lista = quadrados_lista(10_000_000)
gen = quadrados_generator(10_000_000)

print(f"Tamanho da lista:     {sys.getsizeof(lista):,} bytes")
print(f"Tamanho do generator: {sys.getsizeof(gen):,} bytes")
# Saída: Tamanho da lista:     81,528,048 bytes
#        Tamanho do generator:         104 bytes

# Ambos são iteráveis — usados da mesma forma
for quadrado in quadrados_generator(5):
    print(quadrado)  # 0, 1, 4, 9, 16
```
