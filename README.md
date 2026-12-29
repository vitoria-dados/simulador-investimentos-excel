# Simulador de Investimentos em FIIs (Excel)

Ferramenta desenvolvida em Excel durante o Bootcamp da DIO para simulação de investimentos em Fundos Imobiliários (FIIs). Permite que qualquer pessoa simule aportes, rendimentos e a divisão da carteira conforme o perfil de investidor, sem precisar saber fórmulas.

## Perguntas que a ferramenta responde (e onde aparece cada resposta)

1. **Quanto é sugerido investir por mês com base no salário?**
   - **Onde aparece:** Secção **CONFIGURAÇÕES** → linha **SUGESTÃO DE INVESTIMENTO** (`R$ 600,00` para um salário de `R$ 2.000,00`, ou seja, 30% da renda).

2. **Quanto vou acumular e receber de dividendos mensais no prazo escolhido?**
   - **Onde aparece:** Secção **INVESTIMENTO MENSAL** → linhas **PATRIMÔNIO ACUMULADO** (`R$ 48.656,84`) e **DIVIDENDOS MENSАIS** (`R$ 291,94`), considerando aporte de `R$ 200,00/mês` por `10 anos` a `1,08%` a.m. e rendimento de carteira de `0,6%` a.m.

3. **Como fica a evolução em diferentes prazos (2, 5, 10, 20 e 30 anos)?**
   - **Onde aparece:** Secção **CENÁRIOS**, com o património acumulado e os dividendos mensais estimados para cada prazo:
     - 2 anos: `R$ 5.445,53` | Dividendos: `R$ 32,67`
     - 5 anos: `R$ 16.755,38` | Dividendos: `R$ 100,53`
     - 10 anos: `R$ 48.656,84` | Dividendos: `R$ 291,94`
     - 20 anos: `R$ 225.039,68` | Dividendos: `R$ 1.350,24`
     - 30 anos: `R$ 864.433,93` | Dividendos: `R$ 5.186,60`

4. **Qual é a divisão recomendada do aporte mensal por tipo de FII?**
   - **Onde aparece:** Tabela **TIPO DE FII / PERCENTUAL SUGERIDO / VALORES**, que mostra a percentagem e o valor em reais de cada categoria somando o total investido no mês (`R$ 200,00`).

5. **Como está distribuída visualmente a carteira sugerida?**
   - **Onde aparece:** Gráfico de pizza **PERCENTUAL SUGERIDO**, na parte inferior da planilha.

## Como o `VF` e o `PROCV` entram nos cálculos
- **VF (Valor Futuro):** usado na secção **INVESTIMENTO MENSAL** e na tabela de **CENÁRIOS** para calcular o património acumulado com base na taxa mensal (`1,08%`), no número de meses (anos × 12) e no aporte mensal (`R$ 200,00`).
- **PROCV:** usado para procurar o perfil selecionado na lista (**PERFIL**, ex.: `AGRESSIVO`) e devolver automaticamente os percentuais sugeridos para cada tipo de FII.

## Intervalos nomeados criados
*(Confirme os nomes exatos no seu Excel em Fórmulas → Gerenciador de Nomes)*
- Intervalo com os dados da tabela de perfis e percentuais (usado no `PROCV`).
- Intervalo com as taxas/parâmetros da simulação (usado no `VF` e na lista suspensa de perfis).

## Perfil apresentado no print e percentuais (soma = 100%)
Exemplo exibido para o perfil **AGRESSIVO** (aporte mensal de `R$ 200,00`):
- **Papel:** `50%` (`R$ 100,00`)
- **Tijolo:** `10%` (`R$ 20,00`)
- **Híbridos:** `5%` (`R$ 10,00`)
- **FOFs:** `5%` (`R$ 10,00`)
- **Desenvolvimento:** `20%` (`R$ 40,00`)
- **Hotelarias:** `10%` (`R$ 20,00`)
- **Total:** `100%` (`R$ 200,00`)

*Origem dos percentuais:* referências de alocação didática trabalhadas durante o desafio/curso da DIO para fins de simulação educacional (não constitui recomendação de investimento).

## O que mudei em relação à ferramenta do Expert
- Preenchimento e teste com valores de exemplo (`R$ 2.000,00` de salário e `R$ 200,00` de aporte mensal).
- Organização visual com blocos destacados (Configurações, Investimento Mensal, Cenários, tabela por tipo de FII e gráfico de pizza).

## Evidências de funcionamento
- Print 1 (Simulação Perfil Agressivo): `![Simulação Perfil 1](imagem_2026-12-28_210319679.png)`
- Print 2 (Segundo Perfil): `![Simulação Perfil 2](imagem_2026-12-28_210713565.png)`
