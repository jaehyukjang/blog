---
title: "About"
description: "AFINIT에서 Data Engineering 팀을 리딩하며 핀테크 데이터 플랫폼을 만들고 운영하는 장재혁의 소개와 글 모음입니다."
layout: "single"
ShowToc: false
ShowReadingTime: false
hideDescription: true
comments: false
---

안녕하세요, 장재혁입니다.

AFINIT에서 Data Engineering 팀을 리딩하고 있습니다. 인도 시장의 핀테크 서비스인 True Balance와 True Credit의 데이터 플랫폼을 수집과 스트리밍부터 저장, ELT, 거버넌스, 모니터링까지 맡고 있고, 설계와 운영, 장애 대응에도 직접 참여합니다.

결제와 대출 데이터를 다루다 보니 파이프라인이 잘 도는지만큼 데이터가 정확한지, 누가 어떤 데이터에 접근하는지를 중요하게 봅니다. 요즘은 AI agent를 새로운 데이터 소비자로 보고, 이들이 통제된 범위 안에서 데이터를 찾고 쓸 수 있는 AI-ready 데이터 플랫폼을 만드는 데 관심이 많습니다.

운영하면서 배운 것들을 틈틈이 기록해보려 합니다.

## Tech Stack

- **Processing:** Spark, PySpark, Flink, dbt, EMR
- **Streaming & CDC:** Debezium, Kafka, Kinesis, NiFi
- **Storage & DW:** S3, Athena, Glue, Iceberg, DynamoDB, OpenSearch
- **Orchestration:** Airflow
- **DevOps & Infra:** Docker, Jenkins, SAM, CloudFormation, Lake Formation
- **Monitoring:** Prometheus, Grafana, CloudWatch, Kibana
- **Cloud:** AWS
- **Languages:** Python, SQL

## Writing

### Start here

- [CDC 파이프라인의 숨겨진 비용](/posts/cdc-small-file-hidden-cost/) — 데이터 플랫폼의 숨은 비용을 추적한 과정
- [Debezium은 소스를 그대로 복제하지 않는다](/posts/debezium-cdc-silent-data-errors/) — 정상처럼 보여도 데이터를 검증해야 하는 이유
- [OpenClaw로 AIOps 하기](/posts/aiops-with-openclaw/) — AI 에이전트를 팀 운영에 붙이며 바꾼 선택들

### AFINIT 기술 블로그

- [AIOps로 가는 세 가지 질문](https://blog.afinit.com/aiops-agent-architecture)
- [AI-Ready Data Platform으로 가는 세 가지 질문](https://blog.afinit.com/ai-ready-data-platform)
- [Apache Iceberg 테이블 운영 실전기: 스냅샷 관리부터 Compaction까지](https://blog.afinit.com/apache-iceberg-table-operations)
- [CDC가 데이터 플랫폼을 바꾸는 방식: CDC-based Incremental Replication](https://blog.afinit.com/cdc-incremental-replication)
- [CDC 파이프라인을 Debezium과 Flink로 재설계한 이유](https://blog.afinit.com/cdc-pipeline-debezium-flink)
- [NiFi에서 Apache Flink로, 실시간 SMS 파이프라인 개선기](https://blog.afinit.com/nifi-apache-flink-sms-pipeline)

## Contact

- [LinkedIn](https://linkedin.com/in/jaehyuk-jang-bab185178)
- [GitHub](https://github.com/jaehyukjang)
- Email: jjhyuk92@gmail.com
