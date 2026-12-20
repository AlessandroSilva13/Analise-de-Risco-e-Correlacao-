# 🔥 Matriz de Correlação de Ações do Ibovespa

Script em Python que mede o quanto ações de peso da B3 se movem juntas e transforma isso em um mapa de calor. É a primeira pergunta de quem monta uma carteira: **esses ativos realmente diversificam o risco?**

![Mapa de correlação](GRAFICO%20CORRELA%C3%87%C3%83O.png)

## 📊 O que o gráfico mostra

O mapa acima compara BBAS3, COGN3, ITUB4, LREN3, PETR4 e VALE3 com o Ibovespa (1 ano de retornos diários):

- **Bancos andam juntos:** BBAS3 e ITUB4 têm correlação de 0,72, e ambos acompanham de perto o índice (0,78). Ter os dois na carteira diversifica pouco.
- **VALE3 é a mais independente:** correlação de 0,21 a 0,38 com as outras ações, porque responde mais ao minério de ferro e à China do que à economia doméstica.
- **Varejo e educação (LREN3, COGN3)** têm correlação moderada entre si (0,55), ligadas ao consumo e aos juros.

## 🎯 O que o script faz

1. Baixa 1 ano de cotações via `yfinance` para a lista de ativos definida em `tickers`.
2. Converte preços em retornos diários (`pct_change`) e remove dias sem pregão (`dropna`).
3. Calcula a correlação de Pearson entre os retornos.
4. Gera o heatmap com seaborn e salva em PNG de 300 DPI.

A versão atual do script usa PETR4, VALE3, ITUB4, BBDC4, WEGE3 e ABEV3, com tema escuro e escala verde a vermelho. Basta trocar a lista `tickers` para analisar outra cesta.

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

## ⚠️ Aviso

Projeto com fins educacionais. Não é recomendação de investimento. Correlação passada não garante o comportamento futuro.

---

**Alessandro Silva** · Economia (UFC) · CPA ANBIMA · [LinkedIn](https://www.linkedin.com/in/alessandro-m-silva/)
