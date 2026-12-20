import {
  Client,
  GatewayIntentBits,
  REST,
  Routes,
  SlashCommandBuilder,
  EmbedBuilder,
  ActionRowBuilder,
  ButtonBuilder,
  ButtonStyle,
  ChannelType,
  MessageFlags,
} from 'discord.js';

const {
  DISCORD_TOKEN,
  CLIENT_ID,
  GUILD_ID,
  TICKET_CATEGORY_ID,
  STAFF_ROLE_ID,
} = process.env;

const INVITE_URL = 'https://discord.gg/PzmWBbxXM';

const commands = [
  new SlashCommandBuilder().setName('help').setDescription('Saare commands aur quick help'),
  new SlashCommandBuilder().setName('checks').setDescription('VortexAC detection checks list'),
  new SlashCommandBuilder().setName('premium').setDescription('VortexAC Premium aur Discord link'),
  new SlashCommandBuilder().setName('appeal').setDescription('False positive / ban appeal format'),
  new SlashCommandBuilder()
    .setName('ticket')
    .setDescription('Staff ke saath support ticket kholo')
    .addStringOption((opt) =>
      opt.setName('topic').setDescription('Problem short mein likho').setRequired(true)
    ),
].map((c) => c.toJSON());

const client = new Client({ intents: [GatewayIntentBits.Guilds] });

client.once('clientReady', async () => {
  const rest = new REST({ version: '10' }).setToken(DISCORD_TOKEN);
  if (GUILD_ID) {
    await rest.put(Routes.applicationGuildCommands(CLIENT_ID, GUILD_ID), { body: commands });
  } else {
    await rest.put(Routes.applicationCommands(CLIENT_ID), { body: commands });
  }
  console.log(`Online as ${client.user.tag}`);
});

client.on('interactionCreate', async (interaction) => {
  if (interaction.isChatInputCommand()) {
    const { commandName } = interaction;

    if (commandName === 'help') {
      const embed = new EmbedBuilder()
        .setColor(0xdc2626)
        .setTitle('VortexAC Bot — Commands')
        .setDescription(
          [
            '• `/help` — Ye command list',
            '• `/checks` — Combat, Movement, World/Inventory checks',
            '• `/premium` — Buy Premium & Discord invite',
            '• `/appeal` — False positive / ban appeal format',
            '• `/ticket <topic>` — Private support channel kholo',
          ].join('\n')
        );
      return interaction.reply({ embeds: [embed] });
    }

    if (commandName === 'checks') {
      const embed = new EmbedBuilder()
        .setColor(0x111827)
        .setTitle('VortexAC Checks')
        .addFields(
          { name: 'Combat', value: 'Reach, kill-aura timing', inline: true },
          { name: 'Movement', value: 'Speed, Fly, water/boat/KB', inline: true },
          { name: 'Inventory/World', value: 'Scaffold, packet anomalies', inline: true }
        );
      return interaction.reply({ embeds: [embed] });
    }

    if (commandName === 'premium') {
      const row = new ActionRowBuilder().addComponents(
        new ButtonBuilder()
          .setLabel('Join VortexAC Discord')
          .setStyle(ButtonStyle.Link)
          .setURL(INVITE_URL)
      );
      return interaction.reply({
        content: 'Premium aur latest builds ke liye `/ticket` kholo ya server join karo.',
        components: [row],
      });
    }

    if (commandName === 'appeal') {
      return interaction.reply({
        content:
          '**Appeal Format:** IGN • Ping • Check name (Movement/Combat) • Short clip/replay.',
      });
    }

    if (commandName === 'ticket') {
      const topic = interaction.options.getString('topic', true).slice(0, 80);
      const safeName = `ticket-${interaction.user.username.toLowerCase().replace(/[^a-z0-9]/g, '')}`.slice(0, 90);

      const overwrites = [
        { id: interaction.guild.roles.everyone.id, deny: ['ViewChannel'] },
        { id: interaction.user.id, allow: ['ViewChannel', 'SendMessages', 'ReadMessageHistory'] },
        { id: client.user.id, allow: ['ViewChannel', 'SendMessages', 'ManageChannels'] },
      ];
      if (STAFF_ROLE_ID) {
        overwrites.push({
          id: STAFF_ROLE_ID,
          allow: ['ViewChannel', 'SendMessages', 'ReadMessageHistory'],
        });
      }

      const channel = await interaction.guild.channels.create({
        name: safeName,
        type: ChannelType.GuildText,
        parent: TICKET_CATEGORY_ID || undefined,
        permissionOverwrites: overwrites,
      });

      const closeRow = new ActionRowBuilder().addComponents(
        new ButtonBuilder()
          .setCustomId('close_ticket')
          .setLabel('Close Ticket')
          .setStyle(ButtonStyle.Danger)
      );

      await channel.send({
        content: `${interaction.user}${STAFF_ROLE_ID ? ` <@&${STAFF_ROLE_ID}>` : ''} — **Topic:** ${topic}`,
        components: [closeRow],
      });

      return interaction.reply({
        content: `Ticket bana diya: ${channel}`,
        flags: MessageFlags.Ephemeral,
      });
    }
  }

  if (interaction.isButton() && interaction.customId === 'close_ticket') {
    await interaction.reply('Ticket 3 second mein close ho raha hai...');
    setTimeout(() => interaction.channel.delete().catch(() => {}), 3000);
  }
});

client.login(DISCORD_TOKEN);
