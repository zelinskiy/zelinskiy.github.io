+++
title = "Hello, Blog!"
date = 2026-12-01
+++

Текст на кириллице отображается тем же моноширинным шрифтом `Courier New`.

Inline math: $\forall x \in \mathbb{N},\ x + 0 = x$.

$$
\int_{-\infty}^{\infty} e^{-x^2}\,dx = \sqrt{\pi}
$$

{{< figure src="../img/yoneda.png" caption="Yoneda's lemma" />}}

<!-- ![Yoneda's lemma](../img/yoneda.png) -->

```haskell
fibs :: [Integer]
fibs = 0 : 1 : zipWith (+) fibs (tail fibs)
```


```lean
def main : IO Unit := IO.println "Hello, world!"
```


