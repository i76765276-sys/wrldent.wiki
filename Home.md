# Welcome to Workspace

**Workspace** is a lightweight prefix-based Discord bot framework using [discord.js](https://discord.js.org).

- 🧩 Modular command & event structure
- 🛠 Customizable client class
- ⚡ Fast startup, no slash command setup needed

## Install

```bash
npm install workspace discord.js dotenv


---

### **2. Getting Started**
```markdown
# Getting Started

1. **Install Workspace and dependencies**
   ```bash
   npm install workspace discord.js dotenv
2. ** Create index.js**

```require('dotenv').config();
const Workspace = require('workspace');

const bot = new Workspace({
  prefix: '!',
  commandsPath: './commands',
  eventsPath: './events',
});

bot.start(process.env.TOKEN);

3. **Create Command**
```module.exports = {
  name: 'ping',
  execute(message) {
    message.reply('🏓 Pong!');
  }
};
```
