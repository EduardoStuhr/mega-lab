# MegaLab · Mega Super Simulação

Simulador educacional da Mega-Sena. A interface permite montar jogos, observar os resultados de concursos simulados e acompanhar o impacto sobre um saldo fictício. Custos, prêmios e saldo fazem parte da simulação, sem transações financeiras.

## Executar localmente

A aplicação estática usa HTML, CSS e JavaScript. Com Python 3 instalado, sirva o diretório `dist/`:

```bash
python3 -m http.server 8000 --bind 127.0.0.1 --directory dist
```

Abra [127.0.0.1:8000](http://127.0.0.1:8000). O simulador mantém o estado no navegador. Use o controle de restauração de saldo da interface para voltar ao valor demonstrativo.
