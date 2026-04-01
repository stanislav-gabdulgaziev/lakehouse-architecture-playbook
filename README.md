# 📚 Lakehouse: целевые сценарии применения — полезные материалы

Подборка ключевых статей и материалов по теме **Lakehouse vs Data Warehouse**.

Список включает:
- фундаментальные работы (Databricks, Inmon)
- практические наблюдения индустрии
- инженерные проблемы (performance, storage)
- сравнительные исследования

---

## 🔹 1. What is a Data Lakehouse?
https://www.databricks.com/blog/2020/01/30/what-is-a-data-lakehouse.html

📌 Первая статья Databricks, в которой вводится понятие **Lakehouse**.  
Содержит оригинальную концепцию без последующих интерпретаций и искажений.  
Рекомендуется как отправная точка.

---

## 🔹 2. Lakehouse: A New Generation of Open Platforms
https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf

📌 Академическое развитие идеи Lakehouse.  
Более формализованное и комплексное описание архитектуры, включая:
- ACID-транзакции
- объединение DWH и ML
- архитектурные принципы

---

## 🔹 3. The Lakehouse Architecture: 3 Years After the Hype
EN: https://medium.com/@reliabledataengineering/the-lakehouse-architecture-3-years-after-the-hype-08f3898bd9de  
RU: https://habr.com/ru/articles/1000506/

📌 Рефлексия индустрии спустя несколько лет после появления концепции.  
Очень важный материал:
- показывает реальные ограничения
- снимает “розовые очки”
- помогает понять, где Lakehouse действительно оправдан

---

## 🔹 4. Влияние маленьких файлов на Big Data: HDFS vs S3
https://habr.com/ru/companies/arenadata/articles/915684/

📌 Практическая инженерная проблема Lakehouse-подхода.  
Разбирает:
- проблему small files
- ограничения object storage
- влияние на производительность и latency

---

## 🔹 5. Comparative Analysis of Data Lakes and Data Warehouses for Machine Learning
https://www.ijfmr.com/papers/2025/2/38869.pdf

📌 Сравнительное исследование Data Lake и Data Warehouse в контексте ML.  
Показывает, что выбор архитектуры зависит от сценария и не является универсальным.

---

## 🔹 6. The Data Lakehouse: Data Warehousing and More
https://arxiv.org/pdf/2310.08697

📌 Современный обзор концепции Lakehouse.  
Обобщает:
- архитектурные подходы
- преимущества и ограничения
- роль Lakehouse в современной аналитике

---

## 🔹 7. The Data Lakehouse — взгляд Bill Inmon
PDF: https://drive.google.com/file/d/1bURUyz-zSSCdT_k-MNjuFO0Gbq4vDkvt  
Видео: https://www.youtube.com/watch?v=hUj4Nqwz3GQ  

📌 Взгляд “отца Data Warehouse”.  
Критический и зрелый анализ концепции Lakehouse:
- где он полезен
- где переоценён
- как вписывается в классические подходы
