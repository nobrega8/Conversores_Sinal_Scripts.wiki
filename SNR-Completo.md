# 🎛️ Calculadora SNR Completa

Esta funcionalidade permite calcular o **SNR real** ou o **número de bits necessário** para atingir um SNR desejado, considerando também o efeito do **jitter temporal**.

---

## 📥 Entradas

O utilizador escolhe entre duas opções:

1. Calcular **SNR** dado o número de bits
2. Calcular **número de bits (n)** dado o SNR

Para ambas as opções, são requeridos os seguintes dados:

- **Vin**: tensão de entrada (V)
- **Vref**: tensão de referência do ADC (V)
- **Fin**: frequência do sinal de entrada (MHz)
- **Jitter**: valor do jitter (ps)

---

## 🧮 Cálculos

### 🔹 Vin RMS

\[
Vin_{RMS} = \frac{Vin}{\sqrt{2}}
\]

### 🔹 VNQ RMS (ruído de quantização)

\[
VNQ_{RMS} = \frac{V_{LSB}}{\sqrt{12}}, \quad V_{LSB} = \frac{V_{ref}}{2^n}
\]

### 🔹 Vjitter RMS

\[
V_{jitter} = Vin_{RMS} \cdot 2 \pi f_{in} t_{jitter}
\]

---

### 🔸 Se o utilizador escolheu calcular SNR:

\[
SNR = 10 \cdot \log_{10}\left(\frac{Vin_{RMS}^2}{VNQ_{RMS}^2 + V_{jitter}^2}\right)
\]

---

### 🔸 Se o utilizador escolheu calcular número de bits:

1. Converte SNR para escala linear:

\[
SNR_{linear} = 10^{SNR/10}
\]

2. Calcula VNQ máximo permitido:

\[
VNQ_{RMS,max} = \sqrt{\frac{Vin_{RMS}^2}{SNR_{linear}} - V_{jitter}^2}
\]

3. Calcula LSB necessário:

\[
V_{LSB} = VNQ_{RMS,max} \cdot \sqrt{12}
\]

4. Calcula número de bits necessário:

\[
n = \lceil \log_2\left(\frac{V_{ref}}{V_{LSB}}\right) \rceil
\]

---

## 📋 Saída

Dependendo da opção escolhida, o programa imprime:

- Valor de **SNR** em dB  
  ou  
- Número de **bits necessários** (arredondado) e o SNR real que será atingido com esse valor

---

## ⚠️ Avisos

- Se o jitter for elevado demais, o SNR pedido pode ser impossível de atingir.
- O programa avisa se o limite imposto pelo jitter for inferior ao SNR desejado.

---

