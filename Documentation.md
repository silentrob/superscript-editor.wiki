This is a placeholder for documentation until a full version will be available.

# Introduction
SuperScript is a dialog system and bot engine for creating human-like chat bots. The SuperScript Editor allows editing dialogue rules without handling huge amounts of hand-written scripts, which can be troublesome for complex bots.

# Topics
A topic is the main entry point into your application. All your conversations start within a topic depending on what exactly was said the first topic could vary. SuperScript will continue to search topics until it finds a matching gambit, then replies.

# Gambits
A gambit is a piece of information that tells the bot how to reply to a specific user action. In SuperScript, the gambit includes two parts:
* The input (the basis of the trigger that we match on).
* One or more replies that the bot offers, either randomly or under specific conditions.

# Replies
A reply is a specific reply given by the bot under certain conditions, and is part of a gambit. A reply can also have a series of gambits attached to them thus creating a thread of conversation.

# Knowledge
This is where various user, bot and world facts and concepts are defined.
