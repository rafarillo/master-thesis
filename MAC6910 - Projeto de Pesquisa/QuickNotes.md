<!--
DEFINIÇÃO DE FUNCOES
 -->

$$
\newcommand{\supremo}[1]{\bigvee^{#1}}
\newcommand{\infimo}[1]{\bigwedge^{#1}}
\newcommand{\maximal}[1]{\nabla^{#1}}
\newcommand{\minimal}[1]{\Delta^{#1}}
$$
<!--
ARQUIVO COMECA AQUI
 -->

# Quick Notes
O intuito desse arquivo é colocar notas rápidas para apresentar na reunião o que foi desenvolvido e também colocar uma primeira
formalização do algoritmo que atualiza a árvore sob uma transformação anti-extensiva

## Formalização
- $\infimo{\preceq} A$ - ínfimo para um conjunto $A$
- $\supremo{\preceq} A$ - supremo para um conjunto $A$  
- $\mathbb{P}$ - conjunto de pixels
- $\mathbb{V}$ - valores de nível de cinza
- $\bot$ - menor elemento de $\mathbb{V}$
- $\top$ - maior elemento de $\mathbb{V}$
- $I^{-}: \mathbb{P} \to \mathbb{V}$ imagem antes de sofrer transformação anti-extensiva
- $\Theta$ - conjunto de todas as componentes conexas
- $\triangleleft$ é o diagrama de hasse sob o poset $\subseteq$
- $\mathscr{C}(X)$ - predicado que indica que um conjunto $X$ é conexo
- $\mathbb{I}(X)$ - conjunto de valores de niveis de cinza do conjunto conexo X
- $\mathfrak{T}_{\max}^{-} = (\Theta^{-}, \triangleleft)$ - max-tree de $I^-$
- $C \subset \mathbb{P}$ conjunto conexo em $I^{-}$
- $b = \supremo{\le}I^{-}(C)$ - maior nivel de cinza no conjunto conexo $C$
- $a \in \mathbb{V}, \ a < \infimo{\le}I^{-}(C)$

A imagem $I^{+}$ é definida como:

$$\begin{array}{|llll}
   I^{+} : & \mathbb{P} & \rightarrow & \mathbb{V}  \\
           & x \in \mathbb{P} \setminus C & \rightarrow & I^{-}(x) \\
           & x \in C & \rightarrow & a
\end{array}$$

Ou similarmente: seja $\psi: \mathbb{V}^{\mathbb{P}} \to \mathbb{V}^{\mathbb{P}}$ um operador anti-extensivo tal que

$$
I^{+} = \psi(I) = 
\begin{cases}
    I(x) & \text{se } x \notin C\\
    a & \text{se } x \in C
\end{cases}
$$

## Análises
Fazendo uma análise por limiar podemos conlcuir que:

- $v \in \llbracket \bot, a\llbracket$. Nenhum nó nessa faixa sofre mudança
- $v \in \llbracket a, b\rrbracket$. Alguns nós nessa faixa sofrem mudança
- $v \in \rrbracket b, \top \rrbracket$. Nenhum nó nessa faixa sofre alteração

### Análise por conjunto de limiar
Os conjuntos de pixels para cada limiar é afetado da seguinte forma
- $\Lambda^{-}_{v} = \{x \in \mathbb{P} : I^{-}(x) \ge v\}$
- $\Lambda^{+}_{v} = \{x \in \mathbb{P} : I^{+}(x) \ge v\}$
- $v \in \llbracket \bot, a\rrbracket$ -- $\Lambda_{v}^{+} = \Lambda_{v}^{-}$
- $v \in \rrbracket a, b\rrbracket$ -- $\Lambda_{v}^{+} = \Lambda_{v}^{-}\setminus C$
    - Nessa faixa componentes que antes eram conexas podem se desconectar. Dessa forma criando componentes
- $v \in \rrbracket b, \top\rrbracket$ -- $\Lambda_{v}^{+} = \Lambda_{v}^{-}$



### Análise dos nós afetados
Os nós que são afetados por essa transformação são portanto:
- Os nós no intervalo $\llbracket a, b \rrbracket$
- Os nós que contém a região $C$

- $\Gamma^{-} = \{X \in \Theta^{-}_{\llbracket a, b \rrbracket} : \mathscr{C}(X \cup C)\}$
- $\Gamma^{-}_{v} = \Gamma^- \cap \Theta_v$
---

## Caracterização
**Proposição 1**: Seja $X \in \Theta^{-}$ . Se $X \notin \Gamma^{´}$
então $\Theta^{+}$ com $\rho^+(X) = \rho^-(X)$ e $\mathbb{I}^+(X) = \mathbb{I}^-(X)$ - (proposição 4 do artigo update)

**Propriedade 1**: Seja $v \in \llbracket a, b \rrbracket$ (similar a propriedade 6)

(TODO: Talvez seja necessário refinar essa definição dos $C$ s)

$$C_v^+ = [(\bigcup \Gamma_v^{-}) \setminus C] \in \Theta_v^{+}$$

Definimos que 

$$\Gamma^{+} = \left\{ C_v^{+}\right\}_{v\in \llbracket a, b\rrbracket}$$

será o conjunto dos novos nós criados/modificados na  max-tree atualizada
## Exemplos

### Exemplo 1
![](MTAE1.png)
$a = 4$

$b = 5$

$C = \{5\}$

$\Theta_4^{-} = \left\{ \{ 1, 2, 3, 4, 5, 6 \}, \{8\} , \{10, 11, 12 \}, \{ 14\}\right\}$

$\Theta_5^{-} = \left\{ \{1\}, \{3, 4, 5\},  \{8\} , \{10, 11, 12\}\right\}$


$\Theta_{\llbracket 4, 5 \rrbracket}^{-} = \left\{ \{1\}, \{3, 4, 5\}, \{ 1, 2, 3, 4, 5, 6 \}, \{8\}, \{10, 11, 12\}, \{14\} \right\}$

$\Gamma^{-} = \left\{ \{ 1, 2, 3, 4, 5, 6 \}, \{3, 4, 5\} \right\}$

$\Gamma^{-}_4 = \left\{ \{ 1, 2, 3, 4, 5, 6 \} \right\}$

$\Gamma^{-}_5 = \left\{ \{3, 4, 5 \} \right\}$


$C_4^{+} = \left\{ 1, 2, 3, 4, 6\right\}$

$C_5^{+} = \left\{ 3, 4\right\}$

$\Gamma^{+} = \left\{ \{  1, 2, 3, 4, 6 \}, \{ 3, 4 \} \right\}$

### Exemplo 2
![](MTAE2.png)

$a = 1$

$b = 5$

$C = \left\{ 4, 5, 6, 7 \right\}$

$\Theta^-_1 = \left\{ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11\right\}$

$\Theta^-_2 = \left\{ \{2, 3, 4, 5, 6, 7, 8, 9\}, \{11\} \right\}$

$\Theta^-_3 = \left\{ \{3, 4, 5, 6, 7, 8\} \right\}$

$\Theta^-_4 = \left\{ \{4, 5, 6, 7\} \right\}$

$\Theta^-_5 = \left\{ \{4, 5, 6, 7\} \right\}$

$\Gamma^- = \left\{ \{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11\} , \{2, 3, 4, 5, 6, 7, 8, 9\}, \{3, 4, 5, 6, 7, 8\} , \{4, 5, 6, 7\} \right\}$

$C_1^{+} = \left\{ 0, 1, 2, 3, 8, 9, 10, 11\right\}$

$C_2^{+} = \left\{ 2, 3, 8, 9\right\}$

$C_3^{+} = \left\{3, 8\right\}$

$C_4^{+} = \emptyset$

$C_5^{+} = \emptyset$






### Exemplo 3
![](MTAE3.png)



$a = 1$

$b = 5$

$C = \{5, 6, 7, 8, 9\}$

$\Theta_1^{-} =\left\{ 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14 \right\} $

$\Theta_2^{-} = \left\{ \{1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12\}, \{14\} \right\} $

$\Theta_3^{-} = \left\{ \{1, 2, 3, 4, 5, 6\}, \{8, 9, 10, 11, 12\}, \{14\} \right\}$

$\Theta_4^{-} = \left\{ \{1, 2, 3, 4, 5, 6\}, \{8\}, \{10, 11, 12\}, \{14\} \right\}$

$\Theta_5^{-} = \left\{ \{1\}, \{3, 4, 5\}, \{8\}, \{ 10, 11, 12\}\right\}$


$\Theta_{\llbracket 1, 5 \rrbracket}^{-} = ...$

$\Gamma^{-} = \left\{ \{1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14\},  \{1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12\}, \{1, 2, 3, 4, 5, 6\}, \{8, 9, 10, 11, 12\}, \{1, 2, 3, 4, 5, 6\}, \{8\}, \{10, 11, 12\}, \{3, 4, 5\}\right\}$

$C_1^{+} = \{1, 2, 3, 4, 10, 11, 12, 13, 14\}$

$C_2^{+} = \{1, 2, 3, 4, 10, 11, 12\}$

$C_3^{+} = \{\{1, 2, 3, 4\}, \{10, 11, 12\}\}$

$C_4^{+} = \{\{1, 2, 3, 4\}, \{10, 11, 12\}\}$

$C_5^{+} = \{\{3, 4\}, \{10, 11, 12\}\}$


$\Gamma^{+} = $