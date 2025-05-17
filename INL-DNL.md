# 🧮 Calculadora INL/DNL

Esta funcionalidade permite calcular os valores de **INL (Integral Non-Linearity)** e **DNL (Differential Non-Linearity)** com base em entradas binárias e tensões de saída de um conversor ADC.

---

## 📥 Entradas

O programa solicita os seguintes dados ao utilizador:

- **Número de bits (n)** do ADC
- **Vout_min** e **Vout_max** – tensão mínima e máxima do conversor
- Lista de entradas com:
  - Código binário (com `n` bits)
  - Valor de saída correspondente (**Vout**)

---

## 🧮 Cálculos

### 🔹 VlsbReal

Calculado por:

\[
V_{LSB\_Real} = \frac{V_{out\_max} - V_{out\_min}}{2^n - 1}
\]

---

### 🔹 INL

Para cada entrada:

\[
INL = \frac{V_{out} - n \cdot V_{LSB\_Real} - V_{out\_min}}{V_{LSB\_Real}}
\]

Onde `n` é o valor decimal do código binário.

---

### 🔹 DNL

Para códigos binários consecutivos:

\[
DNL = \frac{V_{out}(n) - V_{out}(n-1)}{V_{LSB\_Real}} - 1
\]

---

### 🔹 Linearidade

Calculada a partir do intervalo dos valores de INL:

\[
\text{Linearidade (bits)} = n - \log_2(INL_{max} - INL_{min})
\]

Se o intervalo for inválido, devolve "N/A".

---

## 📋 Saída

O programa imprime uma tabela com:

- Código binário
- Valor decimal
- Vout
- INL
- DNL

Exemplo:
```
No. Bits  Dec  Vout   INL      DNL
-------------------------------
1 00000   0   0.000   0.0      nepia
2 00001   1   0.105   -0.02    -0.05
...
```

Ao final, também imprime:

```
Linearity = 4.87 bits
Formula: nbits-log_2(INLmax-INLmin)
```

---

## 💡 Notas

- Os primeiros valores de DNL e INL podem aparecer como `"nepia"` ou `"Drena n Bazofa"` se forem inválidos.
- Os resultados são arredondados a 6 casas decimais.
- Garante que os códigos binários estejam em ordem crescente para obter DNLs corretos.

---
