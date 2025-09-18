# 🚀 Serviço Livre - Plataforma de Serviços

Uma plataforma completa que conecta clientes e prestadores de serviços, inspirada no Mercado Livre, com funcionalidades avançadas de match inteligente, chat interno, avaliações e gamificação.

## ✨ Funcionalidades Implementadas

### 🔐 Sistema de Autenticação
- **Cadastro diferenciado**: Cliente ou Prestador de Serviços
- **Login seguro** com validação de credenciais
- **Perfis personalizados** com dados específicos por tipo de usuário
- **Persistência de sessão** no localStorage

### 👤 Perfis Personalizados

#### Para Prestadores:
- Foto, descrição profissional e portfólio
- Preços estimados e serviços oferecidos
- Disponibilidade e localização
- Sistema de badges e conquistas
- Avaliação média e histórico

#### Para Clientes:
- Dados básicos e histórico de contratações
- Endereço e preferências
- Acesso a pedidos e propostas

### 📋 Sistema de Pedidos
- **Criação de demandas** pelos clientes
- **Upload de fotos** para melhor descrição
- **Definição de prazo** e orçamento estimado
- **Categorização automática** dos serviços
- **Status tracking** (aberto, em andamento, concluído)

### 🎯 Match Inteligente
- **Algoritmo de correspondência** baseado em:
  - Categoria de serviço
  - Localização (mesmo estado)
  - Disponibilidade do prestador
  - Avaliação média
  - Experiência (número de avaliações)
- **Notificação automática** para prestadores compatíveis
- **Ranking de relevância** dos matches

### 💬 Sistema de Chat
- **Chat interno** em tempo real
- **Histórico de conversas** persistido
- **Interface intuitiva** com mensagens enviadas/recebidas
- **Integração com propostas** e negociações

### ⭐ Sistema de Avaliações
- **Avaliação de 1 a 5 estrelas** após conclusão do serviço
- **Comentários opcionais** sobre o serviço
- **Cálculo automático** da média de avaliações
- **Atualização em tempo real** dos perfis

### 📊 Dashboard Inteligente

#### Para Prestadores:
- Número de propostas recebidas
- Contratos fechados
- Faturamento estimado
- Avaliação média
- Badges e conquistas
- Histórico de propostas

#### Para Clientes:
- Pedidos abertos, em andamento e concluídos
- Histórico de serviços contratados
- Status dos pedidos em tempo real

### 🏆 Sistema de Gamificação
- **Badges automáticos**:
  - 🎯 Primeiro Serviço
  - ⭐ Experiente (10 serviços)
  - 🏆 Excelência (5 estrelas consecutivas)
  - ⚡ Rápido (serviço em <24h)
  - 👑 Popular (50+ avaliações)
- **Ranking local** de prestadores
- **Sistema de conquistas** progressivo

## 🛠️ Tecnologias Utilizadas

- **HTML5** - Estrutura semântica e acessível
- **CSS3** - Design responsivo e moderno
- **JavaScript ES6+** - Lógica de negócio e interatividade
- **LocalStorage** - Persistência de dados local
- **Design System** - Cores e componentes consistentes

## 🎨 Design e UX

- **Interface inspirada no Mercado Livre** com cores e layout familiares
- **Design responsivo** para desktop, tablet e mobile
- **Acessibilidade** com ARIA labels e navegação por teclado
- **Animações suaves** e feedback visual
- **Modais intuitivos** para ações complexas

## 📱 Funcionalidades por Tipo de Usuário

### Como Cliente:
1. **Cadastrar-se** como cliente
2. **Criar pedidos** de serviços com fotos e detalhes
3. **Receber propostas** de prestadores
4. **Negociar via chat** com prestadores
5. **Aceitar propostas** e acompanhar status
6. **Avaliar serviços** após conclusão
7. **Visualizar dashboard** com histórico

### Como Prestador:
1. **Cadastrar-se** como prestador
2. **Configurar perfil** com serviços e preços
3. **Receber notificações** de pedidos compatíveis
4. **Enviar propostas** para clientes
5. **Negociar via chat** com clientes
6. **Acompanhar dashboard** com métricas
7. **Ganhar badges** por desempenho

## 🚀 Como Usar

1. **Abra o arquivo `index.html`** no navegador
2. **Cadastre-se** como cliente ou prestador
3. **Explore as funcionalidades** baseadas no seu tipo de usuário
4. **Teste o sistema** criando pedidos e propostas

## 📊 Dados de Exemplo

O sistema inclui dados de exemplo:
- **3 usuários** (2 prestadores, 1 cliente)
- **8 serviços** pré-cadastrados
- **Badges e conquistas** configurados
- **Sistema de avaliações** funcional

## 🔧 Estrutura do Projeto

```
/
├── index.html          # Página principal
├── style.css           # Estilos e design system
├── script.js           # Lógica de negócio completa
├── img/                # Imagens e assets
└── README.md           # Documentação
```

## 🎯 Regras de Negócio Implementadas

- ✅ Todo serviço associado a prestador e cliente
- ✅ Registro de data/hora de cada interação
- ✅ Serviço só concluído após avaliação
- ✅ Sem transações financeiras (MVP)
- ✅ Sistema de match baseado em critérios
- ✅ Gamificação com badges automáticos
- ✅ Chat interno com histórico
- ✅ Dashboard diferenciado por tipo de usuário

## 🌟 Diferenciais

- **Match inteligente** com algoritmo de scoring
- **Gamificação completa** com badges e ranking
- **Chat integrado** para negociação
- **Dashboard analítico** para ambos os tipos de usuário
- **Interface moderna** e responsiva
- **Sistema de avaliações** robusto
- **Persistência local** sem necessidade de backend

---

**Desenvolvido com ❤️ para conectar pessoas e serviços de forma inteligente e gamificada!**

# Desafio-6
