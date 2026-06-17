# FINTECH — Dashboard Financeiro

Projeto desenvolvido para a atividade avaliativa da FIAP — **Fase 3: Criar as Páginas do Fintech e subir o site no GIT**.

## Aluno
**Diogo Paiva de Faria Ricci**  
Curso: Análise e Desenvolvimento de Sistemas (ADS)  
Turma: 1TDSOE — 2026

---

## Sobre o projeto

Tela implementada: **Dashboard Financeiro**

Apresenta o resumo financeiro do usuário com:
- Saldo atual
- Despesas do mês
- Receitas do mês
- Lista dos últimos gastos registrados
- Botão de acesso rápido para cadastrar novo gasto

---

## Tecnologias utilizadas

- HTML5
- CSS3 (arquivo externo `css/styles.css`)
- [Tailwind CSS](https://tailwindcss.com/) via CDN
- Google Fonts (Inter)

---

## Estrutura de arquivos

```
fintech-dashboard-diogo/
│
├── index.html        → Estrutura HTML da tela
├── css/
│   └── styles.css    → Estilos customizados (separado do HTML)
└── README.md         → Documentação do projeto
```

---

## Como executar

1. Clone ou baixe o repositório
2. Abra o arquivo `index.html` diretamente no navegador  
   *(ou use a extensão Live Server no VS Code)*
3. Não é necessário instalar nada — o Tailwind é carregado via CDN

---

## Responsividade

- **Desktop:** sidebar fixa à esquerda, cards em linha horizontal
- **Mobile:** barra de navegação no topo com menu hambúrguer, cards empilhados verticalmente
