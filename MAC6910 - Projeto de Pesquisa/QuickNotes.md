<!-->
DEFINIÇÃO DE FUNCOES
 -->

$$
\newcommand{\supremo}[1]{\bigvee^{#1}}
\newcommand{\infimo}[1]{\bigwedge^{#1}}
\newcommand{\maximal}[1]{\nabla^{#1}}
\newcommand{\minimal}[1]{\Delta^{#1}}
$$
<!-->
ARQUIVO COMECA AQUI
 -->

# Quick Notes
O intuito desse arquivo é colocar notas rápidas para apresentar na reunião o que foi desenvolvido e também colocar uma primeira
formalização do algoritmo que atualiza a árvore sob uma transformação anti-extensiva

## Formalização 
- $\mathbb{P}$ - conjunto de pixels
- $\mathbb{V}$ - valores de nível de cinza
- $I^{-}: \mathbb{P} \to \mathbb{V}$ imagem antes de sofrer transformação anti-extensiva
- $\Theta$ - conjunto de todas as componentes conexas
- $\triangleleft$ é o diagrama de hasse sob o poset $\subseteq$
- $\mathfrak{T}_{\max}^{-} = (\Theta_{\min}^{-}, \triangleleft)$
- $C \subset \mathbb{P}$ conjunto conexo
- $b = \supremo{\le}I^{-}(C)$ - maior nivel de cinza no conjunto conexo $C$
- $a \in \mathbb{V}, \ a < \infimo{\le}I^{-}(C)$

A imagem $I^{+}$ é definida como:

$$\begin{array}{|llll}
   I^{+} : & \mathbb{P} & \rightarrow & \mathbb{V}  \\
           & x \in \mathbb{P} \setminus C & \rightarrow & I^{-}(x) \\
           & x \in C & \rightarrow & a
\end{array}$$

Ou similarmente: seja $\psi: 2^{\mathbb{P}} \to \mathbb{V}$ um operador tal que

$$
I^{+} = \psi(I) = 
\begin{cases}
    I(x) & \text{se } x \notin C\\
    a & \text{se } x \in C
\end{cases}
$$