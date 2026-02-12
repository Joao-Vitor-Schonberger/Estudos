Aqui está um resumo completo e otimizado para o Obsidian, utilizando a sintaxe do `obsidian-latex-suite`.

---

# 📐 Áreas de um Triângulo

### 1. Fórmula Geral (Base e Altura)

A forma mais comum, usada quando se conhece a base e a altura perpendicular.

$$A = \frac{b \cdot h}{2}$$

### 2. Trigonometria (Lados e Ângulo)

Utilizada quando você conhece dois lados e o ângulo entre eles ($\theta$).

$$A = \frac{a \cdot b \cdot \sin(\theta)}{2}$$

### 3. Fórmula de Heron

Ideal para quando você conhece apenas as medidas dos três lados ($a, b, c$).

Primeiro, calcula-se o semiperímetro ($s$):

$$s = \frac{a + b + c}{2}$$

Depois, aplica-se a fórmula:

$$A = \sqrt{s(s-a)(s-b)(s-c)}$$

### 4. Raio da Circunferência Inscrita

Relaciona a área com o raio ($r$) do círculo dentro do triângulo.

$$A = s \cdot r$$

_(Onde $s$ é o semiperímetro)_

### 5. Raio da Circunferência Circunscrita

Relaciona a área com o raio ($R$) do círculo que passa pelos vértices.

$$A = \frac{a \cdot b \cdot c}{4R}$$

### 6. Geometria Analítica (Coordenadas)

Se os vértices são $A(x_A, y_A)$, $B(x_B, y_B)$ e $C(x_C, y_C)$, a área é metade do módulo do determinante $D$:

$$A = \frac{1}{2} |D|$$

Onde:

$$D = \begin{vmatrix} x_A & y_A & 1 \\ x_B & y_B & 1 \\ x_C & y_C & 1 \end{vmatrix}$$

### 7. Triângulo Equilátero

Fórmula simplificada para triângulos com todos os lados iguais ($l$).

$$A = \frac{l^2 \sqrt{3}}{4}$$