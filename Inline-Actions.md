### Intro

In Telegram there are some bots capable of performing what are known as "inline actions". An example of some built-in inline bots are `@gif` and `@pic`, but sending gifs is just one of many potential ways to use an inline bot. For instance, `@VorpalRobot` rolls dice for DnD, Pathfinder, and other tabletop games.

### Answering Inline Queries

Inline queries are like any other event and can be listened for using the `On` annotation. Here is an example of a very simple inline query listener:

```crystal
@[On(:inline_query)]
def on_inline_query(update)
  if query = update.inline_query
    results = [
      Tourmaline::Model::InlineQueryResultArticle.new(
        id: "query",
        title: "Inline title",
        input_message_content: Tourmaline::Model::InputTextMessageContent.new("Click!"),
        description: "Your query: #{query.query}"
      )
    ] of Tourmaline::Model::InlineQueryResult

    answer_inline_query(query.id, results)
  end
end
```

The result set can contain any [`InlineQueryResult`](https://watzon.github.io/tourmaline/Tourmaline/Model/InlineQueryResult.html)s. The `input_message_content` is what gets sent upon one of the items being clicked.