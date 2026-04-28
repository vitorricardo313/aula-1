# 🔐 Protokoll Vault

Sistema de gerenciamento de documentos com rastreamento de validade.

## 📋 Características

- ✅ **Adicionar Documentos**: Registre documentos com nome, tipo e data de validade
- 📊 **Status em Tempo Real**: Veja o status de validade de cada documento
- 💾 **Persistência Local**: Dados salvos automaticamente no navegador
- 🎨 **Interface Moderna**: Design responsivo e intuitivo
- 📱 **Responsivo**: Funciona em desktop, tablet e mobile
- 🗑️ **Gerenciamento**: Deletar documentos conforme necessário
- 📈 **Estatísticas**: Visualize total, vencidos e próximos a vencer

## 🚀 Como Usar

1. Abra `index.html` no seu navegador
2. Preencha o formulário com:
   - **Nome do documento**: Identificação do documento
   - **Tipo**: Escolha entre CRAF, CR ou Guia
   - **Data de Validade**: Data em que o documento expira
3. Clique em "Salvar Documento"
4. Os documentos aparecem na lista abaixo com status de validade

## 📊 Status dos Documentos

- 🟢 **Válido**: Documem com mais de 7 dias de validade
- 🟡 **Próximo do Vencimento**: Documento com menos de 7 dias
- 🔴 **Vencido**: Documento com data passada

## 💾 Armazenamento

Os documentos são armazenados no `localStorage` do navegador, o que significa:
- Dados persistem entre sessões
- Nenhum servidor necessário
- Segurança local

## 🛠️ Melhorias Implementadas

✅ Validação de formulário completa
✅ Persistência de dados com localStorage
✅ Interface responsiva e moderna
✅ Estatísticas em tempo real
✅ Ordenação automática por data de validade
✅ Cálculo preciso de dias até vencimento
✅ Confirmação ao deletar documentos
✅ Design gradiente e animações suaves
✅ Acessibilidade melhorada
✅ Emojis para melhor UX

## 📄 Licença

MIT
