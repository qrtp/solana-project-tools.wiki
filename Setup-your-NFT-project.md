Let's get started! This guide walks you through the simple process of registering your project with our hosted Discord verification service. The whole process should take less than 10 minutes if you go quick! If you don't want to read, we have a [video walkthrough](https://www.youtube.com/watch?v=QFRDIN4athM) showing how to set everything up from start to finish.

### Step 1 - Create a Discord bot
A Discord bot must be created and invited to your server. Our verification service will interact with this bot to assign roles to your Discord users. 

* Navigate to [https://discord.com/developers/applications](https://discord.com/developers/applications) to get started
* Click "New Application" at the top right of the screen and choose a name for your bot
* Click "Bot" button on the left navigation of your new application
  * Click "Add Bot" button
  * Click "Reset Token" button on your new bot
  * **Write down the bot token, you'll need this later**
  * Scroll down on the bot page and enable "Presence intent" and "Server members intent"
* Click "OAuth2" button on the left navigation of your new application
  * Click "Reset Secret" button
  * **Write down the client secret, you'll need this later**
  * **Write down the client ID, you'll need this later**
* Click the "URL Generator" under "OAuth2" on the left navigation of your new application
  * Click "bot" in the middle column
  * Click "Administrator" on the bottom left column
  * Scroll down and copy the URL that has been created

### Step 2 - Invite the new Discord bot to your server
Use the URL from the step above and paste it into a new browser window. This will initiate the process to invite your new bot to your Discord server. Select the desired Discord server and approve all the authorizations.

### Step 3 - Turn on developer mode in Discord preferences
Developer mode allows you to copy Discord IDs for items like your server and roles. You'll need these IDs when you register your Discord server with the NFT 4 Cause verification service.

* In Discord, click the gear icon to open up your user settings
* Click "Advanced"
* Tick the box that says "Developer Mode"

### Step 4 - Get your Discord Server ID

* Right click your Discord server icon, and there will be a "Copy ID" option at the bottom of the menu
* **Save this server ID, you will need it later**

### Step 5 - Create Discord roles in your server
You need to create at least one Discord role on your server that you want to assign to your NFT holders. 

* Right click your server
* Select "Server Settings" and then "Roles"
* Click "Create Role" button to create your custom role
* **Right click the new role and copy the ID, you'll need this later**
* IMPORTANT - in the server role list, slide your new bot _higher_ than the Discord role you want to assign. Since Discord roles are hierarchical, the bot must have more permission than the role it is trying to assign.

### Step 6 - Register your project at NFT 4 Cause
It's time to setup your project with the verification service.

* Select a Phantom or Solflare wallet you want to use to login to the verification service
* If you want to enable premium features, now is a good time to [mint a Pandemic Heroes NFT](https://mint.nft4cause.app)
* In a new browser window navigate to [https://verify.4cause.app/manage](https://verify.4cause.app/manage)
* Click "Connect Wallet" and sign the verification message
* Fill out the project registration form
  * Project info field (self explanatory)
  * Mint info
    * `Update authority ID` - **(required)** Find one of your NFTs and look it up on solscan, like [this one](https://solscan.io/token/4hC6miMZr3f7SCPC9Eq4K8krMYDHcxF3WFbEdT73QkfY) in our Pandemic Heroes collection. Copy the update authority ID and paste into this field, which in our example NFT is `
8DyNeQYMWY6NLpPN7S1nTcDy2WXLnm5rzrtdWA2H2t6Y`
    * `Treasury / royalty wallet ID` - **(required)** This is the Solana wallet that we will monitor for sales activity. It can be your treasury wallet (during a mint) or royalty wallet (for secondary sales). Copy the desired wallet ID and paste into this field.
    * `White list token ID` - (optional) This can be a _comma separated list_ of white list token IDs or additionally NFT update authority IDs we will consider when determining user holding status.
  * Discord server info
    * `Discord URL` - An invite link URL to your server
    * `Discord server ID` - The server ID you copied down earlier
    * `Discord default role ID` - The role ID you copied down earlier. For basic verification, this is the role all users will receive if they hold at least one of your project's NFTs.
  * Discord bot info
    * `Discord bot client ID` - The bot client ID you copied down earlier
    * `Discord bot token` - The bot token you copied down earlier
  * Trait / count based role assignments
    * _Premium verification feature_
    * This is where you can assign roles based on NFT metadata and number of NFTs held
      * `Metadata key` - Can be `*` or the name of a metadata field (e.g. `Shirt`)
      * `Metadata value` - Can be `*` or the name of a metadata value (e.g. `Red`)
      * `Discord role ID` - The role ID to assign if the user matches criteria
      * `#` - Must be a number, indicating the number of matching NFTs in the user's wallet
    * Example - Diamond status for 5 NFTs held
      * Key=`*`, Value=`*`, Role=`123`, Count=`5`
      * Key=`*`, Value=`*`, Role=`456`, Count=`10`
      * Will assign Discord role `123` to users holding 5 or more NFTs and role `456` to users holding 10 or more NFTs
  * Sales tracking notifications
    * _Premium feature_
    * Right click the Discord channel you want to receive sales notifications
    * Click "Edit Channel"
    * Click "Integrations"
    * Create a new Webhook and copy the URL
    * Paste the webhook URL into the `Discord webhook URL` field
* Click the "Save" button
* Make note of the custom verification URL under "Discord Verification Service"
  * It will look like `https://verify.4cause.app/yourServiceName`
  * Make sure to replace `yourServiceName` with the actual value displayed on the page

### Step 7 - Update the Discord bot to include the OAuth URL
Your users will use the custom URL `https://verify.4cause.app/yourServiceName` to verify their holding status with your Discord server. You must tell your Discord bot about this URL.

* Go back to your Discord bot in the developer portal
* Click "General" under "OAuth2" settings in the left navigation
* Click "Add Redirect" button
* Paste the url `https://verify.4cause.app/yourServiceName` into this box
* Make sure to replace `yourServiceName` with your actual service name
* Click "Save"

### Step 8 - Test it out
You should now be ready to verify your NFT holders with our service.

* Navigate to your custom URL `https://verify.4cause.app/yourServiceName`
* Follow the onscreen prompts to authorize discord
* Click "Connect Wallet" and make sure to select a wallet that holds your configured NFT
* Sign the message
* Wait for the "you're verified!" message to appear on screen

## Sample project registration page
The project registration page is included below for reference
<img width="649" alt="image" src="https://user-images.githubusercontent.com/21039114/158034128-2ddf563d-0601-4795-9f59-e33302fa95e3.png">
