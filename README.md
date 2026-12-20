# 🔥 Matriz de Correlação de Ações do Ibovespa

Script em Python que mede o quanto seis ações de peso da B3 se movem juntas e transforma isso em um mapa de calor. É a primeira pergunta de quem monta uma carteira: **esses ativos realmente diversificam o risco?**

![Mapa de correlação](GRAFICO%20CORRELA%C3%87%C3%83O.png)

## 🎯 O que o script faz

1. Baixa 1 ano de cotações de **PETR4, VALE3, ITUB4, BBDC4, WEGE3 e ABEV3** via `yfinance`.
2. Converte preços em retornos diários (`pct_change`) e remove dias sem pregão (`dropna`).
3. Calcula a correlação de Pearson entre os retornos.
4. Gera o heatmap em tema escuro, com escala verde (correlação positiva) a vermelho (negativa), e salva em PNG de 300 DPI.

## 📖 Como ler o gráfico

| Correlação | Significado para a carteira |
|---|---|
| Perto de **+1** | Os ativos sobem e caem juntos: pouca diversificação |
| Perto de **0** | Movimentos independentes: boa diversificação |
| Perto de **−1** | Movimentos opostos: um protege o outro |

Bancos como ITUB4 e BBDC4 tendem a ter correlação alta entre si, porque respondem aos mesmos fatores (juros, crédito, atividade). Juntar ativos de setores diferentes (commodities, consumo, industrial) costuma reduzir o risco total da carteira.

## 🛠️ Stack

Python · yfinance · pandas · seaborn · matplotlib

## ▶️ Como rodar

```bash
pip install yfinance pandas seaborn matplotlib
python correlacao.py
```

Para analisar outros ativos, basta trocar a lista `tickers` no início do script.

## ⚠️ Aviso

Projeto com fins educacionais. Não é recomendação de investimento. Correlação passada não garante o comportamento futuro.

---

**Alessandro Silva** · Economia (UFC) · CPA ANBIMA · [LinkedIn](https://www.linkedin.com/in/alessandro-m-silva/)
