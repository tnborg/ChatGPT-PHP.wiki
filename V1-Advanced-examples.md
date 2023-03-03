## Plus
V1 supports the ChatGPT Plus plan, you can pass `true` to the third parameter when calling `addAccount`.
```php
<?php
use HaoZiTeam\ChatGPT\V1 as ChatGPTV1;

$chatGPT = new ChatGPTV1();
$chatGPT->addAccount('<your_access_token>', 'first', true);

$answer = $chatGPT->ask('Hello, how are you?');
```

## Polling
Multi-account polling can effectively solve the rate limit problem caused by a single account.
```php
<?php
use HaoZiTeam\ChatGPT\V1 as ChatGPTV1;

$chatGPT = new ChatGPTV1();
$chatGPT->addAccount('<your_access_token>', 'first');
$chatGPT->addAccount('<your_access_token>', 'second');

$answer = $chatGPT->ask('Hello, how are you?', null, null, 'first', false);
```
Among them, the name can be left blank, and an account will be randomly selected automatically. At the same time, the returned array contains the name of the current account, and you can control the flow based on this name to prevent the account from being banned.

## Conversation
V1 supports conversation. After the request is successful, it will return the `conversation_id` and the current `message_id`. Pass these two IDs in the next request to contact the context.
```php
<?php
use HaoZiTeam\ChatGPT\V1 as ChatGPTV1;

$chatGPT = new ChatGPTV1();
$chatGPT->addAccount('<your_access_token>');

$answer = $chatGPT->ask('Hello, how are you?');
$answer2 = $chatGPT->ask('What can you do?', $answer['conversation_id'], $answer['parent_id']);
```

## All Interfaces
All interfaces of V1 are listed here, you can call them as needed.
```php
<?php
use HaoZiTeam\ChatGPT\V1 as ChatGPTV1;

$chatGPT = new ChatGPTV1('<base_url>', '<time_out>'); // Global settings
$chatGPT->addAccount('<your_access_token>', '<name>', '<paid>'); // Add an account to use
$chatGPT->getAccount('<name>'); // Get an account's info
$chatGPT->getAccounts(); // Get all account's info
$chatGPT->ask('<prompt>', '<conversation_id>', '<parent_id>', '<account>', '<stream>'); // Ask to ChatGPT
$chatGPT->getConversations('<offset>', '<limit>', '<account>'); // Get an account's conversation list
$chatGPT->getConversationMessages('<conversation_id>', '<account>'); // Get a messages list for an account's conversation
$chatGPT->generateConversationTitle('<conversation_id>', '<message_id>', '<account>'); // Generate a conversation title by a message
$chatGPT->updateConversationTitle('<conversation_id>', '<title>', '<account>'); // Change a conversation's title
$chatGPT->deleteConversation('<conversation_id>', '<account>'); // Delete a conversation
$chatGPT->clearConversations('<account>'); // Clear an account's conversations
$chatGPT->checkFields('<line>'); // Use for stream output
$chatGPT->formatStreamMessage('<line>'); // Use for stream output
```
