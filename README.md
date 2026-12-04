# 🌪️ Civitas AI – Simulador de Evacuação Inteligente
 
> Projeto desenvolvido para a **Global Solution 2025/1 – FIAP**  
> 💻 Engenharia de Software | 2º Semestre | Turma: 2ESO-A

---

## 🧠 Sobre o Projeto

**Civitas AI** é um simulador de evacuação urbana criado para auxiliar a gestão pública em situações de desastres naturais como enchentes, terremotos ou calor extremo.

A solução permite **gerenciar rotas, abrigos e cidadãos** de forma inteligente, com base em critérios de risco, acessibilidade e capacidade de resposta.

---

## 🎯 Objetivos

- 📍 Simular evacuação de cidadãos com base em mobilidade e localização
- 🏕️ Gerenciar abrigos com recursos, acessibilidade e capacidade
- 🛣️ Controlar rotas de evacuação com riscos e bloqueios
- 💡 Propor um sistema educativo, social e tecnicamente viável

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Função                                  |
|------------|------------------------------------------|
| Java       | Lógica do sistema (console + POO)       |
| HTML/CSS   | Protótipo web visual e responsivo       |
| JavaScript | Dados simulados no frontend             |
| SQL        | Modelagem e simulação de banco de dados |
| Draw.io    | Diagrama de Classes (UML) e ERD         |

---

## 💻 Funcionalidades do Sistema

### 🎮 Simulador Java (Console)
- Cadastro, listagem, busca, atualização e exclusão de:
  - Cidadãos
  - Abrigos
  - Rotas
- Menu interativo no console com navegação por opção
- Separação de responsabilidades por classes:
  - `Entidades` → dados
  - `Serviços` → lógica
  - `Menu` → interface console

### 🗃️ Banco de Dados
- Modelagem com 3 tabelas:
  - `cidadao`, `abrigo`, `rota`
- Comandos SQL:
  - `CREATE TABLE`, `INSERT`, `UPDATE`, `DELETE`
- Diagrama ER gerado com Draw.io

### 🌐 Protótipo Web
- Página inicial explicando o sistema
- Dashboard com status de abrigos
- Mapa simulado com rotas e áreas afetadas
- Dados simulados via JavaScript

---

## 🧪 Como testar

### Simulador Java (console)

Pré-requisitos: JDK 17+ (qualquer JDK 8+ compila; JDK 17 é o padrão documentado aqui). Não há build tool, dependências externas nem banco de dados — os dados ficam em memória e são perdidos ao encerrar o programa.

```bash
cd codigo/Java/src
javac *.java
java Menu
```

Roteiro de teste no menu principal — `1` Cidadãos, `2` Abrigos, `3` Rotas, `0` Sair. Em cada submenu há cadastrar, listar, buscar por ID, atualizar, remover e voltar. Por exemplo: digite `1` para entrar em Cidadãos, `1` para cadastrar um cidadão, `2` para listar os cadastrados, `0` para voltar ao menu principal e `0` para sair.

### Protótipo web

As pastas `codigo/Web/` e `docs/` são cópias idênticas do mesmo protótipo (5 páginas: `index.html`, `dashboard.html`, `simulacao.html`, `relatorio.html` e `config.html`). Basta abrir `docs/index.html` no navegador — são arquivos estáticos, sem servidor e sem build; os dados são simulados via JavaScript em `docs/js/`.

### Banco de dados (opcional)

O script `banco_de_dados/banco_civitas.sql` contém a modelagem (DDL) e dados de exemplo (DML) das tabelas `cidadao`, `abrigo` e `rota`. Ele é só a modelagem — o CRUD do simulador Java roda em memória, sem conexão com banco.

---

## 🎬 Vídeo Pitch

📽️ Link: [`Clique aqui para assistir`](https://www.youtube.com/watch?v=nrKWgKUzS9M)  
📌 Demonstra:
- Funcionalidade do sistema no console
- Protótipo web e suas páginas
- Impacto social e técnico da solução

---

## 👥 Equipe

| Nome             | LinkedIn |
|------------------|----------|
| Yasmin Kimura    | [LinkedIn](https://www.linkedin.com/in/yasmin-kimura-b374b72b7/) |
| André Flores     | [LinkedIn](https://www.linkedin.com/in/andréflores/) |
| Roger Alencar    | [LinkedIn](https://www.linkedin.com/in/roger-alencar-it/) |
| Kevin Benevides | [LinkedIn](https://www.linkedin.com/in/kevinbenevidesdasilva/) |
| Arthur Corrêa | [LinkedIn](https://www.linkedin.com/in/arthurceicorrea/) | 
 
---

## ✅ Requisitos Atendidos

| Requisito                                      | Status |
|------------------------------------------------|--------|
| Diagrama de Classes UML                        | ✅     |
| Classes separadas com atributos e métodos      | ✅     |
| Operações de CRUD via console (sem banco)      | ✅     |
| Menu funcional para navegação                  | ✅     |
| Banco de dados com 3 tabelas e relacionamentos | ✅     |
| Script SQL com DDL e DML                       | ✅     |
| Protótipo web com mínimo 3 páginas             | ✅     |
| Link do vídeo pitch                            | ✅     |
| Arquivos organizados em `.zip` final           | ✅     |

---

## 📦 Entregáveis

🧾 `.zip` contendo:
- Código Java completo
- Protótipo Web
- Script SQL e Diagrama ER
- Diagrama UML
- Vídeo Pitch (link)
- Arquivo `grupo.txt` com informações da equipe

---

## ✨ Considerações Finais

**Civitas AI** é mais que um projeto acadêmico — é uma proposta de valor real para situações críticas enfrentadas por cidades brasileiras. Acreditamos que a tecnologia pode salvar vidas, e este projeto é um passo nessa direção.

---

🧡 Obrigado por acompanhar o projeto!  
**#FIAP #GlobalSolution #CivitasAI #TechForGood**
