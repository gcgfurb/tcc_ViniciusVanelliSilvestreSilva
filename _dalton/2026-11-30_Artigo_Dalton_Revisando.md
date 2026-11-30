



===== Dúvidas ===

Seção 2.1 — gerenciamento de memória em Rust: chamar o gerenciamento de memória de Rust de “manual, como C e C++” pode induzir a erro. Rust não exige que o programador libere memória manualmente como em C; usa ownership e regras verificadas pelo compilador, com liberação automática quando o valor sai de escopo.

Seção 2.2 — projeção em perspectiva: “dividir as coordenadas pela distância à câmera” é uma simplificação. Na formulação usual, a divisão é pelas coordenadas homogêneas após a transformação de projeção, por um valor \(w\) relacionado à profundidade conforme a matriz adotada. Convém também evitar sugerir que o recorte apenas descarta vértices: ao cruzar um plano, ele calcula novos vértices de interseção — algo que o texto descreve ao apresentar Sutherland–Hodgman.

Seção 2.4 — modelo glTF e iluminação: o trecho aproxima o modelo metálico‑rugoso do glTF ao modelo de Blinn–Phong ao dizer que a rugosidade “dá o expoente especular”. No modelo glTF, a rugosidade parametriza a largura da resposta especular de uma BRDF de microfacetas; a implementação de referência usa GGX. Além disso, Fresnel não é simplesmente uma divisão universal entre luz refletida e transmitida: para dielétricos, a especificação descreve uma combinação ponderada de componentes especular e difusa; para metais, o modelo usa reflexão especular colorida.