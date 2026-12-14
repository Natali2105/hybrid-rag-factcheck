# Журнал экспериментов и сравнение подходов

## 1. Поисковый этап (Retrieval & Reranking)
*Сравнение BM25, Dense Retrieval, гибридного объединения (RRF) и дообученного Cross-Encoder реранкера.*

| Метод | Recall@3 | Recall@10 | MRR@10 |
| :--- | :---: | :---: | :---: |
| BM25 | — | — | — |
| Dense (`rubert-tiny2` / `e5`) | — | — | — |
| Hybrid (BM25 + Dense, RRF) | — | — | — |
| Hybrid + Fine-tuned BERT Reranker | — | — | — |

## 2. Генерация и контроль галлюцинаций (LoRA + Agent)
*Оценка качества ответов на тестовой выборке с помощью LLM-as-a-Judge (шкала 0–2).*

| Конфигурация | Faithfulness | Completeness | Refusal Accuracy |
| :--- | :---: | :---: | :---: |
| Base LLM + Hybrid RAG | — | — | — |
| LoRA Fine-tuned LLM + Reranker | — | — | — |
| Full Agentic Pipeline (Verification + Rewrite) | — | — | — |
