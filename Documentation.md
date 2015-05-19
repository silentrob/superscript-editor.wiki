This is a placeholder for documentation until a full version will be available.

# Introduction
SuperScript is a dialog system and bot engine for creating human-like chat bots. The SuperScript Editor allows editing dialogue rules without handling huge amounts of hand-written scripts, which can be troublesome for complex bots.

# Terminology

* **Topics**: the main entry point into your application. All your conversations start within a topic depending on what exactly was said the first topic could vary. SuperScript will continue to search topics until it finds a matching gambit, then replies. A topic includes one or more gambits, and each gambit includes at least one reply.
* **Gambits**: a set of rules that tells the bot how to reply to a specific user action. In SuperScript, the gambit includes two parts: the input (the basis of the trigger that we match on) and one or more replies that the bot offers, either randomly or under specific conditions.
* **Reply**: a specific reply given by the bot under certain conditions, and is part of a gambit. A reply can also have a series of gambits attached to them thus creating a thread of conversation.

# Gambits

You can access all the gambits from the top navigation, but if you have a lot of them it might be better to get to them from the corresponding topic.

![image](https://cloud.githubusercontent.com/assets/867133/7691128/71670492-fd8e-11e4-98db-eb1a2aa5fb25.png)

# Triggers

## Basic triggers

![image](https://cloud.githubusercontent.com/assets/867133/7691158/ab3b405c-fd8e-11e4-8e10-569ece693322.png)

A basic trigger will match the text in user input and offer a reply.

## Question triggers

#### Any question
...

#### Question types
...

#### Answer types
...

## Wildcards

#### Generic wildcard
...

#### Fixed-length wildcard
...

#### Variable-length wildcard
...

#### Alternates
...

#### Optionals
...

#### Parts of speech
...

#### WordNet expansion
...

#### Capturing wildcards
...

## Other trigger rules

#### Auto-triggering
...

#### Sentiment analysis
...

## Filtering triggers
...

# Replies

## Basic replies
#### Single reply
...

#### Random reply
...

## Conversations
...

## Keeping replies
...

## Redirecting
...

## Message properties
...

## Functions
...

## Variables
...

# Topics

![image](https://cloud.githubusercontent.com/assets/867133/7691109/51fca8e6-fd8e-11e4-8aa2-a940e9a54715.png)

## Creating a topic
...

#### Adding gambits
Once you've created a topic, you can create a new gambit from inside it.

Remember that you will need to sort the gambits—a user input will match the first trigger in the order the gambits are in the topic.

## The *random* topic
...

## Topic hooks (pre & post)
...

## Topic flags
...

## Topic flow
...

## Topic functions
...

# Knowledge

## Concepts

## World knowledge

## Bot knowledge

![image](https://cloud.githubusercontent.com/assets/867133/7691172/cd0c32b8-fd8e-11e4-9958-cc668a3e2d80.png)

## User knowledge

![image](https://cloud.githubusercontent.com/assets/867133/7691193/efb90f34-fd8e-11e4-849b-e944403701e5.png)

# Testing the bot

![image](https://cloud.githubusercontent.com/assets/867133/7691099/32975514-fd8e-11e4-8ccc-64ce5588386c.png)
