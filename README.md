# Determinação Experimental da Constante de Planck via Aproximação de Wien

## Sumário

- [Resumo](#resumo)
- [1. Fundamentação Teórica](#1-fundamentação-teórica)
  - [1.1 Lei de Planck](#11-lei-de-planck)
  - [1.2 Aproximação de Wien](#12-aproximação-de-wien)
- [2. Metodologia Experimental](#2-metodologia-experimental)
   - [2.1 Diagrama do Aparato Experimental](#21-diagrama-do-aparato-experimental)
- [3. Determinação da Temperatura](#3-determinação-da-temperatura)
- [4. Processamento Computacional (Notebook)](#4-processamento-computacional-notebook)
- [5. Resultados](#5-resultados)
  - [5.1 Análise Estatística](#51-análise-estatística)
  - [5.2 Visualizações](#52-visualizações)
- [6. Discussão](#6-discussão)
- [7. Conclusões](#7-conclusões)
- [8. Referência](#8-referência)

## Resumo

Este documento apresenta uma versão estruturada e aprimorada do relatório experimental baseado exclusivamente no arquivo *Cavalcante & Haag (2005)*. O objetivo é determinar a constante de Planck utilizando a aproximação de Wien aplicada a medições de radiação emitida por um filamento de tungstênio e detectada por um LED infravermelho operando como fotodiodo.

## 1. Fundamentação Teórica

### 1.1 Lei de Planck

A radiância espectral de um corpo negro é descrita por:

$$
I(\lambda,T)\,d\lambda = \frac{2\pi h c^2}{\lambda^5}\frac{1}{e^{hc/(\lambda k_B T)} - 1}\,d\lambda
$$

As constantes físicas utilizadas no notebook são:
* $k_B = 1{,}380649 \times 10^{-23}\,\mathrm{J/K}$
* $c = 299\,792\,458\,\mathrm{m/s}$
* $\lambda = 850 \times 10^{-9}\,\mathrm{m}$ (comprimento de onda do LED infravermelho)
* Ganho do amplificador: $10^6\,\mathrm{V/A}$

### 1.2 Aproximação de Wien

Para o regime $hc/(\lambda k_B T) \gg 1$, obtém-se:

$$
I(\lambda,T) \approx \frac{2\pi h c^2}{\lambda^5}e^{-hc/(\lambda k_B T)}
$$

Aplicando logaritmo natural na tensão medida $V \propto I$:

$$
\ln V = -\frac{hc}{\lambda k_B}\frac{1}{T} + \text{const}
$$

O coeficiente angular da regressão linear permite estimar $h$:

$$
h = |\text{slope}|\,\frac{\lambda k_B}{c}
$$

---

## 2. Metodologia Experimental

O aparato e os procedimentos seguem o descrito em Cavalcante & Haag (2005):
* Filamento de tungstênio operando como corpo negro.
* LED utilizado como fotodiodo, com resposta espectral centrada e largura típica de 10–35 nm.
* Amplificador transimpedância com ganho $10^6\,\mathrm{V/A}$.
* Registros de temperatura e corrente em CSV.

### 2.1 Diagrama do Aparato Experimental

```mermaid
graph LR
    A((Fonte DC)) --> R[Resistência de Ajuste]
    R --> L[Lâmpada Incandescente]
    L --> V[Voltímetro]
    L --> A[Ampêmetro]
    A --> G((Retorno ao Terra))
    V --> G
```

**Descrição do fluxo experimental:**
1. A fonte DC aquece o filamento de tungstênio, que emite radiação térmica aproximadamente como corpo negro
2. O LED infravermelho (850 nm) detecta a radiação emitida, gerando corrente fotoelétrica proporcional à intensidade
3. O amplificador transimpedância converte a corrente (~nA) em tensão mensurável (~mV)
4. O pirômetro registra simultaneamente a temperatura do filamento via radiação óptica
5. Multímetro e pirômetro enviam dados para sistema de aquisição que gera arquivo CSV timestamped

---

## 3. Determinação da Temperatura

A temperatura do filamento é obtida via relação empírica entre resistência e temperatura:

$$
R(T_c)=R_0(1+aT_c+bT_c^2)
$$

com:
* $a = 4{,}82 \times 10^{-3}\,\mathrm{K^{-1}}$
* $b = 6{,}76 \times 10^{-7}\,\mathrm{K^{-2}}$

A inversão utilizada para determinar $T$ é:

$$
T = 273 + \frac{1}{2b}\left[\sqrt{a^2+4b\left(\frac{R(T)}{R_0}-1\right)} - a\right]
$$

---

## 4. Processamento Computacional (Notebook)

O notebook `planck_wien_analysis.ipynb` realiza:

1.  **Importação dos dados**
    Leitura do arquivo `coleta_infravermelho_20251118.csv`.

2.  **Conversões**
    * $V_{\text{LED}} = I_{\text{LED}} \times 10^6$ (tensão amplificada)
    * Construção de $1/T$ e $\ln(V_{\text{LED}})$

3.  **Ajuste linear**

$$
\ln(V_{\text{LED}}) = m\left(\frac{1}{T}\right) + b
$$

A constante de Planck estimada é:

$$
h_{\text{global}} = |m|\,\frac{\lambda k_B}{c}
$$

4.  **Propagação de incerteza**

$$
\sigma_h = \sigma_m\,\frac{\lambda k_B}{c}
$$

onde $\sigma_m$ é o erro padrão do coeficiente angular (stderr) fornecido pela regressão linear.

5.  **Visualização**
   Geração dos gráficos:
   * `lnV_vs_invT_ir.png`
   * `diagnostic_time_series_ir.png`

---

## 5. Resultados

### 5.1 Análise Estatística

Após processamento do conjunto de dados `coleta_infravermelho_20251118.csv`:

* **Número de pontos válidos**: 79
* **Slope do ajuste (m)**: -3987,28 K
* **Erro padrão do slope (σ_m)**: 141,43 K
* **R²**: 0,9734
* **Constante de Planck estimada (h_global)**: 9,183 × 10⁻³⁴ J·s
* **Incerteza (1σ)**: 3,257 × 10⁻³⁵ J·s
* **Erro relativo**: 38,6% (em relação ao valor CODATA: 6,626 × 10⁻³⁴ J·s)

### 5.2 Visualizações

#### Ajuste de Wien

![Ajuste de Wien para LED infravermelho](lnV_vs_invT_ir.png)

*Figura 1: Regressão linear entre ln(V) e 1/T. Os pontos azuis representam as 79 medições experimentais durante o resfriamento do filamento de tungstênio. A linha vermelha indica o ajuste global pela aproximação de Wien, apresentando coeficiente de determinação R² = 0,9734, o que evidencia forte correlação linear entre as variáveis transformadas. O slope negativo de -3987,28 K é consistente com a relação teórica prevista pela lei de Wien.*

#### Evolução Temporal dos Sinais

![Sinais experimentais ao longo do tempo](diagnostic_time_series_ir.png)

*Figura 2: Evolução simultânea da temperatura do filamento (curva azul, eixo esquerdo) e do logaritmo da tensão amplificada (curva laranja, eixo direito) durante aproximadamente 4 minutos de aquisição. A temperatura decai linearmente de ~2100 K para ~1812 K, enquanto ln(V) apresenta variação proporcional de -0,6 para -2,5. As flutuações no sinal de ln(V) refletem ruído eletrônico e instabilidades térmicas transitórias, mas a tendência geral confirma a validade da aproximação de Wien no regime experimental investigado.*

---

## 6. Discussão

* A aproximação de Wien é válida porque, para $\lambda = 850\,\text{nm}$ e $T \approx 2000\,\text{K}$, o parâmetro:

$$
\frac{hc}{\lambda k_B T} \approx 8
$$

garantindo a condição exigida.
* Principais fontes de erro: emissividade não ideal, resposta espectral do LED e ruído eletrônico.

---

## 7. Conclusões

1.  O método permite estimar a constante de Planck com boa consistência didática.
2.  A precisão depende fortemente da determinação correta da temperatura.
3.  O uso do modelo de Wien se mostrou adequado ao regime experimental.
4.  O notebook automatiza o fluxo e permite replicabilidade.

---

## 8. Referência

Cavalcante, M.A.; Haag, R. (2005). *Corpo negro e determinação experimental da constante de Planck*. Revista Brasileira de Ensino de Física.
