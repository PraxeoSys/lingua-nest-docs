# Lingua Nest (语巢)

An early-stage language-learning project. The aim is to help a household create a bilingual (Chinese and English) environment for a young child when the parents themselves do not speak English.

This repository is a short public plan. It does not contain product source, and it does not describe a finished app.

## The problem

Most English-learning products for children are one-way content: videos, drills, or a chatbot that talks too much. A child who grows up with one English-speaking parent gets something different — short, well-timed language in the middle of ordinary life, and a parent who can answer in the moment.

Families without that adult speaker do not get a substitute. A conversational AI tutor is the wrong shape: it talks too often, it is hard to trust around a child, and it still leaves the parent out of the loop.

## What it is

Lingua Nest is a plan for a quieter product. In a useful moment — a parent saying something in Chinese that makes an English word relevant — the system would play one short English cue, then get out of the way. If the child seems to try the word, the parent gets a brief hint in Chinese on how to respond. The default action is silence.

Privacy is part of the design, not a later layer: raw audio should be processed on the device, and the product should not need to ship a child's voice to a server in order to work.

## How it works

At a high level, the loop is four events, most of them silence:

1. Notice a moment in the parent's speech.
2. Inject one short, pre-planned English line — not open-ended generated talk to the child.
3. Notice a possible attempt by the child.
4. Coach the parent, in Chinese, on a useful response.

That is the architecture I want to hold to. Feature lists, model choices, and hardware ideas stay out of this page until they are real.

## Status

Early stage. There are no public users, and I am not publishing usage or accuracy figures.

## Roadmap

- Freeze the interaction model: when to speak, when to stay quiet, and what the parent sees.
- Build a small, on-device prototype around a short word list and test it in real rooms.
- Only then decide what, if anything, should become a product people can install.

## How I use Grok

I use Grok Bot agents to pressure-test the design: what the product is, what it must not do, and where a voice product around children would fail. I write the standard. Agents do not talk to families, and they do not invent a launch from a memo.

## Links

- Me: [zhangzhaoyuan.com](https://zhangzhaoyuan.com)
- Email: [johnny@praxeosys.com](mailto:johnny@praxeosys.com)
