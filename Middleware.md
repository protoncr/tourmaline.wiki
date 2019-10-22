### Intro

What is a framework without middleware? Nothing, that's what. Middleware gives you the ability to hook into the update cycle of your bot, modifying and acting on updates before anything else happens.

### Creating a Custom Middleware

You can create custom middleware by extending the [`Tourmaline::Middleware`](https://watzon.github.io/tourmaline/Tourmaline/Middleware.html) class. Here's an example of a middleware that prints every text message to the console:

```crystal
class TextMiddleware < Tourmaline::Middleware
  include Tourmaline
  
  # Names must be unique. This may be removed in favor of
  # the class name
  getter name = "text_middleware"
  
  def call(context : Middleware::Context)
    update = context.update
    if message = update.message
      if user = message.from_user
        if text = message.text
          puts "#{user.first_name}: #{text}"
        end
      end
    end
  end
end
```

You can add this middleware to your bot with `bot.use(TextMiddleware.new)`. The `context` provided to the `call` method contains two properties currently, a reference to your `bot` and the `update`. Update is a struct, not a class, so it is passed by reference and is not editable.