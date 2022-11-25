![](https://discord.com/assets/d912a955d79aada8839222b2a12e4633.png)

## Commands

### Create a new command

All slash commands are handled with the abstract class `DiscordCommand`. To create a new command, you have to extend
this class and set a unique name as well as a description.

````kotlin
@Interaction
class PingCommand : DiscordCommand("ping", "Send a ping command") {

    override fun execute(event: SlashCommandInteractionEvent) {
        //Reply to the user
        val startTime = System.currentTimeMillis()
        event.reply("Ping ...").setEphemeral(true).queue {
            it.editOriginal("Pong: ${System.currentTimeMillis() - startTime}ms").queue()
        }
    }
}
````

### Registration / Update / Deletion of commands

This process is completely handled by the `InteractionInitializer`, which jumps into action as soon as the first shard
is connected to Discord.
All commands which are extending `DiscordCommand` are loaded during this time.
This handler will create a temporary instance of all commands and checks them against the currently on Discord
registered commands.
Any difference will be updated as needed. This includes deletion of no longer in the code present commands.

### Options

Discord commands can have options. These options have to be defined in the method `initCommandOptions()`.
In this method you can define them like this: `this.addOption(myOption)`.
For the option themselves we advise you to use the typed options of Aluna, found in the file `Options.kt`.

Here is an example for a simple string option:
![](images/command_options.png)
````kotlin
private val animalOption = StringOption("animal", "Preferred animal", isRequired = true)

override fun initCommandOptions() {
    this.addOption(animalOption)
}
````

All currently available options are listed in the table below:

| Option type | Aluna typed option  |
|-------------|---------------------|
| STRING      | StringOption()      |
| INTEGER     | IntegerOption()     |
| INTEGER     | LongOption()        |
| NUMBER      | DoubleOption()      |
| NUMBER      | NumberOption()      |
| BOOLEAN     | BooleanOption()     |
| USER        | UserOption()        |
| ROLE        | RoleOption()        |
| CHANNEL     | ChannelOption()     |
| MENTIONABLE | MentionableOption() |
| ATTACHMENT  | AttachmentOption()  |
| ATTACHMENT  | FileOption()        |

By using these types, you can access the users input with `event.getTypedOption()` in a type-safe manner.

### Sub-Commands & Sub-Command-Groups
To structure your commands, Discord allows you to create sub-commands and sub-command groups. 
How they can be combined can be found in the official Discord Documentation: [Subcommands and Subcommand Groups](https://discord.com/developers/docs/interactions/application-commands#subcommands-and-subcommand-groups)

Here is an example for a command with a sub-command and a sub-command group:

![](images/sub_commands.png)
````kotlin
@Interaction
class AnimalsCommand(
    @SubCommandElement
    private val forestSubCommandGroup: ForestSubCommandGroup,
    @SubCommandElement
    private val bunnyCommand: BunnyCommand
) : DiscordCommand("animal", "Show images of animals", handleSubCommands = true) {

    override fun execute(event: SlashCommandInteractionEvent) {

    }

}

@Interaction
class BunnyCommand(
    private val objectMapper: ObjectMapper
) : DiscordSubCommand("bunny", "Show image of a bunny") {
    
    override fun execute(event: SlashCommandInteractionEvent, hook: InteractionHook?, command: DiscordCommand) {

    }
}

@Interaction
class ForestSubCommandGroup(
    @SubCommandElement
    private val foxCommand: FoxCommand
) : DiscordSubCommandGroup("forest", "Forest animals")

@Interaction
class FoxCommand(
    private val objectMapper: ObjectMapper
) : DiscordSubCommand("fox", "Show image of a fox") {
    
    override fun execute(event: SlashCommandInteractionEvent, hook: InteractionHook?, command: DiscordCommand) {

    }
}
````
As you can see sub-commands are always loaded over autowired dependencies and the `@SubCommandElement`. Also sub-commands and sub-command-groups have their own abstract classes they extend.

One important note here is that the execute method of all classes in the hierarchy are called.<br/>
For the command `/animal forst fox`, the following execute methods are called in this order:<br/>
**AnimalsCommand.execute() -> ForestSubCommandGroup.execute() -> FoxCommand.execute()**

### Auto-Complete for Parameters

### Spring Scope handling

### Components handling

### Translation

## Context-Menus

### Create a new context menu

### Registration / Update / Deletion of context menus

### Spring Scope handling

### Components handling

### Translation

## Buttons

### Utils

## Select-Menus

### Utils

## Modals

### Utils

## Generic Auto-Complete Handler

## Additional interaction handlers