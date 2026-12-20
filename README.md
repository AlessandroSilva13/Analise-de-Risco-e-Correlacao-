# 🔥 Matriz de Correlação de Ações do Ibovespa

Script em Python que mede o quanto seis ações de peso da B3 se movem juntas e transforma isso em um mapa de calor. É a primeira pergunta de quem monta uma carteira: **esses ativos realmente diversificam o risco?**

![Mapa de correlação](heatmap_ibovespa_ig.png)

## 📊 O que o gráfico mostra (dez/2025 a dez/2026)

- **Bancos andam juntos:** ITUB4 e BBDC4 têm correlação de **0,87**. Ter os dois na carteira quase não diversifica.
- **PETR4 é a mais independente:** correlação praticamente nula com VALE3 (−0,01) e negativa com WEGE3 (−0,11). Petróleo responde a fatores próprios (preço do Brent, política de preços e dividendos).
- **ABEV3 fica no meio:** correlação moderada com os bancos (0,46 a 0,50), já que consumo e crédito dependem do mesmo ciclo de juros.
- **Combinações que diversificam bem:** PETR4 com WEGE3 ou VALE3, e qualquer banco com PETR4.

## 🎯 O que o script faz

1. Baixa 1 ano de cotações de **PETR4, VALE3, ITUB4, BBDC4, WEGE3 e ABEV3** via `yfinance`.
2. Usa o preço de fechamento e calcula os retornos diários (`pct_change`), removendo dias sem pregão (`dropna`).
3. Calcula a correlação de Pearson entre os retornos.
4. Gera o heatmap em tema escuro, com escala verde (correlação alta) a vermelho (baixa ou negativa), e salva em PNG de 300 DPI.

## 📖 Como ler uma matriz de correlação

| Correlação | Significado para a carteira |
|---|---|
| Perto de **+1** | Os ativos sobem e caem juntos: pouca diversificação |
| Perto de **0** | Movimentos independentes: boa diversificação |
| Perto de **−1** | Movimentos opostos: um protege o outro |

## 🛠️ Stack

Python · yfinance · pandas · seaborn · matplotlib

## ▶️ Como rodar

```bash
pip install yfinance pandas seaborn matplotlib
python correlacao.py
```

Para analisar outros ativos, basta trocar a lista `tickers` no início do script.

## ⚠️ Aviso

Projeto com fins educacionais. Não é recomendação de investimento. Correlação passada não garante o comportamento futuro. Dados do Yahoo Finance.

---

**Alessandro Silva** · Economia (UFC) · CPA ANBIMA · [LinkedIn](https://www.linkedin.com/in/alessandro-m-silva/)
