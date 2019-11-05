### Intro

Commands allow users to interact with your bot by prefixing their input with a specific command that your bot recognizes. Most commands come in the form `/` + `command_name`, but commands can also be prefixed with any number of characters.

### The Command annotation

Adding a command to your bot is super easy in Tourmaline using annotations. Any method in your bot can be annotated and instantly transformed into a command. Here's an example of a simple `echo` command:

```crystal
@[Tourmaline::Command("echo")]
def echo_command(ctx : Tourmaline::Context)
  ctx.message.respond(ctx.text)
end
```

As you can see, the method `echo_command` takes a single parameter, `ctx`, which is a [`Tourmaline::Context`](https://watzon.github.io/tourmaline/Tourmaline/Context.html) object. This object contains a reference to the bot, the message, the full update, the message text, and the name of the command. It also implements all the same methods as `Tourmaline::Bot`.

The `Command` annotation also takes a couple of parameters in addition to the command name. Here is an example of a command annotation with a custom prefix, that can only be run in private chats with the bot.

```crystal
@[Command("echo", prefix: "!", private_only: true)]
```

Now the echo command can be called with `!echo` instead of `/echo`. Keep in mind that only commands prefixed with a forward slash are appear as message entities.

The `Command` annotation can also be used to alias multiple commands to the same method. You can do that by making the command name an array instead of a string.

```crystal
@[Command(["echo", "repeat"])]
```

### Adding Commands Dynamically

The annotation is nice and all, but what if you want to add a command after the bot has already been instantiated? That's possible too, thanks to the [`CommandRegistry`](https://watzon.github.io/tourmaline/Tourmaline/CommandRegistry.html). The `CommandRegistry` holds all of the commands and the method they point to, but it's also capable of holding regular procs. To add a command to the registry, just use the `#command` method on your bot instance.

```crystal
# ... define your bot

bot.command("/help") do |message, params|
  message.chat.send_message("This is a help message")
end
```

This can be useful if you need to add commands outside of the bot definition for whatever reason.