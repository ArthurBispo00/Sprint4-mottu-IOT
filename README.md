# 🚀 MOTTU: Ecossistema 360° de Gestão e Localização Veicular

### *Da precisão do rastreamento Indoor (Radar Motu) ao controle total da frota (Mottu Web).*


## 👨‍💻👩‍💻👩‍💻 Equipe de Desenvolvimento**

| Nome                  | RM     | Turma   |                                                                                      
| Paulo André Carminati | 557881 | 2-TDSPZ | 
| Arthur Bispo de Lima  | 557568 | 2-TDSPV | 
| João Paulo Moreira    | 557808 | 2-TDSPV |

---

![Arquitetura da Solução Radar Motu](./assets/Image/arquitetura-solucao.png)
*Diagrama da arquitetura da solução, demonstrando o fluxo de dados do dispositivo IoT (TAG BLE) até a interface do operador.*

---

## 📋 Tabela de Conteúdos

Visão Geral do Projeto (Solução 360°)

Arquitetura Integrada e Fluxo de Dados

Componente IoT & Operacional (Radar Motu)

Componente Gerencial & Administrativo (Mottu Web)

Atendimento aos Critérios da Sprint Final (4)

Demonstração Final em Vídeo

Tecnologias Utilizadas

Estrutura do Projeto

Como Rodar o Projeto
---

## 1. Visão Geral do Projeto

. Visão Geral do Projeto (Solução 360°)
O Ecossistema Mottu é a solução completa e final para o desafio de gestão de pátios. O projeto evoluiu de um sistema de localização (Radar Motu) para uma plataforma de gerenciamento total (Mottu Web) que utiliza a localização precisa como seu principal insumo.

O sistema se divide em dois pilares interligados, garantindo a funcionalidade Ponta a Ponta:

1. Radar Motu (IoT & Mobile): Focado na captura de dados físicos (RSSI via ESP32) e na operação em campo (App de localização e radar de proximidade).

2. Mottu Web (Java & Dashboard): Focado na gestão administrativa (clientes, veículos, pátios), segurança e persistência de longo prazo no Oracle Database.

Essa integração demonstra a coerência e o domínio técnico em múltiplas disciplinas, essenciais para a avaliação final.

## 2. Arquitetura Integrada e Fluxo de Dados

A arquitetura do projeto final é composta por dois backends trabalhando em sinergia, garantindo a separação de responsabilidades (SoC).

Fluxo de Comunicação de Dados
Captura de Dados (Hardware): As Âncoras ESP32 capturam o RSSI da TAG BLE (moto).

API IoT (Python/FastAPI): O radarmotu-api recebe os dados de RSSI, calcula a coordenada (X, Y) do veículo via triangulação e armazena o dado de localização em um banco de dados local (SQLite).

Integração (Java/Spring Boot): O Mottu Web (o backend Java) atua como a API Mestra. Ele consome os dados de localização (X, Y) do radarmotu-api via endpoint dedicado e os associa às entidades de gestão (Veículos, Pátios, etc.) persistidas no Oracle Database.

Interfaces:

O radarmotu-app (Mobile) consome a posição X, Y do backend Python para a interface de campo.

O Dashboard Web (Java/Thymeleaf) exibe a localização em tempo real (consumida do Python) juntamente com as informações de gestão (status, clientes, etc.) do Oracle.

### Camada de Processamento (Backend - O Cérebro da Operação)

* **`radarmotu-api` (FastAPI/Python):** O backend é onde a inteligência da solução reside. Ele é responsável por:
    1.  **Ingestão de Dados:** Receber os valores de RSSI enviados pelas 4 âncoras via Wi-Fi.
    2.  **Cálculo de Triangulação:** Utilizar nossa **API de triangulação customizada** para processar os múltiplos valores de RSSI. O algoritmo calcula a posição (coordenadas X, Y) do dispositivo móvel no pátio com alta precisão.
    3.  **Lógica de Negócio:** Gerenciar a **API de reconhecimento de placas (OCR)**, associar veículos a TAGs e persistir todos os dados no banco de dados (`radarmotu.db`).

> **Ponto-chave:** O cálculo complexo de triangulação é centralizado no backend. Isso torna o hardware de ponta (âncoras) mais simples e de baixo custo, enquanto aproveita o poder de processamento do servidor.

### Camada de Apresentação (Frontend - A Interface do Operador)

* **`radarmotu-app` (React Native):** O aplicativo móvel é a interface homem-máquina (IHM) da nossa solução.
    * Ele **consome os dados já processados** pelo backend. Ao invés de receber dados brutos de RSSI, ele solicita à API a posição final da moto.
    * Sua principal função é **visualizar os dados**: exibir a localização no "Mapa do Pátio" e a proximidade no "Radar", garantindo uma experiência de usuário fluida e intuitiva.

## 3. Componente IoT & Operacional (Radar Motu)

O Radar Motu é o motor de localização de alta precisão do sistema.

Camada Física (Hardware)
Âncoras (4x ESP32): Atuam como gateways, escaneando o ambiente e enviando o RSSI da TAG via Wi-Fi.

TAG Móvel (ESP32): Simula o dispositivo rastreável acoplado à moto, transmitindo o sinal BLE.

Camada de Processamento (Backend Python)
radarmotu-api (FastAPI): Responsável exclusivo pela ingestão de telemetria e pelo Algoritmo de Triangulação customizado que calcula as coordenadas X, Y do veículo no pátio.

Camada de Operação (Frontend Mobile)
radarmotu-app (React Native): Oferece a interface ao operador:

Dashboard Mapa do Pátio: Visualização da coordenada X, Y do veículo em tempo real.

Radar de Proximidade: Ferramenta final de busca que exibe a Distância e o RSSI dinamicamente.

OCR (Reconhecimento de Placas): Agiliza a identificação do veículo no pátio.

## 4. Componente Gerencial & Administrativo (Mottu Web)

O Mottu Web é o sistema de gestão central, desenvolvido em Java com Spring Boot, que garante a robustez, segurança e persistência de todo o ambiente de negócios.

Principais Funcionalidades (Dashboard Gerencial)
Gestão de Entidades: CRUD completo para Pátios, Zonas, Boxes, Clientes e Veículos.

Persistência Corporativa: Utiliza Oracle Database 23c para armazenamento de dados críticos, gerenciado pelo Spring Data JPA e migrações Flyway.

Segurança Empresarial: Autenticação via Firebase Authentication e controle de acesso baseado em perfis (ADMIN, USUARIO) via Spring Security.

Frontend (Thymeleaf/Tailwind CSS): Interface web responsiva com Internacionalização (i18n), suportando Português, Inglês e Espanhol.

## 5. Atendimento aos Critérios da Sprint Final (4)

Critério de AvaliaçãoComo o Ecossistema Mottu Atende(até 60 pts) Funcionalidade técnica da solução (ponta a ponta)Fluxo de dados demonstrado: Hardware , API Python , API Java , App/Dashboard. O sistema opera em campo (localização) e no escritório (gestão), garantindo a funcionalidade completa.

(até 20 pts) Integração com demais disciplinas (App, API, Banco, DevOps)Nível Máximo de Integração: IoT (ESP32) + Mobile (React Native) + Backend (Python/FastAPI) + Backend Corporativo (Java/Spring Boot) + Banco de Dados (Oracle DB) + Segurança (Firebase). A comunicação entre os backends via endpoints dedicados é a prova da integração.(até 10 pts) Apresentação em vídeo (clareza, domínio, coesão)O vídeo demonstra o fluxo completo, desde a busca da moto no App até a consulta administrativa no Dashboard Web. 

Todos os membros do grupo participam da explicação e da demonstração.

(até 10 pts) Organização do repositório e documentaçãoRepositórios separados por disciplina (Radar Motu e Mottu Web), cada um com seu README detalhado e esta documentação unificada que explica a arquitetura completa.

## 6. Demonstração em Vídeo

Para uma visão completa e operacional da solução, unindo a precisão do Radar Motu e a gestão do Mottu Web, assista à nossa apresentação final.

> ### 🎥 **[ASSISTIR AO VÍDEO DE DEMONSTRAÇÃO NO YOUTUBE]**
> *https://youtu.be/Fv1Byv1YK8o*

---

## 7. Tecnologias Utilizadas

Este projeto foi construído com uma combinação de tecnologias de ponta, divididas entre as frentes IoT e Corporativa.

ChaveIoT & MobileESP32 (Âncoras/Tags), BLE, Python (FastAPI), React Native (Expo), SQLiteBackend Corporativo☕ Java 21, 🍃 Spring Boot 3, 🛡️ Spring Security, 🔥 Firebase Admin SDK, 🎨 ThymeleafBanco de Dados🗄️ Oracle Database 23c, 🔄 Flyway, Spring Data JPAFerramentas & DevOps

## 8. Estrutura do Projeto

O código-fonte está organizado em dois repositórios principais, refletindo a arquitetura de microserviços/sistemas acoplados que compõem a solução:

🌐 Repositório Mottu Web (Gerenciamento)
URL: https://github.com/carmipa/challenge_2025_2_semestre_mottu_sprint4/tree/main/Java_Advanced

Função: Contém o backend Java (Spring Boot) e o frontend web (Thymeleaf). É o ponto central para gestão, segurança e persistência de dados no Oracle DB.

📶 Repositório Radar Motu (IoT & Mobile)
URL: https://github.com/ArthurBispo00/Sprint3-Radar-Mottu-IOT

Função: Contém o código do hardware (ESP32/Arduino), a API Python (FastAPI) de triangulação e o aplicativo mobile (React Native). É o motor de localização do sistema.

## 9. Como Rodar o Projeto

Devido à arquitetura integrada, o sistema requer a execução de dois backends e do App Mobile. Consulte os README específicos de cada repositório para detalhes de instalação e pré-requisitos.

Pré-requisitos Adicionais (Mottu Web)
☕ Java 21+

🗄️ Oracle Database 23c

🔥 Configuração do Firebase (Service Account e chaves)

Sequência de Execução
Inicie o Oracle Database.

Inicie o Backend Java (Mottu Web): Configure e execute MottuApplication.java (via IDE ou ./gradlew bootRun).

Inicie o Backend Python (Radar Motu - IoT API): Configure e execute uvicorn app.main:app --reload.

Inicie o Hardware (Âncoras e TAG): Ligue os dispositivos ESP32.

Inicie o Frontend Mobile (Radar Motu - App): Execute npx expo start e abra no emulador/dispositivo.

## 10. Como Rodar o Projeto app e api

Siga os passos abaixo para configurar e executar o ambiente de desenvolvimento completo em sua máquina local.

### Pré-requisitos
* **Node.js (LTS)** e **npm**
* **Python 3.9+** e **pip**
* **Git**
* **Android Studio** com um Emulador Android configurado (ou um dispositivo físico)
* **Expo Go App** instalado no seu dispositivo físico (caso opte por não usar o emulador)

---
### Passo 1: Clonar o Repositório
```bash
git clone [URL_DO_SEU_REPOSITORIO]
cd [NOME_DA_PASTA_DO_PROJETO]

### Passo 2: Configurar e Rodar o Backend (API)

# Navegue até a pasta da API
cd radarmotu-api

# Crie e ative um ambiente virtual
python -m venv venv
# No Windows:
.\venv\Scripts\activate
# No Linux/Mac:
# source venv/bin/activate

# Instale as dependências do Python
pip install -r requirements.txt

# Inicie o servidor de desenvolvimento
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

✅ Pronto! A API estará rodando e acessível na sua rede local. Anote o seu endereço de IP (ex: 192.168.1.10), você precisará dele no App.

### Passo 3: Configurar e Rodar o Frontend (App)

# Em um novo terminal, navegue até a pasta do App
cd radarmotu-app

# Instale as dependências do Node.js
npm install

# (Opcional) Se encontrar erros de dependência, use:
npm install --legacy-peer-deps

# Inicie o servidor do Expo
npx expo start

❗ Importante: Após iniciar o Expo, abra o arquivo radarmotu-app/config/env.ts (ou similar) e atualize o endereço da API para o IP da máquina onde o backend está rodando (ex: http://192.168.1.10:8000).


Após configurar o IP, você pode:

Escanear o QR Code com o app Expo Go no seu celular.

Ou, para rodar diretamente no emulador/dispositivo USB:

npx expo run:android
