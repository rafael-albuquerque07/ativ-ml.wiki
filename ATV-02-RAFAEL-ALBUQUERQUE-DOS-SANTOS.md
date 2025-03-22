# Atividade 02 (ATIV-02) - Básico em Machine Learning

## Parte 1: Algoritmos básicos de programação em linguagem Python

### 1. Escreva uma função que receba uma lista de números e retorne outra lista com os números ímpares.

Para resolver esse problema, criei uma função que percorre a lista de entrada e filtra apenas os números que têm resto diferente de zero quando divididos por 2 (ou seja, os ímpares):

```python
def obter_impares(lista):
    """
    Recebe uma lista de números e retorna apenas os ímpares.
    """
    return [numero for numero in lista if numero % 2 != 0]

# Exemplo de uso
numeros = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
print(f"Lista original: {numeros}")
print(f"Apenas ímpares: {obter_impares(numeros)}")
```

Utilizo uma list comprehension, que é uma forma concisa e eficiente de criar listas em Python. A expressão verifica se o resto da divisão por 2 é diferente de zero, e caso seja, inclui o número na nova lista.

### 2. Escreva uma função que receba uma lista de números e retorne outra lista com os números primos presentes.

Para esta solução, primeiro criei uma função auxiliar `eh_primo()` que verifica se um número é primo, e depois a função principal que aplica esse teste a cada elemento da lista:

```python
def eh_primo(numero):
    """
    Verifica se um número é primo.
    """
    if numero < 2:
        return False
    
    for i in range(2, int(numero**0.5) + 1):
        if numero % i == 0:
            return False
    
    return True

def obter_primos(lista):
    """
    Filtra os números primos de uma lista.
    """
    return [numero for numero in lista if eh_primo(numero)]

# Exemplo
numeros = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11]
print(f"Números primos na lista: {obter_primos(numeros)}")
```

Na função `eh_primo()`, otimizei o algoritmo verificando divisibilidade apenas até a raiz quadrada do número, o que reduz significativamente o tempo de processamento para números grandes.

### 3. Escreva uma função que receba duas listas e retorne outra lista com os elementos que estão presentes em apenas uma das listas.

Para encontrar elementos presentes em apenas uma das listas, implementei uma solução usando a diferença simétrica de conjuntos:

```python
def elementos_unicos(lista1, lista2):
    """
    Retorna elementos que aparecem em apenas uma das listas.
    """
    conjunto1 = set(lista1)
    conjunto2 = set(lista2)
    
    diferenca_simetrica = conjunto1.symmetric_difference(conjunto2)
    
    return list(diferenca_simetrica)

# Exemplo
lista1 = [1, 2, 3, 4, 5]
lista2 = [4, 5, 6, 7, 8]
print(f"Elementos presentes em apenas uma lista: {elementos_unicos(lista1, lista2)}")
```

Convertendo as listas para conjuntos (sets), posso usar a operação de diferença simétrica que é exatamente o que a questão pede. Esta abordagem também é eficiente para listas grandes, pois as operações com conjuntos têm complexidade O(1) para verificação de membros.

### 4. Dada uma lista de números inteiros, escreva uma função para encontrar o segundo maior valor na lista.

Desenvolvi duas abordagens diferentes para este problema:

```python
def segundo_maior(lista):
    """
    Encontra o segundo maior valor em uma lista.
    """
    if len(lista) < 2:
        raise ValueError("A lista precisa ter pelo menos 2 elementos")
    
    # Ordenar a lista (removendo duplicatas) e pegar o penúltimo elemento
    numeros_distintos = sorted(set(lista))
    if len(numeros_distintos) < 2:
        raise ValueError("A lista precisa ter pelo menos 2 valores distintos")
    
    return numeros_distintos[-2]

# Abordagem alternativa sem ordenação completa
def segundo_maior_alternativo(lista):
    """
    Encontra o segundo maior valor sem ordenar toda a lista.
    """
    if len(lista) < 2:
        raise ValueError("A lista precisa ter pelo menos 2 elementos")
    
    maior = segundo_maior = float('-inf')
    
    for num in lista:
        if num > maior:
            segundo_maior = maior
            maior = num
        elif num > segundo_maior and num != maior:
            segundo_maior = num
    
    if segundo_maior == float('-inf'):
        raise ValueError("Não existe segundo maior valor na lista")
    
    return segundo_maior

# Exemplo
numeros = [7, 1, 9, 5, 9, 3, 8, 2]
print(f"Segundo maior valor: {segundo_maior(numeros)}")
```

Na primeira implementação, usei `set()` para remover duplicatas e `sorted()` para ordenar, tornando a solução mais concisa. 

Na segunda abordagem, fiz uma única passagem pela lista, mantendo registro dos dois maiores valores encontrados. Esta versão é mais eficiente para listas muito grandes, pois tem complexidade O(n) em vez de O(n log n) da solução com ordenação.

### 5. Crie uma função que receba uma lista de tuplas, cada uma contendo o nome e a idade de uma pessoa, e retorne a lista ordenada pelo nome das pessoas em ordem alfabética.

Implementei uma função que utiliza o parâmetro `key` da função `sorted()` para especificar que a ordenação deve ser feita pelo primeiro elemento de cada tupla (o nome):

```python
def ordenar_por_nome(lista_pessoas):
    """
    Ordena uma lista de tuplas (nome, idade) pelo nome em ordem alfabética.
    """
    return sorted(lista_pessoas, key=lambda pessoa: pessoa[0])

# Exemplo
pessoas = [
    ("Maria", 25),
    ("João", 30),
    ("Ana", 22),
    ("Carlos", 35),
    ("Pedro", 28)
]

print("Lista ordenada por nome:")
for pessoa in ordenar_por_nome(pessoas):
    print(f"{pessoa[0]}, {pessoa[1]} anos")
```

Utilizei uma função lambda como chave de ordenação, o que torna o código mais limpo e legível. A função `sorted()` retorna uma nova lista ordenada sem modificar a original, o que é útil quando precisamos manter os dados originais.

## Parte 2: Visualização e análise de dados

### 6. Observe os espaços sublinhados e complete o código.

```python
import matplotlib.pyplot as plt
import numpy as np

fig, axs = plt.subplots(ncols=2, nrows=2, figsize=(5.5, 3.5),
 layout="constrained")
for row in range(2):
 for col in range(2):
 axs[row, col].annotate(f'axs[{row}, {col}]', (0.5, 0.5),
 transform=axs[row, col].transAxes,
 ha='center', va='center', fontsize=18,
 color='darkgrey')
fig.suptitle('plt.subplots()')
```

Neste código, completei:
- `matplotlib.pyplot` como a biblioteca para visualização
- `numpy` como a biblioteca para operações numéricas
- `row` e `col` como as variáveis de iteração nos loops
- `fontsize` como o parâmetro que controla o tamanho da fonte
- `plt.subplots()` como o método que está sendo ilustrado no título

O código cria uma grade 2x2 de subplots e adiciona texto em cada um, indicando suas coordenadas na grade.

### 7. Observe os espaços sublinhados e complete o código.

```python
import numpy as np
import matplotlib as mpl
import matplotlib.pyplot as plt

x = np.linspace(-2 * np.pi, 2 * np.pi, 100)
y = np.sin(x)
fig, ax = plt.subplots()
ax.plot(x, y)
```

Neste código, completei:
- `matplotlib` importado como `mpl`
- `matplotlib.pyplot` importado como `plt`
- `linspace` para criar um array de pontos igualmente espaçados
- `sin` para calcular o seno de cada valor em x
- `fig, ax` como as variáveis que recebem os objetos figura e eixo
- `plot` como o método que desenha a linha do gráfico

Este código cria um gráfico simples da função seno no intervalo de -2π a 2π.

### 8. Utilizando pandas, como realizar a leitura de um arquivo CSV em um DataFrame e exibir as primeiras linhas?

Para ler um arquivo CSV em um DataFrame do pandas e visualizar suas primeiras linhas, utilizo o seguinte código:

```python
import pandas as pd

# Leitura básica de um CSV
df = pd.read_csv('caminho/para/arquivo.csv')

# Visualizar as primeiras 5 linhas (padrão)
print(df.head())

# Se quiser ver mais ou menos linhas
print(df.head(10))  # Primeiras 10 linhas
```

Posso também personalizar a leitura com diversos parâmetros:

```python
# Leitura com parâmetros adicionais
df = pd.read_csv('caminho/para/arquivo.csv',
                sep=',',            # Separador de colunas
                header=0,           # Linha que contém os cabeçalhos
                encoding='utf-8',   # Codificação do arquivo
                index_col=0,        # Coluna a ser usada como índice
                na_values=['NA', 'N/A'])  # Valores a considerar como NaN
```

Além de `head()`, posso usar outras funções para explorar o DataFrame:

```python
# Informações gerais sobre o DataFrame
print(df.info())

# Estatísticas descritivas das colunas numéricas
print(df.describe())

# Verificar dimensões (linhas, colunas)
print(f"Dimensões do DataFrame: {df.shape}")
```

O método `head()` é particularmente útil para uma verificação rápida da estrutura do DataFrame sem sobrecarregar a saída, especialmente quando lidamos com grandes conjuntos de dados.

### 9. Utilizando pandas, como selecionar uma coluna específica e filtrar linhas em um "DataFrame" com base em uma condição?

Para selecionar colunas específicas e filtrar dados em um DataFrame, utilizo as seguintes técnicas:

```python
import pandas as pd

# Supondo que já tenho um DataFrame chamado 'df'

# Seleção de uma coluna
coluna_idade = df['idade']  # Retorna uma Series
# ou
coluna_idade = df.idade  # Alternativa mais concisa (só funciona para nomes sem espaços)

# Seleção de múltiplas colunas
colunas_especificas = df[['nome', 'idade', 'salario']]  # Retorna um DataFrame

# Filtragem básica com uma condição
# Pessoas com idade acima de 30
maiores_30 = df[df['idade'] > 30]

# Filtragem com múltiplas condições
# Pessoas com idade entre 25 e 40 e salário acima de 4000
filtro = (df['idade'] >= 25) & (df['idade'] <= 40) & (df['salario'] > 4000)
resultado = df[filtro]

# Método alternativo usando query (mais legível)
resultado = df.query('idade >= 25 and idade <= 40 and salario > 4000')

# Combinando seleção de colunas e filtragem
# Nome e salário de pessoas do departamento de TI
ti_nomes_salarios = df.loc[df['departamento'] == 'TI', ['nome', 'salario']]
```

Percebo que o pandas oferece uma sintaxe bastante intuitiva e flexível para manipulação de dados. Os operadores lógicos (`&` para AND, `|` para OR, `~` para NOT) permitem criar expressões complexas de filtragem, e o método `.loc[]` facilita a seleção simultânea de linhas e colunas específicas.

Para condições mais complexas, o método `query()` proporciona uma sintaxe mais legível, o que é útil para manter o código mais organizado.

### 10. Utilizando pandas, como lidar com valores ausentes (NaN) em um DataFrame?

Para gerenciar valores ausentes em um DataFrame, implemento as seguintes estratégias:

```python
import pandas as pd
import numpy as np

# Supondo que tenho um DataFrame 'df' com valores ausentes

# 1. Identificação de valores ausentes
# Verificar onde estão os valores NaN
valores_ausentes = df.isna()  # Retorna matriz booleana

# Contagem de NaN por coluna
contagem_na = df.isna().sum() 
print(f"Valores ausentes por coluna:\n{contagem_na}")

# Porcentagem de valores ausentes
porcentagem_na = df.isna().mean() * 100
print(f"Porcentagem de valores ausentes:\n{porcentagem_na}")

# 2. Remoção de linhas ou colunas com NaN
# Remover linhas com qualquer valor ausente
df_sem_na = df.dropna()

# Remover linhas apenas se todas as colunas tiverem NaN
df_sem_linhas_vazias = df.dropna(how='all') 

# Remover colunas com valores ausentes
df_sem_colunas_na = df.dropna(axis=1)

# 3. Preenchimento de valores ausentes
# Preencher com valor específico
df_preenchido = df.fillna(0)  # Todos os NaN viram 0

# Preencher com valores diferentes por coluna
df_preenchido = df.fillna({
    'idade': df['idade'].median(),  # Mediana para idade
    'salario': df['salario'].mean(),  # Média para salário
    'departamento': 'Não informado'  # Valor constante para texto
})

# Preencher usando valores vizinhos
df_preenchido_ffill = df.fillna(method='ffill')  # Usa o valor anterior
df_preenchido_bfill = df.fillna(method='bfill')  # Usa o próximo valor

# Interpolação (útil para séries temporais)
df_interpolado = df.interpolate()
```

Minha abordagem para decidir como tratar valores ausentes depende do contexto:

- Se há poucos valores ausentes, remover as linhas pode ser a solução mais simples
- Para colunas numéricas, substituir por média/mediana/moda preserva as características estatísticas
- Para dados categóricos, posso criar uma categoria "desconhecido" ou usar o valor mais frequente
- Em séries temporais, a interpolação ou preenchimento forward/backward é mais adequado
- Às vezes, criar uma coluna adicional indicando que o valor estava ausente pode ser útil para o modelo

O tratamento adequado de valores ausentes é crucial, pois a maioria dos algoritmos de machine learning não consegue lidar diretamente com NaN, e diferentes estratégias de preenchimento podem impactar significativamente os resultados do modelo.