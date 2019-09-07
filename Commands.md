### Intro

Commands allow users to interact with your bot by prefixing their input with a specific command that your bot recognizes. Most commands come in the form `/` + `command_name`, but commands can also be prefixed with any number of characters.

### The Command annotation

Adding a command to your bot is super easy in Tourmaline using annotations. Any method in your bot can be annotated and instantly transformed into a command. Here's an example of a simple `echo` command:

```crystal
@[Command("echo")]
def echo_command(message, params)
  # Since the params are actually the text we want to annotate
  # join them into a single string
  text = params.join(" ")

  # Send the text back to the user
  send_message(message.chat.id, text)
end
```

As you can see, the method `echo_command` takes two parameters. The `message` parameter is a [`Tourmaline::Model::Message`](https://watzon.github.io/tourmaline/Tourmaline/Model/Message.html) and the `params` parameter is an `Array(String)` containing everything that came after the message.

The `Command` annotation also takes an additional optional parameter called `prefix`. The `prefix` defaults to `/`, but it can be changed to any single character. For instance

```crystal
@[Command("echo", prefix: '.')]
```

Now the echo command can be called with `.echo` instead of `/echo`. Keep in mind that only commands prefixed with a forward slash are officially supported by Telegram.

The `Command` annotation can also be used to alias multiple commands to the same method. You can do that by making the command name an array instead of a string.

```crystal
@[Command(["echo", "repeat"])]
```

### Adding Commands Dynamically

The annotation is nice and all, but what if you want to add a command after the bot has already been instantiated? That's possible too, thanks to the [`CommandRegistry`](https://watzon.github.io/tourmaline/Tourmaline/CommandRegistry.html). The `CommandRegistry` holds all of the commands and the method they point to, but it's also capable of holding regular procs. To add a command to the registry, just use the `#command` method on your bot instance.

```crystal
# ... define your bot

bot.command("/help") do |message, params|
  bot.send_message(message.chat.id, "This is a help message")
end
```

This can be useful if you need to add commands outside of the bot definition for whatever reason.