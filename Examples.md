# Login

## Interactive Login
``` python
import asyncio
from tweety import TwitterAsync

async def main():
    client = TwitterAsync("session_name")
    await client.start()
    # this function will ask for inputs including username , password or any any information required

asyncio.run(main())
```

## Non-Interactive Login
``` python
import asyncio
from tweety import TwitterAsync
from tweety.exceptions import ActionRequired

async def main():
    client = TwitterAsync("session_name")
    try:
        await client.sign_in(username, password)
    except ActionRequired as action_required:
        required_info = input(f"{action_required} : ")
        await client.sign_in(username, password, required_info)

asyncio.run(main())
``` 

# Getting all pages (available pages)
All classes with `BaseGeneratorClass` as parent will follow this example
``` python
import asyncio
from tweety import TwitterAsync
from tweety.filters import SearchFilters
from tweety.exceptions import ActionRequired

async def main():
    client = TwitterAsync("session_name")
    await client.connect()
    async for search_object, tweets in client.iter_search("Bitcoin", pages=-1, filter_=SearchFilters.Latest):
        for tweet in tweets:
            print(tweet)
        pritn(search_object.cursor)

asyncio.run(main())
```

# Inbox functions
## Getting All conversations
``` python
import asyncio
from tweety import TwitterAsync

async def main():
    client = TwitterAsync("session_name")
    await client.connect()
    for inbox_object, conversations in twitter.iter_inbox(pages=-1):
        for conversation in conversations:
            print(conversation)
    
        print(inbox_object.cursor)

asyncio.run(main())
```

## Getting Conversation with specific User
``` python
import asyncio
from tweety import TwitterAsync

async def main():
    client = TwitterAsync("session_name")
    await client.connect()
    conversation = await twitter.get_conversation("elonmusk")
    print(conversation)

asyncio.run(main())
```

### Getting all messages of a conversation
``` python
import asyncio
from tweety import TwitterAsync

async def main():
    client = TwitterAsync("session_name")
    await client.connect()
    conversation = await twitter.get_conversation("elonmusk")
    for conversation_object, messages in conversation.iter_all_messages():
        for message in messages:
            print(message)
    
        print(conversation_object.cursor)

asyncio.run(main())
```

### Getting new message
``` python
import asyncio
from tweety import TwitterAsync

async def main():
    client = TwitterAsync("session_name")
    await client.connect()
    inbox = await self.client.get_inbox(pages=1)
    while True:
        new_chats = await inbox.get_new_messages()
        for converation in new_chats:
            print(converation.messages)

asyncio.run(main())
```
OR

``` python
import asyncio
from tweety import TwitterAsync
from tweety import events

async def main():
    client = TwitterAsync("session_name")
    await client.connect()

    @client.on(events.NewMessageUpdate)
    async def newMessage(event):
        await event.respond("OKAY")

    client.run_until_disconnected()


asyncio.run(main())
```

