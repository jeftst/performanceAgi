# Testes de Performance – JMeter

Este repositório contém o plano de testes e os resultados das execuções de performance utilizando o Apache JMeter.
Teste de Performance e Stresse das requisiçoes de compra do "https://www.blazedemo.com ".

---

## 📌 Ferramentas utilizadas
- Apache JMeter 5.6.3
- Java 17+
- Plugin Manager (Throughput Shaping Timer)

---

## 🚀 Como executar o teste

### 1. Instale o JMeter
Baixe em: https://jmeter.apache.org  
Extraia o arquivo em uma pasta especifica;

Baixe o JAR gerenciador de Plugins em: https://jmeter-plugins.org/wiki/PluginsManager/
Mova o arquivo plugins-manager.jar para pasta ".../apache-jmeter-5.6.3/lib/ext/"

Execute:

bin/jmeter.bat


### 2. Abra o plano de teste
Menu:  
**File → Open → test-plan.jmx**


### 3. Execute
Clique em **Start (Ctrl + R)**.

Os resultados serão gerados em:
/results/load-test
/results/spike-test


---

## 📊 Relatório de Execução

### ✔ Load Test – 250 RPS
- Request/s: ~250
- Erros: 0% (Sem erros)
- Tempo médio de resposta: 329,00 ms
- P90: 	460,00 ms

Resultados completos em:
`/results/load-test/`

<img width="1907" height="1064" alt="image" src="https://github.com/user-attachments/assets/b0b9e3b3-e2f8-4a78-bb4f-f0b68f7f7321" />

---

### ✔ Spike Test
- Pico: 500 usuários
- Ramp-up: 10 segundos
- Erros: 0,05%
- RPS 
Start RPS	End RPS	Duration (seconds)	Descrição
10			10		30					Carga base suave por 30s.
10			500		10					O PICO: Subida brusca para 500 RPS em 10s.
500			500		20					Mantém o pico por 20s.
500			10		10					Queda brusca de volta à carga base.
10			0		10					Término do teste.

Resultados completos em:
`/results/spike-test/`

<img width="1727" height="1927" alt="spike_report" src="https://github.com/user-attachments/assets/74e5503c-954f-4cea-be48-2cf54d56a7fe" />

---

## ✔ Considerações finais

- O objetivo foi validar estabilidade sob carga constante e explosões de tráfego.
- O sistema se mostrou estável dentro dos limites configurados.
- Arquitetura e configuração do JMeter foram organizadas para permitir fácil replicação.

---

## 📁 Estrutura do projeto

.
├── test-plan.jmx
├── results/
│ ├── load-test/
│ └── spike-test/
└── README.md
