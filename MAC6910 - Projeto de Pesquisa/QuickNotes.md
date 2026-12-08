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
- $\mathfrak{T}_{\max}^{-} = (\Theta^{-}, \triangleleft)$
- $C \subset \mathbb{P}$ conjunto conexo em $I^{-}$
- $b = \supremo{\le}I^{-}(C)$ - maior nivel de cinza no conjunto conexo $C$
- $a \in \mathbb{V}, \ a < \infimo{\le}I^{-}(C)$

A imagem $I^{+}$ é definida como:

$$\begin{array}{|llll}
   I^{+} : & \mathbb{P} & \rightarrow & \mathbb{V}  \\
           & x \in \mathbb{P} \setminus C & \rightarrow & I^{-}(x) \\
           & x \in C & \rightarrow & a
\end{array}$$

Ou similarmente: seja $\psi: \mathbb{V}^{\mathbb{P}} \to \mathbb{V}$ um operador anti-extensivo tal que

$$
I^{+} = \psi(I) = 
\begin{cases}
    I(x) & \text{se } x \notin C\\
    a & \text{se } x \in C
\end{cases}
$$

## Caracterização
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
- $v \in \rrbracket b, \top\rrbracket$ -- $\Lambda_{v}^{+} = \Lambda_{v}^{-}$



### Análise dos nós afetados
Os nós que são afetados por essa transformação são portanto:
- Os nós no intervalo $\llbracket a, b \rrbracket$
- Os nós que contém a região $C$

- $\Gamma^{-} = \{X \in \Theta^{-}_{\llbracket a, b \rrbracket} : \mathscr{C}(X \cup C)\}$

![](MTAE1.png)
![](MTAE2.png)

