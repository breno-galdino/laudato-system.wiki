# 🏗️ Arquitetura do Sistema

O sistema será dividido em **frontend** e **backend**, com um banco de dados relacional centralizado.

## 🔧 Tecnologias Utilizadas
- **Frontend:** Nuxt 3 / Vue 3 + JavaScript  
- **Backend:** FastAPI + SQLAlchemy / SQLModel  
- **Banco de Dados:** PostgreSQL  
- **Autenticação:** JWT com papéis (admin, coordenador, fiel, visitante)  
- **Integrações Futuras:** WhatsApp API, sistemas de pagamento (Pix, PagSeguro)  

---

## 📂 Estrutura Inicial do Projeto
```plaintext
parish-system/
├── backend/
│   ├── app/
│   │   ├── api/        # Endpoints da aplicação
│   │   ├── core/       # Configurações centrais
│   │   ├── models/     # Modelos do banco de dados
│   │   ├── schemas/    # Schemas Pydantic
│   │   └── services/   # Regras de negócio
│   └── main.py
├── frontend/
│   └── nuxt-app/
│       ├── components/
│       ├── pages/
│       ├── plugins/
│       └── stores/
└── README.md
