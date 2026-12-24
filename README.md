# P1 (FSI - 2022.1): Decision Tree e Random Forest
Projeto 1 de Fundamentos de Sistemas Inteligentes (FSI), disciplina ofertada na Universidade de Brasília (UnB) no semestre 2022.1. 

## Objetivos do projeto
Uso de modelos de Árvore de Decisão (Decision Tree) e Floresta Randômica (Random Forest) em dados médicos relacionados a hepatite. Para a Árvore de Decisão, foi utilizado o algoritmo CART.

O objetivo do projeto foi introduzir a modelos básicos de aprendizado supervisionado, assim como técnicas de tratamento e treinamento de dados, como formas de lidar com dados ausentes, valores categóricos e validação cruzada.

## Como rodar

Requer Python 3.

```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab proj1-fsi-2022_1-202033202.ipynb
```

---

> **Sobre esta versão:** o projeto original foi feito sem IA. Em 24/12/2026, o repositório foi revitalizado com auxílio de IA (Claude). [Ver a versão original](https://github.com/ciriatico/DT-RF-Algorithms/tree/v1.0.0).
>
> O que a IA fez:
> - Trocou `plot_roc_curve`, removida do scikit-learn, por `RocCurveDisplay`.
> - Adicionou `requirements.txt` e instruções de execução.
