---
layout: post
title: "Encerramento do Projeto: Resultados Finais e Conclusões do GASr"
date: 2026-12-14
---

# Encerramento do Projeto GASr — Resultados Finais e Conclusões

**Disciplina:** Oficina de Integração (ELE64 / EEX22) — Engenharia Eletrônica (UTFPR - Curitiba)  
**Orientador:** Prof. Dr. César Manuel Vargas Benítez  
**Equipe:** Adrian Valt Hohmann, Fabio Manoel Pittner, Luiz Henrique de Souza Correia e Rafael Jonathan da Silva  
**Data:** 14/12/2026  

---

## 1. Visão Geral da Entrega Final

Com a conclusão dos testes integrados em pista e a entrega do Relatório Final, encerramos o ciclo de desenvolvimento do **GASr (Guardião Automatizado Sobre Rodas)**. O projeto atingiu integralmente o objetivo de conceber uma plataforma robótica móvel autônoma do tipo seguidor de linha voltada à inspeção periódica de rotas industriais e ao monitoramento ambiental setorizado em tempo real.

<p align="center">
  <img src="/BlogGASr/assets/images/Foto_carrinho.jpeg" alt="Protótipo físico finalizado do GASr em operação" width="80%">
</p>

A arquitetura distribuída em dois nós baseados no microcontrolador **ESP32** gerenciados pelo **FreeRTOS** mostrou-se decisiva para a estabilidade do sistema:

* **Nó Móvel (ESP32 Escravo):** Responsável pelo controle diferencial em malha fechada com barra infravermelha QRE1113 de 8 canais, acionamento dos motores DC via ponte H TB6612FNG e máquina de estados de localização por setores no *Core 1*, mantendo a comunicação Wi-Fi dedicada no *Core 0*.
* **Nó Supervisor (ESP32 Mestre):** Dedicado à leitura contínua de temperatura, umidade e pressão (BME280) e concentração relativa de gases inflamáveis e tóxicos (sensores MQ-2, MQ-4, MQ-135 e MQ-136), além do controle dos 8 LEDs RGB de sinalização e hospedagem do painel supervisório web.

---

## 2. Síntese dos Resultados Alcançados

Ao longo das etapas de validação unitária e integração completa, todos os requisitos funcionais e não funcionais estabelecidos na proposta foram verificados com êxito:

| Critério Avaliado | Solução Implementada | Resultado Obtido |
| :--- | :--- | :--- |
| **Seguimento de Linha** | Controle diferencial via PWM com barra QRE1113 (canais centrais) | Trajetória estável em retas e curvas sem perda de linha |
| **Identificação de Setores** | Marcas transversais laterais (25 mm) + *debounce* temporal de 1,5 s | 100% de precisão nas transições entre setores |
| **Segurança e Parada** | Chave física de corte nas baterias 18650 + comando remoto HTTP | Interrupção imediata da tração em ambos os modos |
| **Monitoramento Ambiental** | Sensor BME280 ($\pm 1,0\,^\circ\text{C}$) e arranjo multissensorial MQ | Detecção rápida de variações térmicas e gases com trava visual de alerta |
| **Supervisório Web** | Interface embarcada com histórico circular das últimas 8 passagens | Telemetria fluida sem interferência na malha de controle motor |
| **Viabilidade Econômica** | Componentes comerciais de baixo custo e chassi acrílico 2WD | Custo básico total de **R$ 615,00** (dentro da reserva de R$ 700,00) |

---

## 3. Trabalhos Futuros

Como perspectivas de evolução do protótipo para operação contínua em ambientes fabris de grande porte, destacam-se quatro frentes principais:

1. **Placa de Circuito Impresso (PCB) Dedicada:** Substituir as montagens em placa perfurada e chicotes por uma PCB projetada sob medida, aumentando a confiabilidade mecânica frente a vibrações.
2. **Estação de Recarga Autônoma:** Implementar acoplamento elétrico no setor inicial da pista para recarga automática das baterias 18650 sem intervenção humana.
3. **Detecção e Desvio de Obstáculos:** Incorporar sensores ultrassônicos ou LiDAR de curto alcance para parada preventiva caso objetos ou operadores obstruam o trajeto.
4. **Protocolos Industriais e Nuvem:** Expandir a telemetria para suportar **MQTT** com criptografia TLS e armazenamento em banco de dados em nuvem para auditoria histórica de longo prazo.
   

---

## 4. Agradecimentos e Documentação Completa

Agradecemos à **Universidade Tecnológica Federal do Paraná (UTFPR)**, ao **Departamento Acadêmico de Eletrônica (DAELN)** e ao **Prof. Dr. César Manuel Vargas Benítez** pela orientação técnica e suporte durante todo o desenvolvimento da disciplina.

Todo o histórico de evolução do projeto — desde a concepção da arquitetura, montagem mecânica e desenvolvimento de firmware até os vídeos de demonstração — permanece registrado neste repositório para consulta pública.

> 📄 **[Baixar Relatório Final Completo (PDF)](/BlogGASr/assets/RelatorioFinalGASr.pdf)**
