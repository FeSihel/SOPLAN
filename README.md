# Dev-Soplan IDE

Uma IDE web minimalista e responsiva inspirada no clássico Dev-C++, criada para escrever, executar e salvar programas na linguagem **SOPLAN** (`.soup`). Tudo roda diretamente no navegador, sem necessidade de instalação.

---

## Sobre a Linguagem (`SOPLAN.soup`)

A **SOPLAN** (Sleep Oriented Language) é uma linguagem de programação didática e simplificada, projetada para focar na exclusivamente na lógica. Inspirada na sintaxe de Python.<br>
Os programas criado em SOPLAN, usam a extensão .soup (cujo significado é sopa). <br>
Confira o artigo na esolangs wiki <a href="https://esolangs.org/wiki/SOPLAN">Aqui</a>.

### Sintaxe

#### 1. Comentários

Tudo o que estiver entre colchetes `[ ]` é ignorado pelo interpretador.

```text
[Isto é um comentário]
```

#### 2. Variáveis

Atribuição direta com o sinal de igual (`=`). Suporta números e textos (strings).

```text
a = 10
nome = "Soplan"
b = a + 5 * (2 - 1)
```

#### 3. Entrada e Saída

* **Entrada (`>`):** Pausa a execução e aguarda o usuário digitar um valor no console.
* **Saída (`<`):** Exibe o valor de uma variável, expressão ou texto no console.

```text
< "Digite um número:"
> num
< num
```

#### 4. Operadores

* **Matemática:** `+` (soma), `-` (subtração), `*` (multiplicação), `/` (divisão), `%` (resto da divisão / módulo)
* **Comparação:** `=` (igual), `!=` (diferente), `<` (menor), `>` (maior), `<=` (menor ou igual), `>=` (maior ou igual)

#### 5. Estruturas de Controle (baseadas em indentação)

Use espaços ou a tecla `Tab` para definir os blocos de código.

**Condicional `if` / `else`:**

```text
if resto = 0
    < "O número digitado é PAR!"
else
    < "O número digitado é ÍMPAR!"
```

**Laço de repetição `while`:**

```text
contador = 1
while contador <= 5
    < contador
    contador = contador + 1
```

---

## Recursos da IDE

* **Editor de Código:**
  * Numeração de linhas alinhada e sem quebra automática (`wrap="off"`).
  * Indicador de posição do cursor (`Linha X, Coluna Y`).
  * Ligaduras de fonte desativadas para exibir `!=`, `<=` e `>=` literalmente.
  * Suporte a indentação com a tecla `Tab`.
* **Console Interativo:**
  * Exibe saídas, mensagens de status, erros com número da linha e histórico de entradas.
  * Entrada assíncrona integrada com campo de texto e botão **Enviar**.
  * Proteção contra loops infinitos (limite de 100.000 iterações por laço).
* **Layout Flexível e Responsivo:**
  * Botão **Console: Embaixo / Ao lado** para alternar entre layout vertical e horizontal.
  * Divisória redimensionável (suporte a mouse e toque) entre o Editor e o Console.
* **Gerenciamento de Arquivos:**
  * **Novo:** Inicia um novo arquivo `.soup`.
  * **Abrir (.soup):** Carrega arquivos `.soup` ou `.txt` do computador.
  * **Salvar (.soup):** Faz o download do código atual.
* **Guia Rápido:** Modal integrado com consulta rápida à sintaxe da linguagem.

---

## Atalhos de Teclado

| Atalho | Ação |
| :--- | :--- |
| `F5` | Executar o código |
| `Ctrl + S` | Salvar o arquivo `.soup` |
| `Tab` | Inserir indentação (4 espaços) |
| `Esc` | Fechar o modal do Guia Rápido |
| `ctrl + z` | Desfaz alterações

---

## Como Usar

1. Abra <a href="https://fesihel.github.io/SOPLAN/"> essa IDE </a>.
2. Escreva seu código **soplan** no editor (ou teste o exemplo já carregado).
3. Clique em **Executar (F5)** ou pressione `F5` para rodar o programa.
4. Interaja pelo console quando o programa solicitar entradas (`>`).
5. Clique em **Salvar (.soup)** para baixar o seu programa.
