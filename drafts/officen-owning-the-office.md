# I wanted a better way to work with agents. So I'm building an office.

Over the last couple of weeks, I've been changing the tools I use to work with AI agents. Again.

I moved to Conductor because it gave me what I needed: easy worktree management and support for the model providers I was already using, including Claude, OpenAI, and Cursor. I could work on multiple things without spending half my time setting up separate copies of a project.

Then Meta bought it, and I found myself looking elsewhere.

I settled on T3 Code. It does almost everything I need. The one bit of custom setup I still need is copying project environment variables into new worktrees so they work straight away. Conductor made that easy, and it feels like a small but useful feature to have built in. I might go digging through the T3 Code GitHub issues to see if anyone is already working on it.

But the switch left me with a bigger question: how often am I going to build my workflow around a tool, only for it to be acquired, change direction, or slowly become a shell of what it once looked like it could be?

Cough. Arc Browser. Cough.

There are new agent development environments and harnesses appearing all the time. At some point I started asking myself: how hard can it be to build my own? And why wouldn't I?

## Introducing Office(n)

Office(n) is my experiment in building an interface for managing agents, inspired by games.

Each project is an office. Each office can hire the team members it needs. You can start with a template for a role or write your own description.

The first job is simple: help me manage a few projects at once. I want somewhere I can bring my agents and projects together, shaped around the way I actually work.

But I also want to explore a different direction for these tools.

## We need to rethink who these tools are for

I keep seeing people talk about the advantage AI tools give them and how they are using things like Claude Code. The interfaces around these models are getting friendlier, and more people are starting to use them.

Yet a lot of the best plugins, extensions, and skills are still buried in GitHub repositories. If you're not a developer, you probably don't want to learn GitHub just to give an agent a new capability. Honestly, most developers don't want to deal with GitHub any more than they have to either.

We should be asking what these tools look like when they're built for people who don't spend their days in an IDE. An agent development environment makes sense to me because I'm used to software development. It isn't necessarily the right starting point for someone who wants help running a community project, organising their work, or building something for the first time.

An office, a project, and a team are familiar ideas. Hiring someone for a role gives you a starting point for thinking about what you want them to do. I think those comparisons can help more people find their way into using AI models.

We're still in the 1%, no matter how much time on X might make it feel otherwise. There are a lot of people who could benefit from these models but aren't going to assemble their own stack of repositories, harnesses, and configuration files to get there.

And I don't think Microsoft Copilot is going to solve that for them.

## A little more Game Dev Story

I want Office(n) to feel fun to use. Grok Bot is an inspiration for managing agents, but visually and experientially I'm thinking about Gather.town and Stardew Valley.

I was a huge fan of Kairosoft games like Game Dev Story. You build an office, hire a team, and watch them get to work. I've wanted to make something with that feeling for a long time.

The difference is that the work here is real. Instead of pretending to develop a game, I want Office(n) to help me with actual software development and some community projects I have planned over the next few months.

Further down the line, I can imagine offices communicating with each other, custom office designs, and employees with their own email addresses. Some of those ideas are making their way into other tools, including Grok Bot, Dots, and Duet. I'm interested in seeing what they feel like brought together in a space you enjoy spending time in.

For now, though, I'm keeping the scope small: a few projects, a few agents, and a tool I want to use every day.

Maybe in two months I'll report back that it was a failure. Or maybe I'll have had the most productive two months I've ever had.

Let's see.
