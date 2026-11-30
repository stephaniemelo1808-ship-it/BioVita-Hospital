```markdown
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

Desenvolvimento de plataforma web integrada para clínicas e hospitais, contemplando **agendamento dinâmico de consultas**, **Prontuário Eletrônico do Paciente (PEP)**, **prescrições digitais** e **dashboard administrativo**. A solução foi concebida para resolver gargalos comuns em sistemas de saúde legados — como lentidão e interfaces confusas — priorizando agilidade, usabilidade e conformidade com os princípios de proteção de dados sensíveis (**LGPD**).

O desenvolvimento seguiu metodologia ágil (**Scrum**) e contemplou levantamento de requisitos, prototipação no **Figma**, **modelagem e estruturação de banco de dados relacional (MySQL)** e **desenvolvimento back-end em PHP com controle de perfis de acesso**.

---

## ✨ Principais Funcionalidades

### 🔐 Controle de Acesso por Perfis
- Autenticação segura com segregação de permissões entre **Administrador**, **Médico** e **Recepção**, garantindo que cada perfil acesse apenas os módulos pertinentes à sua função.

### 📅 Agendamento Dinâmico de Consultas
- Marcação e acompanhamento de status de consultas (*Agendada, Confirmada, Em Andamento, Concluída, Cancelada*).
- Rotinas lógicas em PHP para bloqueio de conflitos de horários em tempo real e visualização em **calendário mensal/diário**.

### 🩺 Prontuário Eletrônico do Paciente (PEP) & Prescrições
- Cadastro completo de pacientes (CPF, CNS, tipo sanguíneo, endereço, contato) e profissionais médicos (CRM, UF, UBS).
- Registro de anotações clínicas, diagnósticos, agendamento de retorno e emissão de **prescrições médicas digitais** vinculadas ao histórico da consulta.

### 📊 Painel Administrativo (MedSystem)
- Dashboard gerencial com indicadores operacionais (total de pacientes, médicos ativos, consultas e novos agendamentos).
- Gráfico de fluxo semanal de atendimento, monitoramento de sessões ativas e exportação de relatórios para Excel.

---

## 🗄️ Modelagem do Banco de Dados (MySQL)

O banco de dados relacional foi estruturado para assegurar integridade referencial entre pacientes, profissionais e atendimentos:

| Tabela | Descrição |
| :--- | :--- |
| `login` | Controle de credenciais e perfis de acesso (`Administrador`, `Médico`, `Recepção`). |
| `registro_usuario` | Dados cadastrais dos pacientes (`id`, `nome`, `cpf`, `csn`, `telefone`, `endereco`, `dt_nasc`, `tipo_sanguineo`). |
| `registro_medico` | Dados profissionais dos médicos vinculados ao login (`id_med`, `id_log`, `cpf`, `crm`, `uf`, `ubs`). |
| `consultas` | Gerenciamento da agenda clínica (`id_consulta`, `id_paciente`, `id_log_medico`, `data_hora_consul`, `status_consulta`, `observacoes`, `data_retorno`). |
| `prescricoes` | Histórico de medicamentos, dosagens e instruções emitidas por consulta (`id`, `id_consulta`, `medicamento`, `dosagem`, `instrucoes`). |

---
