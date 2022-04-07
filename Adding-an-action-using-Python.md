Adding new functionality to the bot using python is really easy: 

Start by creating a new python script at `src/FOSCBot.Core.Domain/Interop/`, and be sure that it ends in `Action.py`.

After doing that open the file `src/FOSCBot.Core.Domain/FOSCBot.Core.Domain.csproj` and search for the section that starts with `<!--  Interop Actions  -->`. This XML section has the following structure:

```xml
<!--  Interop Actions  -->
<ItemGroup>
  ...
  <None Update="Interop\EXAMPLE_ACTION.py">
    <CopyToOutputDirectory>Always</CopyToOutputDirectory>
  </None>
  ...
</ItemGroup>
```

Go ahead and clone any of the <none> nodes and change `EXAMPLE_ACTION` for the name of your new action.

Now you are ready to start coding. 

Open your python script and paste the following code:

```python
# This imports the client for sending responses and interacting with telegram.
from Telegram.Bot import TelegramBotClientExtensions as Navigator


# Needed to understand if this module can handle the current message event.
def can_handle_current_context(context, event):
    # Checks if the message exists (there are different types of events and usually we only care about message events).
    # In this particular case we also check if the message contains any text.
    if (event.Message is None) or (event.Message.Text is None):
        return False
    else:
        return True


# Handler of the event, this is were the magic happens.
def handle(conversation, event, args):
    Navigator.SendTextMessageAsync(args.client, args.chat, "Hello, bot world!")
```

Be sure to implement **both functions**, and check out the [existing actions](https://github.com/elementh/foscbot/tree/main/src/FOSCBot.Core.Domain/Interop) for more examples.
