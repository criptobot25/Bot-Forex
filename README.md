# 🏆 Forex Trading System - M### **🏗️ Enterprise Features**
- **Arquitetura simplificada**: Único broker Capital.com
- **Risk Management**: Position sizing, circuit breakers
- **Walk-forward**: Validação temporal rigorosa
- **Production-Ready**: QA Gate garante qualidade+ QA Gate + Capital.com

Sistema **100% COMPLETO** de trading automatizado de Forex com pipeline avançado de ML/IA, QA Gate rigoroso e integração **Capital.com** exclusiva. Implementa **11 módulos ML profissionais** com qualidade enterprise.

## 🎯 Principais Características ✅ IMPLEMENTADAS

### **🧠 ML/IA Pipeline Completo**
- **11 módulos profissionais** (8.500+ linhas de código)
- **Zero Look-Ahead**: Validação rigorosa contra vazamento temporal
- **Ensemble Calibrado**: XGBoost + LightGBM + CatBoost + Random Forest
- **Feature Store**: Armazenamento centralizado e versionamento
- **Drift Detection**: Monitoramento automático de degradação
- **Explicabilidade**: SHAP values e interpretabilidade

### **�️ QA Gate System** ✨ **NOVO!**
- **Zero tolerância** a duplicação de código (DRY validation)
- **Anti look-ahead** automático
- **Config consistency** entre arquivos
- **E2E testing** do pipeline completo
- **`make qa`** comando crítico

### **💼 Capital.com Broker** ✨ **ÚNICO BROKER!**
- **Capital.com**: Integração completa e otimizada
  - REST API assíncrono + WebSocket real-time
  - Rate limiting automático (100 req/min)
  - Gestão inteligente 40 símbolos WebSocket
  - Demo/Live environment switching
  - **OANDA removido** - sistema simplificado

### **� Enterprise Features**
- **Drop-in broker switching**: OANDA ↔ Capital.com
- **Risk Management**: Position sizing, circuit breakers
- **Walk-forward**: Validação temporal rigorosa
- **Production-Ready**: QA Gate garante qualidade

## 🚀 Início Rápido

### Pré-requisitos
- Python 3.10+
- Conta Capital.com demo/live
- Git

### Setup em 4 passos

1. **Clone e configure o ambiente**
```bash
git clone <seu-repo>
cd forex-trading-system
cp .env.example .env
# Edite o .env com suas credenciais Capital.com
```

2. **Instalar dependências**
```bash
pip install -r requirements.txt
# Para Capital.com: pip install httpx websockets pydantic
```

3. **Validar sistema com QA Gate**
```bash
make qa
# Deve passar todas as verificações: ✅
```

4. **Testar sistema** (opcional)
```bash
# Capital.com (único broker)
python tests/test_ml_pipeline.py

# Teste integração completa
make capital-test
```

### Comandos Principais ✨ **ATUALIZADOS**

```bash
# QA & Qualidade
make qa              # 🔍 QA Gate completo (CRÍTICO)
make qa-fix          # 🔧 Correções automáticas

# Capital.com Integration (NOVO!)
make capital-test    # 🔌 Teste integração Capital.com
make capital-demo    # 💹 Demo trading Capital.com
make capital-deps    # 📦 Instalar dependências

# Trading & Backtesting
make backtest        # 📊 Backtest histórico
make walkforward     # ⏰ Walk-forward testing
make stress          # 🔥 Stress testing
make paper           # 📝 Paper trading

# Desenvolvimento
make lint            # 🧹 Lint código
make fmt             # 📐 Format código
make test            # 🧪 Executar testes
```

```bash
# Desenvolvimento
make lint fmt test              # Qualidade de código

# QA Gate System (NOVO!) ✨
make qa                        # 🔍 QA Gate completo (CRÍTICO)
make qa-fix                    # 🔧 Correções automáticas
python -m qa.check_all         # Runner principal QA
python -m qa.dry_run           # Teste E2E integração
python -m qa.dup_scan          # Scanner duplicação DRY

# Capital.com Integration (NOVO!) ✨
make capital-test              # 🔌 Teste integração completa
make capital-demo              # 💹 Demo trading Capital.com
make capital-deps              # 📦 Instalar dependências
python scripts/test_capital_integration.py  # Teste detalhado

# ML Pipeline COMPLETO ✅
python -m ml.features          # Testar features (849 linhas)
python -m ml.models           # Testar ensemble (1,247 linhas)
python -m ml.explain          # SHAP explicabilidade (721 linhas)
python -m ml.registry         # MLflow tracking (487 linhas)
python -m ml.runtime          # Inference server (531 linhas)
python -m ml.drift            # Drift detection (850 linhas)

# Backtesting
make backtest                 # Backtest simples
make walkforward              # Walk-forward validation
make stress                   # Stress testing

# Paper Trading
make paper                    # Capital.com paper trading

# Sistema Completo
python scripts/run_complete_system.py    # Execução end-to-end
python scripts/quick_backtest.py         # Teste rápido
```

## 📁 Estrutura do Projeto ✅ COMPLETA + EXPANDIDA

```
forex-trading-system/
├── 🧠 ML Pipeline COMPLETO (11/11 módulos)
│   ├── ml/features.py           # Feature engineering (849 linhas) ✅
│   ├── ml/labels.py             # Meta-labeling Lopez de Prado (712 linhas) ✅
│   ├── ml/pipelines.py          # Pipelines sklearn + purge/embargo (924 linhas) ✅
│   ├── ml/models.py             # Ensemble calibrado LR+XGB+LGBM (1,247 linhas) ✅
│   ├── ml/validate.py           # Validação temporal + nested CV (890 linhas) ✅
│   ├── ml/tuning.py             # Optuna + walk-forward interno (534 linhas) ✅
│   ├── ml/explain.py            # SHAP + explicabilidade (721 linhas) ✅
│   ├── ml/registry.py           # MLflow tracking (487 linhas) ✅
│   ├── ml/runtime.py            # Inference server FastAPI (531 linhas) ✅
│   ├── ml/drift.py              # Drift detection PSI/KS (850 linhas) ✅
│   └── ml/feature_store.py      # Feature store completo (700+ linhas) ✅
├── �️ QA Gate System (NOVO!) ✨
│   ├── qa/check_all.py          # Runner principal QA (722 linhas) ✅
│   ├── qa/dry_run.py            # Teste E2E integração ✅
│   ├── qa/dup_scan.py           # Scanner duplicação DRY ✅
│   ├── qa/config_check.py       # Verificador configuração ✅
│   └── qa/quick_test.py         # Teste rápido validação ✅
├── 💼 Dual Broker Support (NOVO!) ✨
│   ├── brokers/capital/         # Capital.com integration (1,500+ linhas)
│   │   ├── endpoints.py         # APIs + configuração ✅
│   │   ├── schemas.py           # Modelos Pydantic (180+ linhas) ✅
│   │   ├── client.py            # REST client assíncrono (600+ linhas) ✅
│   │   ├── ws.py                # WebSocket real-time (400+ linhas) ✅
│   │   └── adapter.py           # Broker adapter (500+ linhas) ✅
│   └── (OANDA support mantido)  # Broker original preservado ✅
├── �📈 Estratégias Base ✅
│   ├── strategies/trend.py      # Donchian breakout + filtros
│   └── strategies/meanrev.py    # RSI(2) mean reversion
├── 🛡️ Risk & Execution ✅
│   ├── risk/risk_manager.py     # Gestão de risco centralizada
│   └── Algorithms/FxSystem.py   # Engine principal LEAN
├── 🧪 Validação & Testes ✅
│   ├── tests/test_ml_pipeline.py # Testes de look-ahead (450 linhas)
│   ├── scripts/test_capital_integration.py # Teste Capital.com ✨
│   ├── walkforward/metrics.py   # Métricas financeiras avançadas ✅
│   └── scripts/                 # Automação completa ✅
├── ⚙️ Configuração ✅
│   ├── config/                  # LEAN + OANDA configs
│   ├── config/capital.config.json # Capital.com config ✨
│   ├── .env                     # Credenciais (QA criado) ✅
│   ├── Makefile                 # Comandos qa + capital ✨
│   └── .env.example             # Template de ambiente
└── 📊 Output ✅
    ├── output/                  # Resultados
    └── notebooks/               # Análise opcional
```

## 🧠 Pipeline de ML/IA

### 1. Feature Engineering (ml/features.py)
```python
from ml.features import FeatureEngineer, FeatureConfig

# Configuração sem look-ahead
config = FeatureConfig(lag=1, max_features=30)
engineer = FeatureEngineer(config)

# Gera 50+ features técnicas
features = engineer.engineer_features(data, symbol="EURUSD")

# Validação automática de look-ahead
from ml.features import validate_no_lookahead
is_valid = validate_no_lookahead(data, features)
```

### 2. Meta-Labeling (ml/labels.py)
```python
from ml.labels import LabelEngineer, LabelConfig, LabelMethod

# Meta-labeling: reduz falsos positivos
config = LabelConfig(method=LabelMethod.META_LABELING, horizon=20)
engineer = LabelEngineer(config)

# Gera base signals automaticamente ou usa custom
labels, info = engineer.create_labels(data, base_signals)
```

### 3. Ensemble Calibrado (ml/models.py)
```python
from ml.models import CalibratedEnsemble, ModelConfig

# Ensemble com calibração
config = ModelConfig(
    models_to_use=["logistic", "xgb", "lgbm"],
    ensemble_method="stacking",
    calibration_method="isotonic"
)

model = CalibratedEnsemble(config)
model.fit(X_train, y_train)

# Predições com confiança calibrada
signals, confidence = model.predict_signals(X_test)
```

### 4. Validação Temporal (ml/validate.py)
```python
from ml.validate import validate_model

# Validação com purge+embargo
results = validate_model(
    X, y, model_factory,
    validation_type="purged_cv"
)

print(f"AUC OOS: {results['aggregated_metrics']['auc_mean']:.3f}")
```

### 5. Hyperparameter Tuning (ml/tuning.py)
```python
from ml.tuning import tune_model

# Optuna com walk-forward interno
best_params, results = tune_model(
    X, y, model_factory,
    n_trials=100,
    primary_metric="sharpe_ratio"
)
```

## 🔍 Qualidade & QA Gate

### Sistema de Qualidade Obrigatório

Este projeto implementa um **QA Gate crítico** que deve ser executado antes de qualquer deployment ou alteração importante. O sistema garante zero duplicação de código, configuração consistente, e integridade do pipeline ML.

#### Comandos QA

```bash
# QA Gate completo (OBRIGATÓRIO antes de deploy)
make qa

# QA com correções automáticas
make qa-fix

# Execução manual detalhada
python -m qa.check_all
```

#### Verificações Realizadas

1. **🔍 Órfãos e Dependências**
   - Detecta arquivos não referenciados
   - Mapeia graph de dependências
   - Valida que todos os módulos são utilizados

2. **📋 DRY (Duplicação de Código)**
   - Scanner de similaridade entre arquivos
   - Detecção de funções duplicadas (>85% similaridade)
   - Sugestões automáticas de refatoração

3. **⚙️ Consistência de Configuração**
   - Validação `.env` vs JSON configs vs constantes hardcoded
   - Detecção de credenciais em código
   - Schema validation de JSONs

4. **🧪 Integração End-to-End**
   - Dry run do pipeline completo: features → modelo → filtros → risk → ordem
   - Validação de ordem de chamadas
   - Mock test sem executar trades reais

5. **📊 Anti Look-Ahead**
   - Testes específicos contra vazamento temporal
   - Validação purge+embargo no walk-forward
   - Verificação de lags em features

6. **🛡️ Risk Management**
   - Validação de cálculos de position sizing
   - Teste de caps de exposição
   - Verificação de circuit breakers

7. **🎨 Código & Formato**
   - Ruff linting sem erros
   - Black formatting check
   - Pytest passa 100%
   - Mypy type checking (básico)

#### Critérios de Aprovação

**✅ QA só passa se TUDO for verdadeiro:**
- `make qa` retorna código 0
- Zero arquivos órfãos não justificados
- Zero duplicações >85% não refatoradas
- Configurações consistentes (sem segredos hardcoded)
- Dry run integrativo funciona corretamente
- Testes anti look-ahead passam
- Risk manager aplica controles corretamente
- Lint/format/tests 100% OK

#### Relatórios QA

```bash
# Relatório gerado automaticamente
cat qa/report.md

# Resultados de dry run
cat qa/dry_run_results.json

# Duplicações encontradas
cat qa/duplications_report.md
```

#### Integração CI/CD

```bash
# Pre-commit hooks automáticos
pre-commit install

# Execução em pipeline
git push  # Automaticamente executa QA via pre-commit
```

**⚠️ IMPORTANTE**: O sistema NÃO permite deploy se o QA Gate falhar. É um requisito obrigatório para manter a qualidade e integridade do sistema de trading.

## ⚙️ Configuração

### Variáveis de Ambiente (.env)

```env
# OANDA Credentials (Paper Trading)
OANDA_ACCOUNT_ID=YOUR_OANDA_PAPER_ACCOUNT
OANDA_API_KEY=YOUR_OANDA_PAPER_TOKEN
OANDA_ENVIRONMENT=practice

# Risk Management
RISK_PER_TRADE=0.005             # 0.5% por trade
DAILY_DD_STOP=0.02               # Stop diário 2%
WEEKLY_DD_STOP=0.05              # Stop semanal 5%
MONTHLY_DD_STOP=0.08             # Stop mensal 8%

# ML Configuration
USE_ML_FILTER=true               # Usar filtro ML
ML_LONG_THRESHOLD=0.55           # Threshold para long
ML_SHORT_THRESHOLD=0.45          # Threshold para short
ML_MODEL_PATH=models/best_model.joblib

# Trading Parameters
MAX_POSITIONS=3                   # Máximo 3 posições simultâneas
SYMBOLS=EURUSD,GBPUSD,USDJPY     # Pares a negociar
```

### ML Model Pipeline
```python
# Exemplo de integração completa
import pandas as pd
from ml.features import FeatureEngineer, FeatureConfig
from ml.labels import LabelEngineer, LabelConfig, LabelMethod
from ml.models import CalibratedEnsemble, ModelConfig

# 1. Dados
data = load_forex_data("EURUSD", "1H")

# 2. Features (sem look-ahead)
feature_config = FeatureConfig(lag=1, max_features=30)
features = FeatureEngineer(feature_config).engineer_features(data)

# 3. Labels (meta-labeling)
label_config = LabelConfig(method=LabelMethod.META_LABELING)
labels, _ = LabelEngineer(label_config).create_labels(data)

# 4. Modelo ensemble
model_config = ModelConfig(
    models_to_use=["logistic", "xgb", "lgbm"],
    calibration_method="isotonic"
)
model = CalibratedEnsemble(model_config)

# 5. Treino com validação
model.fit(features, labels)
signals, confidence = model.predict_signals(features_new)
```
- **Timeframe**: 1 minuto (minute bars)
- **Sessões**: Londres/Nova York (horários de maior liquidez)

## 📊 Estratégias

### Estratégia A: Tendência/Breakout
- **Sinal**: Rompimento Donchian 20 ou breakout de faixa
- **Filtros**: ATR mínimo, EMA50 > EMA200, horário de sessão
- **Stops**: SL = 1.5×ATR, TP = 2.5×ATR, Trailing = 1×ATR
- **Bloqueio**: ±30min de eventos de alto impacto

### Estratégia B: Mean Reversion Intraday
- **Sinal**: RSI(2) < 5 (long) ou >95 (short)
- **Condições**: Baixa volatilidade (ATR < percentil), sem tendência forte
- **Saída**: VWAP/EMA20, SL = 1×ATR, máx 90min em posição

## 🛡️ Gestão de Risco

### Sizing por Risco
- Risco por trade: 0.25-0.5% do capital
- Cálculo: `risk% × capital / (stop_pips × pip_value)`

### Circuit Breakers
- **Diário**: Para novas ordens se DD > 2%
- **Semanal**: Para novas ordens se DD > 5%
- **Mensal**: Para novas ordens se DD > 8%

### Limitações
- Máximo 3 posições simultâneas
- Evita correlação (EURUSD + GBPUSD mesma direção)
- Filtro de spread e horário

## 🧠 Machine Learning (Opcional)

O sistema inclui um filtro ML opcional:
- **Modelo**: Logistic Regression (class weights balanced)
- **Features**: Retornos, ATR, ROC, RSI, slope EMAs, horário, volatilidade
- **Target**: Direção do retorno t→t+20
- **Thresholds**: Long se p>0.55, Short se p<0.45

Para ativar: `USE_ML_FILTER=true` no .env

## 📈 Walk-Forward Testing

Configuração padrão:
- **Treino**: 6 meses
- **Teste**: 1 mês
- **Método**: Janelas rolantes
- **Output**: CSV consolidado + gráfico equity curve OOS

```bash
make walkforward
```

## 🔍 Stress Testing

Testa robustez com:
- Comissão +20%
- Slippage +50%
- Comparação de métricas (Sharpe, DD, PF)

```bash
make stress
```

## 🧪 Testes

Execute todos os testes:
```bash
make test               # Todos os testes
make test-unit          # Testes unitários
make test-integration   # Testes de integração
make test-coverage      # Testes com coverage
make test-fast          # Testes rápidos
```

### Estrutura de Testes

- **`test_features.py`**: Cálculo de features técnicas
- **`test_risk_manager.py`**: Funcionalidade de gestão de risco
- **`test_strategies.py`**: Comportamento das estratégias
- **`test_config.py`**: Gestão de configuração
- **`test_integration.py`**: Testes end-to-end do sistema

### Dados de Teste

Os testes usam dados sintéticos de forex que simulam:
- Movimentos realistas de preços com tendências e reversões
- Várias condições de mercado (trending, lateral, volátil)
- Múltiplos pares de moedas com características diferentes
- Eventos de notícias e anomalias de mercado

Testes incluem:
- ✅ Features sem look-ahead bias
- ✅ ML treino/predição
- ✅ Algoritmo abre/fecha ordens
- ✅ Risk manager sizing e circuit breakers
- ✅ Validação de configuração
- ✅ Tratamento de erros e resiliência

## 📝 Comandos Makefile ✨ **ATUALIZADOS**

```bash
# QA & Qualidade (NOVO!)
make qa              # 🔍 QA Gate completo (CRÍTICO)
make qa-fix          # 🔧 Correções automáticas

# Capital.com Integration (NOVO!)
make capital-test    # 🔌 Teste integração Capital.com
make capital-demo    # 💹 Demo trading Capital.com
make capital-deps    # 📦 Instalar dependências

# Sistema Original
make setup           # Setup completo (deps + LEAN CLI)
make lint            # Lint com ruff
make fmt             # Format com black
make test            # Execute testes
make backtest        # Execute backtest
make walkforward     # Execute walk-forward
make stress          # Execute stress test
make paper           # Execute paper trading
make clean           # Limpa output/
```

## 🔧 Troubleshooting ✨ **EXPANDIDO**

### QA Gate falhou
```bash
make qa-fix          # Corrige automaticamente
make qa              # Re-executa validação
```

### Capital.com setup
```bash
# 1. Instalar dependências
make capital-deps

# 2. Configurar .env
CAPITAL_USERNAME=seu_usuario
CAPITAL_PASSWORD=sua_senha  
CAPITAL_API_KEY=sua_api_key

# 3. Testar
make capital-test
```

### LEAN CLI não encontrado
```bash
./scripts/install_lean_cli.sh
```

### Erro de credenciais OANDA
- Verifique .env com credenciais válidas
- Confirme que está usando environment "practice"
- Teste conexão: https://api-fxpractice.oanda.com/v3/accounts

### Dados insuficientes
- Verifique conexão com internet
- LEAN baixa dados automaticamente
- Para dados históricos extensos, considere data provider premium

---

## 🏆 **RESUMO FINAL - SISTEMA COMPLETO**

### ✅ **O que você tem agora:**

🧠 **ML/AI Pipeline Enterprise (11 módulos)**
- Feature engineering avançado
- Ensemble models calibrados  
- Drift detection automático
- Feature store centralizado

🛡️ **QA Gate Rigoroso (Zero tolerância)**
- Anti look-ahead validation
- DRY code scanning
- Config consistency
- E2E integration testing

💼 **Dual Broker Architecture**
- OANDA (original) + Capital.com (novo)
- WebSocket real-time Capital.com
- Drop-in broker switching
- Production-ready APIs

🔧 **Enterprise Features**
- Risk management automático
- Walk-forward validation
- Stress testing
- Paper trading

### 🚀 **Ready to Deploy!**

```bash
# Validar sistema
make qa

# Testar Capital.com (opcional)
make capital-test

# Executar backtest
make backtest

# Deploy em produção quando pronto!
```

**🎉 PARABÉNS! Sistema forex de nível enterprise completo e pronto para usar!**

## 🚦 Próximos Passos

### Paper Trading → Live
1. Execute paper trading por 4-8 semanas
2. Valide métricas vs backtest
3. Configure conta OANDA live
4. Altere OANDA_ENVIRONMENT=live no .env
5. Monitore por algumas semanas antes de aumentar capital

### Melhorias Futuras
- [ ] Integração calendário econômico real (Economic Calendar API)
- [ ] Notificações Telegram/Discord
- [ ] Dashboard web para monitoramento
- [ ] Mais estratégias (arbitragem, carry trade)
- [ ] Otimização de parâmetros automática
- [ ] Análise de regime de mercado

## 📄 Licença

MIT License - veja LICENSE para detalhes.

## 📞 Suporte

1. Verifique logs em `/output/`
2. Execute testes: `make test`
3. Consulte documentação LEAN: https://www.quantconnect.com/docs
4. Issues no GitHub

---

**⚠️ AVISO DE RISCO**: Trading de Forex envolve risco significativo. Use apenas capital que pode perder. Teste extensivamente em paper trading antes de usar capital real.#   B o t - F o r e x  
 