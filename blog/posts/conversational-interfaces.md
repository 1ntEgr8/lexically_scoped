---
title: Conversational Interfaces
description: Some thoughts on intelligent conversational interfaces.
date: 2026-12-17
excerpt: Some thoughts on intelligent conversational interfaces.
---

# Conversational Interfaces

## Interfaces and Intent

Every product with a software component is ultimately a composition of functions: APIs and SDKs that, composed together, solve problems. The interface to the product is an interchangeable frontend, admitting various input and output modalities.

The best interface for inputs is the one that allows you to express your intent in the cheapest way possible. For example, mouse and touch are excellent for expressing spatial intent: dragging a window, cropping a photo. Keyboards are best for inputting precise symbolic inputs, like passwords, code, and text.

Similarly, the best interface for outputs is one that allows you to consume information in a digestible fashion, so as to best inform your next set of inputs. Text is wonderful for consuming dense, precise material. Visuals are great at summarizing.

## A Conversational Interface

The way we work and interact with products has changed drastically with the advent of AI agents. We have become orchestrators of work, stepping in when needed to ensure it progresses productively towards achieving our goals. Note that beyond just issuing commands, we engage in active back-and-forth, gather new information, revise our priors, and issue new refined commands.

The best interface for such orchestration is a conversation, and conversations happen over voice. We must go beyond dictation. A conversational interface talks back, asking for what it needs while you are mid-thought, which you can answer without breaking stride. It understands hesitation and doubt, and can offer suggestions. While it carries out the work you've issued, it decides what is worth telling you and when. You can check in as you see fit. It is this style of back-and-forth that speech has evolved as a medium for. Wherever one person has directed many skilled others in real time — on a film set, in an operating room, at a software standup — the primary channel has been voice.

This is not to say that other modalities are not useful. They very much are. What I mean to convey is that there exists a mode of work where conversation excels. Some examples to whet the appetite (I realize these are very engineer-coded, but oh well, gotta stay true to my profession):

- A researcher, away from their desk, while grabbing a coffee, remembers that they have to run an experiment. Issuing the command "Rerun yesterday's ablation with the learning rate halved and tell me when it's done" is frictionless over voice. To do it today, you have to open your laptop, SSH into the machine where your agent is checked out in the correct directory, type out the command… too many steps, more friction. It takes cognitive effort, which could be better spent elsewhere.
- An engineer reviewing code on the screen can often spot issues faster than they can type them out. Verbalizing "there's an off-by-one on line 273, please fix it" is ergonomic. In fact, for longer code review sessions, hasn't our industry naturally converged on setting up a call with the reviewer to help resolve issues quickly? Text is known to be slow and asynchronous; voice is more interactive.

I think every product we use on a daily basis deserves an interface like this.

## The Frontier of Voice AI

The current frontier of voice agents is the service desk use case: an AI agent that drives a call-center scenario, given a set of tools and a policy to follow. Appearances can be deceptive, and while this seems like a minuscule use case, building a reliable system that handles it is elusive. It features a single caller, but they operate under noisy conditions, can interrupt and change their minds, and have complex demands that require multi-step workflows. The standard benchmark for this setting is τ-bench[^1] (our voice agent at Avartha is competitive on it).

The next frontier is the always-on personal assistant use case. This is not your Alexa or Siri, but rather an assistant that can actually drive your work alongside you. It can live on your computer, your phone, or a home hub, and you can talk to it as a capable colleague. You can add it to a meeting or have a conversation with it in a group of people, where it is able to follow the conversation, chime in when appropriate, and answer questions directed to it. You can take it on a drive while you talk about your work, heck, even try to learn a new language. This use case differs from the service desk in that the tasks are open-ended, not scripted by policy, and demand real intelligence.

The ultimate frontier is a voice interface behind every product we use. Many such interfaces, each attached to a device or product (your PC, your phone, your car, your kitchen, the software you work in), are aware of each other and act as one. You start work in your office downstairs, ask for an update from the laundry room, and hear the result in the kitchen. The challenge moves from one agent to many: discovering each other, handing off conversations and tasks between devices, deciding which agent speaks, and doing all of it with the privacy people trust in their homes. This is also where a developer platform matters. No single company builds every product, so the voice layer has to be something any developer can add to theirs.

[^1]: Yao et al., [τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045), 2024.
