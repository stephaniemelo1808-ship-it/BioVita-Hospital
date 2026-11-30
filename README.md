# 🏥 BioVita-Hospital — Sistema Web de Gestão Hospitalar

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)

> **Projeto Acadêmico — Universidade Nove de Julho (UNINOVE)**  
> Disciplina: *Planejamento em Informática Voltado para Gestão de Saúde* — Análise e Desenvolvimento de Sistemas (2026)  
> Orientador: *Prof. Dr. Wanderley da Silva Junior*

---

## 📋 Sobre o Projeto

O **BioVita-Hospital** é uma plataforma web integrada desenvolvida para otimizar a rotina operacional e clínica de clínicas e hospitais. O sistema centraliza todas as etapas do atendimento — desde o agendamento de consultas na recepção, passando pelo registro clínico no Prontuário Eletrônico do Paciente (PEP), até a emissão de prescrições digitais e o acompanhamento gerencial.

Projetado para contornar a lentidão e a complexidade de sistemas de saúde legados, o projeto prioriza agilidade, clareza na navegação, integridade de dados e controle rigoroso de acesso em conformidade com os princípios da **LGPD**.

---

## ⚙️ Como o Sistema Funciona (Fluxo Operacional)

A arquitetura do sistema divide-se em três perfis de acesso distintos (`Administrador`, `Médico` e `Recepção`), garantindo que cada usuário visualize e opere apenas os recursos pertinentes à sua função:

### 1. Autenticação e Controle de Acesso
* Ao acessar a plataforma, o usuário realiza login com suas credenciais validadas na tabela `login`.
* O sistema identifica o `tipo_usu` (*Administrador*, *Médico* ou *Recepção*) e direciona o profissional para seu respectivo ambiente de trabalho, protegendo informações clínicas sensíveis contra acessos não autorizados.

### 2. Agendamento Dinâmico de Consultas
* A **Recepção** realiza o cadastro completo do paciente (nome, CPF, CNS, data de nascimento, endereço, telefone e tipo sanguíneo).
* Ao marcar uma consulta, rotinas lógicas em **PHP** verificam a disponibilidade na agenda do médico escolhido, bloqueando conflitos de horários em tempo real.
* Cada atendimento recebe um status dinâmico (`Agendada`, `Confirmada`, `Em Andamento`, `Concluída` ou `Cancelada`), atualizando automaticamente a grade diária e o calendário mensal do consultório.

### 3. Atendimento Clínico, Prontuário Eletrônico (PEP) e Prescrições
* Na **Área do Médico**, o profissional visualiza sua fila de atendimentos do dia, filtra consultas por status ou período e seleciona o paciente em atendimento.
* Durante a consulta, o médico registra sintomas, diagnóstico, conduta médica e agenda datas de retorno diretamente no **Prontuário Eletrônico**.
* Ao final do atendimento, o médico pode emitir **prescrições digitais** vinculadas à consulta, especificando medicamentos, dosagens e instruções de uso, mantendo todo o histórico médico centralizado e rastreável.

### 4. Gestão Administrativa e Indicadores (MedSystem)
* No **Painel de Controle do Administrador**, o gestor acompanha métricas consolidadas da operação em tempo real: total de pacientes cadastrados, médicos ativos, consultas realizadas e novos agendamentos.
* O painel também oferece visualização do **fluxo semanal de atendimento**, monitoramento de sessões ativas da equipe e exportação de relatórios operacionais para planilhas.

---

## 🗄️ Estrutura do Banco de Dados (MySQL)

A persistência das informações é sustentada por um banco de dados relacional composto por cinco tabelas principais:

| Tabela | Responsabilidade no Fluxo |
| :--- | :--- |
| `login` | Gerencia credenciais de acesso e perfis de permissão (`Administrador`, `Médico`, `Recepção`). |
| `registro_usuario` | Armazena os dados cadastrais e clínicos básicos dos pacientes (`id`, `nome`, `cpf`, `csn`, `telefone`, `endereco`, `dt_nasc`, `tipo_sanguineo`). |
| `registro_medico` | Vincula os profissionais de saúde ao sistema com seus registros profissionais (`id_med`, `id_log`, `cpf`, `crm`, `uf`, `ubs`). |
| `consultas` | Controla todo o ciclo de vida dos agendamentos entre paciente e médico (`id_consulta`, `id_paciente`, `id_log_medico`, `data_hora_consul`, `status_consulta`, `observacoes`, `data_retorno`). |
| `prescricoes` | Registra os medicamentos, dosagens e instruções prescritos em cada consulta (`id`, `id_consulta`, `medicamento`, `dosagem`, `instrucoes`, `data_prescricao`). |

---

## 👥 Equipe e Responsabilidades (UNINOVE — ADS 2026)

| Integrante | RA | Atuação no Projeto |
| :--- | :--- | :--- |
| **João Vitor do Nascimento Saravalli** | 925115398 | Administrador do Banco de Dados, Desenvolvedor Back-End e Analista de Requisitos |
| **Stephanie Lorrane da Silva Melo** | 925114433 | Desenvolvedora Front-End |
| **Sabrina Leite de Souza** | 924113945 | Desenvolvedora Front-End |
| **Débora Sampaio Mesquita de Carvalho** | 925114027 | Dados e Documentação |
```[cite: 18]
