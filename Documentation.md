This is a placeholder for documentation until a full version will be available.

# Introduction
SuperScript is a dialog system and bot engine for creating human-like chat bots. The SuperScript Editor allows editing dialogue rules without handling huge amounts of hand-written scripts, which can be troublesome for complex bots.

# Terminology

* **Topics**: the main entry point into your application. All your conversations start within a topic depending on what exactly was said the first topic could vary. SuperScript will continue to search topics until it finds a matching gambit, then replies. A topic includes one or more gambits, and each gambit includes at least one reply.
* **Gambits**: a set of rules that tells the bot how to reply to a specific user action. In SuperScript, the gambit includes two parts: the input (the basis of the trigger that we match on) and one or more replies that the bot offers, either randomly or under specific conditions.
* **Reply**: a specific reply given by the bot under certain conditions, and is part of a gambit. A reply can also have a series of gambits attached to them thus creating a thread of conversation.

# Triggers

## Basic triggers
...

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

## Creating a topic
...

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
...