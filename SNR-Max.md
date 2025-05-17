# 🔊 Calculadora SNR Máximo

Esta funcionalidade permite calcular o **SNR máximo teórico** (Signal-to-Noise Ratio) de um conversor analógico-digital (ADC), com base no número de bits de resolução.

---

## 📥 Entrada

- **Número de bits (n)** do ADC

---

## 🧮 Fórmula

O SNR máximo é calculado por:

\[
SNR_{\text{max}} = 6.02 \cdot n + 1.76 \text{ dB}
\]

---

## 📋 Saída

Exibe diretamente o valor de SNR máximo em decibéis (dB), com uma breve explicação.

Exemplo:
```
Number of bits: 10
SNR max = 61.96 dB
```

---

## 🧠 Notas

- Esta fórmula assume um conversor ideal com apenas ruído de quantização.
- Não considera jitter ou outros tipos de ruído.
- Útil para comparação com SNR real e verificação da eficiência do ADC.

---