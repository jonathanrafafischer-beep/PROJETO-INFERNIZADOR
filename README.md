# 🧪 Simulador da ação antibacteriana de AgNPs contra *Escherichia coli*

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Versão](https://img.shields.io/badge/vers%C3%A3o-v0.0.4-blue)
![Projeto](https://img.shields.io/badge/Projeto-Integrador-informational)

Projeto Integrador desenvolvido por estudantes do 2º ano do Ensino Médio. O programa simula, de forma simplificada, a variação de uma população de *Escherichia coli* exposta a nanopartículas de prata (AgNPs).

> **Pergunta de pesquisa:** é possível estimar computacionalmente o efeito antibacteriano das AgNPs contra *E. coli* usando um modelo matemático parametrizado a partir de dados publicados?

---

## 📌 Sobre o projeto

As nanopartículas de prata são estudadas por sua atividade antimicrobiana. Neste projeto, desenvolvemos um simulador em Python para investigar como características ópticas das AgNPs e a concentração utilizada podem influenciar a resposta estimada de uma população bacteriana.

O programa recebe dados de caracterização UV-Vis, concentração de AgNPs, quantidade inicial de bactérias e tempo de exposição. A partir desses dados, estima um fator de atividade relativa, calcula uma taxa de morte pela função de Hill e simula simultaneamente o crescimento e a morte bacteriana.

A proposta não é reproduzir perfeitamente um ensaio de laboratório, mas construir um modelo simplificado, explicitar suas hipóteses e limitações e comparar suas previsões com resultados publicados.

## ⚠️ Aviso acadêmico

Este software foi desenvolvido para fins didáticos e de pesquisa acadêmica. Trata-se de uma modelagem computacional (*in silico*) simplificada e **não substitui ensaios laboratoriais *in vitro* ou *in vivo***. Os resultados são estimativas produzidas pelas equações e pelos parâmetros adotados; não representam resultados experimentais nem comprovam eficácia farmacológica.

O comportamento real das AgNPs e de *E. coli* depende de fatores que não estão integralmente representados no programa, como linhagem bacteriana, revestimento e tamanho das partículas, composição do meio, pH, temperatura, liberação de íons de prata e condições de cada ensaio.

---

## ⚙️ Como o simulador funciona

O fluxo principal da versão `v0.0.4` é:

```text
Dados de entrada
      ↓
Avaliação do espectro UV-Vis
      ↓
Pontos de risco e atividade relativa
      ↓
Concentração efetiva de AgNPs
      ↓
Função de Hill: cálculo da taxa de morte
      ↓
Crescimento bacteriano + morte induzida
      ↓
Resolução numérica pelo método de Euler
      ↓
Resultados no terminal e exportação opcional em CSV
```

### 1. Avaliação UV-Vis

O programa utiliza duas informações do espectro:

- **Comprimento de onda do pico de absorbância (nm):** posição do pico de absorção associado à ressonância plasmônica de superfície (SPR).
- **FWHM (nm):** largura do pico à meia altura (*Full Width at Half Maximum*). É uma medida da largura do sinal espectral.

Cada variável adiciona pontos de risco de acordo com os limites definidos no código:

| Parâmetro | Condição | Pontos adicionados |
|---|---:|---:|
| Pico UV-Vis | acima de 440 nm até 460 nm | +1 |
| Pico UV-Vis | acima de 460 nm | +2 |
| FWHM | acima de 70 nm até 90 nm | +1 |
| FWHM | acima de 90 nm | +2 |

A soma é usada para classificar o estado estimado e selecionar um fator de atividade relativa:

| Pontuação | Classificação usada | Atividade relativa |
|---:|---|---:|
| 0–1 | Estável (monodisperso) | 100% (`1.00`) |
| 2 | Alerta leve (leve polidispersão) | 85% (`0.85`) |
| 3–4 | Alerta (agregação parcial) | 65% (`0.65`) |

A atividade relativa é um **fator simplificado do modelo**. Ela reduz a concentração nominal de AgNPs para representar, de maneira aproximada, a possível redução da atividade associada às alterações indicadas pelo espectro:

\[
I = C_{AgNP} \times A_{rel}
\]

Em que `I` é a concentração efetiva usada pelo modelo, `C_AgNP` é a concentração informada e `A_rel` é a atividade relativa.

> **Limitação da régua UV-Vis:** os limites de pico e FWHM são critérios simplificados definidos para esta versão; não constituem uma determinação direta da porcentagem de partículas agregadas. A pontuação máxima possível atualmente é 4. Por isso, o ramo `INSTÁVEL (Forte Aglomeração)` previsto no código para pontuações acima de 4 não é alcançado com as regras atuais.

### 2. Taxa de morte: função de Hill

A concentração efetiva é utilizada em uma função de Hill para calcular a taxa de morte induzida pelas AgNPs:

\[
k_{kill}(I) = K_{max}\,\frac{I^h}{IC_{50}^h + I^h}
\]

- `K_MAX_MORTE`: taxa máxima de morte considerada pelo modelo (`h⁻¹`).
- `I`: concentração efetiva de AgNPs (`µg/mL`).
- `IC50`: concentração de referência da curva de resposta (`µg/mL`).
- `HILL_H`: coeficiente que controla a inclinação da resposta.

A função representa uma resposta gradual: conforme a concentração efetiva aumenta, a taxa de morte se aproxima do limite máximo definido por `K_MAX_MORTE`.

**Observação sobre a calibração:** nesta versão, `IC50 = 8,00 µg/mL` foi adotado a partir da mediana de valores de CIM/MIC encontrados nos estudos de microdiluição selecionados pelo grupo. CIM/MIC e IC50 são medidas experimentais diferentes; portanto, essa correspondência é uma aproximação operacional do modelo, não uma equivalência entre os dois ensaios.

### 3. Crescimento e morte bacteriana

O simulador considera que a população pode crescer naturalmente e, ao mesmo tempo, sofrer morte induzida pelas AgNPs. O comportamento é representado pela equação diferencial:

\[
\frac{dN}{dt} = \mu N\left(1 - \frac{N}{K}\right) - k_{kill}(I)N
\]

Onde:

| Símbolo | Significado |
|---|---|
| `N` | População bacteriana estimada (`CFU/mL` ou `UFC/mL`) |
| `t` | Tempo de exposição (horas) |
| `µ` | Taxa intrínseca de crescimento bacteriano (`h⁻¹`) |
| `K` | Capacidade de suporte adotada para o meio (`CFU/mL`) |
| `k_kill(I)` | Taxa de morte induzida pelas AgNPs (`h⁻¹`) |

O primeiro termo representa o crescimento logístico, que desacelera quando a população se aproxima da capacidade de suporte do meio. O segundo termo representa a redução da população pela ação atribuída às AgNPs.

### 4. Resolução pelo método de Euler

Como a equação diferencial não é resolvida diretamente pelo programa, o código utiliza o **método numérico de Euler**. O tempo é dividido em pequenos intervalos:

```python
dt = 0.01  # hora, aproximadamente 36 segundos
```

A cada passo, o programa calcula o crescimento, calcula a morte, obtém a variação da população e atualiza `N`:

\[
N_{t+dt} = N_t + \left(\text{crescimento} - \text{morte}\right)dt
\]

O processo é repetido até atingir o tempo de exposição informado. Nesta versão, a taxa `k_kill` é calculada no início de cada simulação e permanece constante durante aquela execução; a população `N` é atualizada a cada passo.

---

## 🧾 Parâmetros atuais do modelo

Os valores abaixo são os parâmetros utilizados na versão `v0.0.4`:

| Constante | Valor | Unidade / interpretação |
|---|---:|---|
| `MU_CRESCIMENTO` | `0.60` | `h⁻¹` — taxa de crescimento adotada |
| `K_CAPACIDADE_MEIO` | `1.0e9` | `CFU/mL` — capacidade de suporte adotada |
| `K_MAX_MORTE` | `1.35` | `h⁻¹` — taxa máxima de morte do modelo |
| `IC50` | `8.00` | `µg/mL` — concentração de referência da função de Hill, aproximada a partir da mediana de CIM/MIC selecionadas |
| `HILL_H` | `1.60` | coeficiente adimensional da função de Hill |
| `dt` | `0.01` | hora — passo de integração de Euler |

Esses parâmetros são referências do modelo e não constantes universais de toda AgNP ou de toda linhagem de *E. coli*. A resposta real pode mudar conforme o método, a linhagem, o meio de cultura e as características das nanopartículas.

---

## 📥 Dados solicitados ao usuário

Ao iniciar uma simulação, o programa solicita:

| Entrada | Unidade | Validação aplicada |
|---|---|---|
| Pico de absorbância UV-Vis | nm | de 300 a 900 nm |
| FWHM | nm | maior ou igual a 1 nm |
| Concentração de AgNPs | `µg/mL` | maior ou igual a zero |
| Quantidade inicial de *E. coli* | `CFU/mL` | maior ou igual a 1 |
| Tempo de exposição | horas | maior ou igual a 0,1 h |

A concentração zero é aceita para permitir uma simulação de controle sem AgNPs. A variável de concentração de NaCl utilizada em versões anteriores não faz parte das entradas da versão atual.

**Atenção ao digitar:** use ponto como separador decimal (por exemplo, `10.5`). Para representar a população em notação científica, pode ser informado `1e6`.

---

## 📊 Resultados apresentados

Ao final, o terminal apresenta:

- Pontuação de risco e classificação estimada do estado das AgNPs.
- Atividade relativa e concentração efetiva de AgNPs.
- Taxa de morte calculada pela função de Hill (`k_kill`).
- Taxa de crescimento bacteriano (`µ`).
- População inicial e população final estimada.
- Sobrevivência relativa em porcentagem.
- Diagnóstico qualitativo do efeito no modelo: controle negativo, efeito bactericida elevado, efeito bacteriostático/inibitório ou efeito insuficiente/sub-inibitório.

Os diagnósticos são categorias internas definidas pelos limiares do programa. Não devem ser interpretados como classificação laboratorial ou clínica.

### Exemplo de execução

Exemplo de entradas:

```text
Opção: 1
Comprimento de onda do pico de absorbância: 450
Largura a meia altura - FWHM: 75
Concentração de AgNP: 10
Quantidade inicial de E. coli: 1e6
Tempo de exposição: 18
```

Com os parâmetros atuais do código, esse cenário resulta aproximadamente em:

```text
Pontos de risco de agregação: 2/4
Estado coloidal: ALERTA LEVE (Leve Polidispersão)
Atividade relativa estimada: 85%
Concentração efetiva de AgNP: 8.50 ug/mL

Taxa de morte induzida (k_kill): 0.7077 h^-1
Taxa de replicação bacteriana (mu): 0.6000 h^-1
População inicial: 1.00e+06 CFU/mL
População final estimada: 1.43e+05 CFU/mL
Sobrevivência relativa: 14.30%

EFEITO BACTERIOSTÁTICO / INIBITÓRIO
```

*Os valores são uma demonstração da saída do modelo para essas entradas, não um resultado experimental.*

---

## 💾 Exportação dos resultados para CSV

Depois da simulação, o programa pergunta se o usuário deseja salvar a curva temporal. Se a resposta for `s` ou `sim`, é possível informar o nome do arquivo. Caso o nome seja deixado em branco, o arquivo será salvo como:

```text
resultado_simulacao.csv
```

O CSV contém informações de identificação da execução (data, concentração efetiva, tempo e diagnóstico) e uma tabela com aproximadamente 50 registros da curva:

| Coluna | Conteúdo |
|---|---|
| `Tempo (h)` | Tempo simulado em horas |
| `Populacao (CFU/mL)` | População bacteriana estimada naquele instante |
| `Sobrevivencia (%)` | População naquele instante em relação à população inicial |

O arquivo utiliza `;` como separador de colunas. Os valores de tempo e sobrevivência são gravados com vírgula decimal, e a população é representada em notação científica. O arquivo pode ser aberto em programas de planilha para gerar gráficos, como população bacteriana × tempo e sobrevivência × tempo.

Exemplo ilustrativo do cabeçalho e de alguns registros:

```csv
# Simulador AgNP vs E. coli - Projeto Integrador
# Data;02/12/2026 20:00
# Concentracao Efetiva (ug/mL);8.50
# Tempo (horas);18.0
# Diagnostico;EFEITO BACTERIOSTATICO / INIBITORIO

Tempo (h);Populacao (CFU/mL);Sobrevivencia (%)
0,00;1.00e+06;100,00
0,01;9.99e+05;99,89
...;...;...
18,00;1.43e+05;14,30
```

---

## 🔬 Calibração e comparação com a literatura

Os parâmetros do modelo foram ajustados a partir de uma seleção inicial de estudos sobre AgNPs e *E. coli*, priorizando resultados de ensaios em suspensão líquida por microdiluição. O grupo organizou uma planilha com informações disponíveis nas publicações, como concentração inibitória mínima (CIM/MIC), concentração bactericida mínima (CBM/MBC), características UV-Vis, inóculo inicial, concentração de AgNPs, tempo de exposição e resultado bacteriano.

Na seleção inicial informada pelo grupo foram considerados estudos de Wypij et al. (2021), Wang et al. (2022), Loo et al. (2018), Al-Audah et al. (2026) e Marcato et al. (2013). A mediana de CIM/MIC observada nesse conjunto foi usada como referência para o parâmetro `IC50` desta versão. Como CIM/MIC e IC50 não são a mesma medida, essa escolha deve ser entendida como uma aproximação do modelo e permanece sujeita a refinamento.

### Comparação externa exploratória

Além dos estudos usados na etapa inicial de calibração, o grupo relata ter realizado uma comparação com três publicações que não faziam parte daquele conjunto:

| Estudo | Condição informada | Resultado do simulador registrado pelo grupo |
|---|---|---|
| Sondi & Salopek-Sondi (2004) | 10 µg/mL; pico 415 nm; FWHM 45 nm; 18 h | Efeito bacteriostático/inibitório; sobrevivência de 3,01% |
| Raza et al. (2016) | 8 µg/mL; pico 420 nm; FWHM 45 nm; 18 h | Efeito bacteriostático/inibitório; sobrevivência de 25,76% |
| Radzig et al. (2013) | 20 µg/mL; pico 418 nm; FWHM 45 nm; 18 h | Efeito bactericida elevado; sobrevivência de 0,01% |

Nos três casos, o grupo registrou concordância qualitativa entre o diagnóstico do simulador e a tendência descrita nos artigos. Esse teste é **exploratório e pequeno**: 3 comparações não demonstram, por si só, capacidade de generalização nem substituem uma validação estatística com um conjunto maior de dados independentes.

### Cuidados na comparação dos artigos

- Não tratar resultados de linhagens, meios de cultura e protocolos diferentes como se viessem de um mesmo experimento.
- Registrar as unidades exatamente como aparecem no artigo.
- Não preencher informações ausentes com valores de outras publicações.
- Distinguir resultados de microdiluição em meio líquido de resultados de difusão em ágar; diâmetro de halo não é diretamente comparável à população em `CFU/mL`.
- Registrar quando os dados foram extraídos de tabelas, gráficos ou texto.
- Manter separados os artigos usados para ajustar parâmetros e os artigos reservados para comparação externa.

---

## 🧭 Evolução das versões

| Versão | Principais mudanças |
|---|---|
| `v0.0.1` | Primeira régua de risco de aglomeração baseada em pico UV-Vis, FWHM e concentração de NaCl. A saída classificava o risco, sem simular a população bacteriana. |
| `v0.0.2` | Inclusão de concentração de AgNPs, população inicial de *E. coli* e tempo de exposição. O risco passou a influenciar a atividade relativa, usada em um primeiro modelo de decaimento exponencial bacteriano. |
| `v0.0.3` | Retirada do NaCl das entradas e introdução de um modelo que considera crescimento bacteriano e morte induzida, com função de Hill e resolução numérica pelo método de Euler. |
| `v0.0.4` | Organização da interface de terminal com menu, validação das entradas, apresentação dos resultados e exportação da curva temporal para CSV. Também reúne os parâmetros adotados após a etapa inicial de levantamento bibliográfico. |

O arquivo `codigo.py` é mantido como registro de uma versão anterior do simulador. O arquivo `v0.0.4.py` contém a versão atual descrita neste README.

---

## 🖥️ Requisitos e execução

### Requisitos

- Python 3.
- Terminal ou prompt de comando.
- Não é necessário instalar bibliotecas externas: o programa utiliza módulos da biblioteca padrão do Python (`math`, `csv`, `sys` e `datetime`).

### Executar

Na pasta do repositório, execute:

**Windows:**

```bash
python v0.0.4.py
```

ou, se o comando `python` não estiver configurado:

```bash
py v0.0.4.py
```

**Linux / macOS:**

```bash
python3 v0.0.4.py
```

Depois, escolha `[1] Iniciar Simulação`, informe os parâmetros solicitados e, ao final, escolha se deseja exportar a curva para CSV.

---

## 📁 Estrutura dos arquivos principais

```text
PROJETO-INFERNIZADOR/
│
├── codigo.py       # Versão anterior mantida como histórico
├── v0.0.4.py       # Simulador atual
└── README.md       # Documentação do projeto
```

---

## 🚧 Limitações e próximos passos

A versão atual é determinística: com as mesmas entradas e os mesmos parâmetros, produz o mesmo resultado. Além disso:

- A avaliação UV-Vis utiliza limites simplificados de pico e FWHM, não uma simulação óptica completa nem uma medição direta da fração agregada.
- A atividade relativa é atribuída por faixas e não é medida experimentalmente pelo programa.
- A taxa `k_kill` é calculada uma vez no início da simulação e não diminui ao longo do tempo por aglomeração.
- O modelo não representa explicitamente mecanismos como liberação de Ag⁺, formação de espécies reativas de oxigênio, heterogeneidade ou resistência da população bacteriana.
- Os parâmetros dependem das condições dos estudos usados como referência e não devem ser generalizados para qualquer tipo de AgNP ou linhagem de *E. coli*.
- A comparação externa realizada até agora é pequena e qualitativa.

Como próximos passos do projeto, estão previstos o aumento da base de artigos comparáveis, o refinamento dos parâmetros, a avaliação quantitativa do erro das previsões e o estudo de incertezas do modelo.

---

## 🔗 Documentação do grupo

- [Documento compartilhado do projeto](https://docs.google.com/document/d/1rJ2h1Z11tdGatr_Bdym9nePyAqMoj3ij-a-Pvb-JqXc/edit?usp=sharing)
- [Pasta compartilhada de arquivos](https://drive.google.com/drive/folders/1LMcDifsIrnEo3R0TFS-yxVSOIhsfUD-Z?usp=sharing)
- [Quadro de organização no Trello](https://trello.com/invite/b/6a8707bf350fcfb24637aed6/ATTId8b3bafd12b38e6c35164b64678fcd58F4771EFB/projeto-integrador)
- [Pasta de materiais do grupo](https://drive.google.com/drive/folders/1IaA8b3x8IXYps902NqF7_JLURCRttFr9?usp=sharing)

---

<p align="center">
  <sub>Projeto Integrador · 2º Ano · Simulação computacional de AgNPs contra <i>Escherichia coli</i></sub>
</p>
