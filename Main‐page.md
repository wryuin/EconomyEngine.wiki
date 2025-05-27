# EconomyEngine Wiki

Welcome to the official EconomyEngine wiki! This comprehensive guide will help you set up, configure, and make the most of our advanced economy plugin for Minecraft servers.

## Table of Contents
- [Getting Started](#getting-started)
- [Commands & Permissions](#commands--permissions)
- [Configuration](#configuration)
- [Database Setup](#database-setup)
- [PlaceholderAPI Integration](#placeholderapi-integration)
- [Advanced Features](#advanced-features)
- [Troubleshooting](#troubleshooting)
- [API for Developers](#api-for-developers)

## Getting Started

### Installation
1. Download the latest version of EconomyEngine from [SpigotMC](https://www.spigotmc.org/resources/economyengine.XXXXX/)
2. Place the JAR file in your server's `plugins` folder
3. Restart your server
4. The plugin will generate default configuration files

### First Steps
After installation, you'll want to:
1. Create your first currency: `/economy create dollars $`
2. Check that the currency was created: `/economy info dollars`
3. Set up initial balances for players: `/economy set 1000 dollars playername`

## Commands & Permissions

### Core Commands
| Command | Description | Permission |
|---------|-------------|------------|
| `/economy create <name> [symbol]` | Create a new currency | economyengine.create |
| `/economy set <amount> <currency> <player>` | Set a player's balance | economyengine.set |
| `/economy add <amount> <currency> <player>` | Add funds to a player | economyengine.add |
| `/economy remove <amount> <currency> <player>` | Remove funds from a player | economyengine.remove |
| `/economy give <amount> <currency> <player>` | Transfer funds to another player | economyengine.give |
| `/economy top <currency>` | View richest players | economyengine.top |

### Permission Nodes
```yaml
economyengine.use: # Base access to plugin
economyengine.create: # Create/manage currencies
economyengine.set: # Set player balances
economyengine.add: # Add funds to players
economyengine.remove: # Remove funds from players
economyengine.give: # Transfer funds between players
economyengine.top: # View top players list
economyengine.reload: # Reload plugin configuration
```

## Configuration

### Main Configuration (config.yml)
```yaml
# Database configuration
database:
  type: YAML  # Options: YAML, SQLITE, MYSQL
  
# Auto-save interval in minutes
autosave:
  interval: 5
  
# MySQL settings (if using MySQL)
mysql:
  host: localhost
  port: 3306
  database: economy
  username: user
  password: password
  
# Plugin settings
settings:
  default-currency: dollars
  log-transactions: true
  decimal-places: 2
```

### Messages (messages.yml)
You can customize all plugin messages in the `messages.yml` file. The plugin supports color codes using the `&` symbol.

## Database Setup

### YAML (Default)
No additional setup required. Data is stored in `plugins/EconomyEngine/data.yml`

### SQLite
No additional setup required. Database file will be created at `plugins/EconomyEngine/economy.db`

### MySQL
1. Create a MySQL database and user with appropriate permissions
2. Update the MySQL section in config.yml with your credentials
3. Restart the server or reload the plugin

## PlaceholderAPI Integration

EconomyEngine provides several placeholders for use with PlaceholderAPI:

### Balance Placeholders
```
%EconomyEngine_value_<currency>%        # Raw balance value (e.g., 1000.5)
%EconomyEngine_value_<currency>_fixed%  # Formatted with commas (e.g., 1,000.50)
%EconomyEngine_value_<currency>_letter% # Shortened with letters (e.g., 1K, 1.5M)
```

### Top Players Placeholders
```
%EconomyEngine_Top_<currency>_<place>%         # Player name at position (1-10)
%EconomyEngine_Top_<currency>_<place>_money%   # Player balance at position (1-10)
```

### Examples
```
Player Balance: %EconomyEngine_value_dollars_fixed%
Richest Player: %EconomyEngine_Top_dollars_1% (%EconomyEngine_Top_dollars_1_money%)
```

## Advanced Features

### Multi-Currency Management
EconomyEngine allows you to create and manage multiple currencies on your server:

1. Create different currencies for different worlds or regions
2. Set up exchange rates between currencies (using external plugins)
3. Create special event currencies with limited time availability

### Transaction Logging
All economic transactions are logged in the database and can be reviewed by administrators:

1. Player-to-player transfers
2. Admin additions/removals
3. Plugin-based transactions

## Troubleshooting

### Common Issues

#### Plugin doesn't load
- Check console for error messages
- Verify your server is running a compatible Minecraft version (1.16-1.19)
- Ensure you have the correct dependencies installed

#### Database connection errors
- Verify MySQL credentials are correct
- Check that your MySQL server is running and accessible
- Ensure the database user has proper permissions

#### Missing placeholders
- Make sure PlaceholderAPI is installed and up to date
- Try reloading PlaceholderAPI with `/papi reload`

### Getting Help
If you encounter issues not covered in this wiki:

1. Check the [SpigotMC discussion page] - Soon!
2. Open an issue on our [GitHub repository](https://github.com/wryuin/EconomyEngine/issues)
3. Join our Discord server for direct support