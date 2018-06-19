This article describes how to write message processors. They are a more generalized form of command. They receive any message that the bot receives, and they choose whether to handle it or not.

### Example message processors

The monochrome demo includes [message processors](https://github.com/mistval/monochrome-demo/tree/dev/message_processors). The palindrome.js one is just for demonstration purposes and can be deleted. The user_and_channel_hook.js one is required for the example settings command to work, and should not be deleted.

### Writing a new message processor

A message processor file should look like this, and should be added to the message processors directory that you specify when you [configure monochrome](https://github.com/mistval/monochrome/wiki/Configuration). Read the comments to learn about what each option does.

The below message processor reads messages and checks if they are palindromes. If a message is a palindrome, the bot replies to it. If the message is not a palindrome, the bot does nothing.

```js
module.exports = {
  name: 'Palindrome', // (required) This is used purely for logging purposes. Users do not see it.
  action(bot, msg, monochrome) { // (required) Your code here!
    let text = msg.content;
    if (!text || text.length < 2) {
      return false; // Since we are not interested in this message, return false.
    }
    let textBackwards = text.split('').reverse().join('');
    if (text === textBackwards) {
      msg.channel.createMessage('That\'s a palindrome!');
      return true; // Since we are handling this message, return true.
    } else {
      return false; // Since we are not interested in this message, return false.
    }
  }
};```

### What to return from a message processor

If a message processor does not want to handle a message, it should return false. The message will then be sent to the next message processor for its consideration.

If a message processor wants to handle a message, it can either return true, or it can return a promise. The message will then not be passed on to the next message processor.