cat > README.md << 'EOF'
# 📊 Vigilantes Em Trânsito - Sistema de Fluxo de Caixa

## 📌 Sobre o Projeto

**Vigilantes Em Trânsito** é um sistema completo de gestão de fluxo de caixa desenvolvido para equipes em trânsito que precisam controlar gastos de múltiplos VTs (Veículos de Transporte) com registro fotográfico de Notas Fiscais.

## ✨ Funcionalidades

### 📥 Página de Entrada (index.html)
- Cadastro de múltiplas movimentações por data e tipo de refeição
- Upload de fotos das Notas Fiscais por VT (até 4 VTs)
- Limites configuráveis: Café R$30 | Almoço R$0/50 | Janta R$75
- Checkboxes para Domingo/Feriado
- Validação em tempo real com alertas visuais
- Persistência com IndexedDB
- Auto-salvamento a cada 30 segundos
- Backup e restauração de dados

### 📤 Página de Resultados (resultado.html)
- Tabela detalhada com subcolunas: 📷 NF | 💰 Valor | ⚠️ Extrapolação
- Cálculo automático de gastos e extrapolações
- Resumo final por VT
- Fórmula de devolução: Restante + Extrapolação

## 🛠️ Tecnologias
- HTML5, CSS3, JavaScript
- IndexedDB (armazenamento local)
- Responsivo (Desktop/Tablet/Smartphone)

## 🚀 Como Usar
1. Abra o arquivo `index.html` no navegador
2. Preencha os dados iniciais (CAIXA Bruto e valores dos VTs)
3. Adicione as movimentações com fotos das NFs
4. Clique em "Gerar Fluxo CX"
5. Visualize os resultados e valores a devolver

## 👨‍💻 Desenvolvedor
**Gamer Extremo** 🎮

## 📌 Versão
**V_1.1** - Funcionando perfeitamente
EOF
