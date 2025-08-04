# Bot WhatsApp - Gerenciador de Grupo

## Instalação

1. Instale as dependências:
```bash
npm install
```

2. Execute o bot:
```bash
npm start
```

3. Escaneie o QR Code com seu WhatsApp

4. **Configure o grupo específico:**
   - Após conectar, o bot mostrará todos os grupos disponíveis
   - Copie o ID do grupo desejado
   - Substitua `SEU_GROUP_ID_AQUI` no arquivo `bot.js` pelo ID real
   - Reinicie o bot

## Comandos Disponíveis

- `!info` - Mostra informações do grupo
- `!regras` - Exibe as regras do grupo
- `!kick @usuario` - Remove usuário do grupo (apenas admins)
- `!comandos` - Lista todos os comandos

## Funcionalidades

- ✅ Verificação de permissões de admin
- ✅ Comandos básicos de moderação
- ✅ Informações do grupo
- ✅ Sistema de regras

## Requisitos

- Node.js instalado
- WhatsApp Web ativo no celular