# Registro de Decisões do Projeto (ADR) - PertoDeMim

Este documento resume as escolhas técnicas feitas durante a Sprint 0 para garantir a clareza e o profissionalismo do projeto.

## 1. Escolha de Mercado (Benchmark)
**Decisão:** Foco hiperlocal.
**Motivo:** Diferenciação das plataformas globais (Fiverr/Workana) e nacionais generalistas (GetNinjas), focando na simplicidade para o prestador informal do bairro.

## 2. Hospedagem (Deploy)
**Decisão:** Railway.
**Motivo:** Facilidade de uso para desenvolvedores iniciantes e suporte nativo ao MySQL com plano gratuito.

## 3. Banco de Dados
**Decisão:** MySQL.
**Motivo:** Utilização da mesma engine em ambiente de desenvolvimento (local) e produção (nuvem) para evitar erros de compatibilidade.

## 4. Segurança e Configuração
**Decisão:** Variáveis de ambiente via `.env` e biblioteca `python-dotenv`.
**Motivo:** Proteção de dados sensíveis e credenciais, impedindo que senhas sejam expostas no repositório público.

## 5. Estratégia de Git
**Decisão:** Uso de Conventional Commits e fluxo de branches (main/develop).
**Motivo:** Organização seguindo padrões reais de mercado, facilitando a leitura por outros desenvolvedores ou recrutadores.
