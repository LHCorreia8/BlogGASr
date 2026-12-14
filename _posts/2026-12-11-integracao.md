---
layout: post
title: "Vídeo de Integração: O GASr em Operação Completa"
date: 2026-12-13
---

# Integração Final e Demonstração em Vídeo do GASr

**Disciplina:** Oficina de Integração (ELE64) — Engenharia Eletrônica (UTFPR - Curitiba)  
**Equipe:** Adrian Valt Hohmann, Fabio Manoel Pittner, Luiz Henrique de Souza Correia e Rafael Jonathan da Silva  
**Data:** 13/12/2026  

---

## 1. Visão Geral da Integração

Após o desenvolvimento modular da estrutura mecânica, do firmware embarcado e da interface de supervisão, concluímos a etapa de **integração completa do GASr (Guardião Automatizado Sobre Rodas)**. 

O vídeo abaixo demonstra o sistema operando de forma autônoma em pista, unindo locomoção, identificação de setores, sensoriamento ambiental em tempo real e comunicação sem fio com a central de controle.

<div align="center">
  <iframe width="360" height="640" src="https://www.youtube.com/embed/0P-TLcQie6g?si=xlqnOCktg42M81Ug" title="Vídeo de Integração GASr" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

---

## 2. Subsistemas Validados em Conjunto

Durante os testes integrados registrados na demonstração, foram validados simultaneamente os seguintes módulos:

* **Locomoção e Seguimento de Linha (ESP32 Escravo):** Controle de velocidade e trajetória via PWM no driver Ponte H, utilizando a leitura da barra de sensores infravermelhos para manter o carrinho centralizado no percurso.
* **Identificação de Setores:** Reconhecimento das marcas de referência na pista e transição automática da máquina de estados de localização (`Setor 1` até `Setor N`).
* **Sensoriamento Ambiental (ESP32 Mestre):** Aquisição contínua de temperatura, umidade e pressão atmosférica (BME280), somada ao monitoramento da qualidade do ar e gases inflamáveis/tóxicos (sensores da família MQ).
* **Telemetria e Controle Remoto:** Transmissão via Wi-Fi dos dados coletados para o dashboard web em tempo real, incluindo a resposta imediata ao comando de parada remota e o corte físico de segurança.

---

## 3. Considerações Finais

A arquitetura distribuída entre dois microcontroladores ESP32 operando com **FreeRTOS** garantiu que as tarefas críticas de controle dos motores no *Core 1* não sofressem atrasos causados pelas rotinas de leitura de gases ou comunicação Wi-Fi no *Core 0*, consolidando o protótipo para a entrega final da disciplina.
