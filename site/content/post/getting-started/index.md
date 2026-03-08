---
title: Getting Started
date: 2026-03-07T22:22:01.638Z
description: How and why I ended up writing Itinerant
---
It's difficult to know where to get started writing about Itinerant. It's something that's existed in some form or other for the past 10 - 15 years.

I first got started writing software in the 1980's when I was a kid. I was lucky in that my Dad always had computers in the house. One of my earliest memories is playing an instruments-only flight simulator on a ZX81. I must have been 5 or 6 years old. I started coding not long after. You kind of had to code to really do anything with a computer back then, and it fascinated me.

40 years later it still fascinates me.

So - maybe some time around 2012, I'd been writing software for a living for a long time already - my first paying job happened out of the blue when I was about 16. Everything I'd written had been client-server web-based stuff, in a wide variety of business fields. A lot of start-ups. Pretty much always on my own. Then, a friend of mine got in touch asking me if I'd be interested in writing a procedural terrain generator for an open-world game he was working on. They had money and wanted someone to be the CTO.

The game didn't really get going - the funding never came through. But I did write a procedural terrain generator that could work on Earth-sized planets, and it reignited something in me that brought me back to why I wanted to write software in the first place. When I was a kid, all I wanted to do was write games.

Suddenly I found myself wanting to write a game again and, even though that project failed, the idea of an open world game with planets, stars - a whole universe - stayed with me. I kept trying to put that idea aside and write simpler games that seemed more in-keeping with a solo developer working alone. A solo developer working alone can't build an immersive open-world game with Earth-sized planets, right?

But every time I tried to write something more.. achievable.. I got bored and went back to my procedural terrain stuff. I just loved working on it. But I never seemed to progress past some fancy graphics and a really vague idea of what I was doing.

Then around 5 or 6 years ago I hit on why I wasn't really getting anywhere with my ideas. I was getting stuck in a loop writing fancy procedural worlds that looked great, but then I'd run into roadblocks like, how do I make caves, or holes in the ground? How do I have multiple layers of geology? How do I save changes back to a server? What is the game actually about anyway? I was just making ray-traced clouds in the sky and neat shadows on land but that was it. What was really going on was that I was concetrating on the things I knew how to do, but avoiding a lot of really difficult stuff that would take time to learn and work out.

I think the main problem you run into as a solo developer working on something like this is that you really want to do the cool stuff first. It reasonably seems like you're working on important stuff; stuff you can show people - look at this cool planet I made! Look at how I used Rayleigh and Mie scattering to make the atmosphere look right! See how I have cliffs and grass and rocks and trees! Look, I made a procedural city! No, you can't go inside the buildings!

The reality is that people have already done all of that before. There are more important things to solve, but they are boring, foundational things. When you skip that and get straight to 'let's make a planet first', what you've actually done is taken a shortcut to show something that looks great, but now you've still got all the hard stuff to sort out - the stuff that bogs you down and makes it not fun to work on anymore. So you kinda slow down and stop, because you made all this amazing progress early on and now it seems like hard work. Two or three years later, you wonder why you stopped, you dust off your procedural world code, you spend some time making it look better, then get stuck on how to do something hard, life gets in the way and you move on until the next time.

- - -

So it was COVID and I wanted to start writing my procedural open world game again and I just suddenly decided to scrap all the code I'd built up over the years and really ask myself what it was that I was trying to acheive.

At the time I thought I still wanted to write something with procedural worlds in it, but that it was important that you could 'edit' the planet in some way - by digging, destroying, building, whatever. So, my first realisation was that really I needed to start work on a data format for saving complex planetary data *first* before I even thought about procedural terrain generation again.

I also wanted the planets to be as realistic as possible. I feel like there is an unreal quality with procedurally-generated worlds where they don't really resemble real planets. Once you really explore them, they become somewhat limited. With procedural worlds people talk about how many 'biomes' they've got. Like, if you've got four biomes you're doing ok - you add a noise function that spreads the biomes out and presto! You've got a planet. But real planets don't work like that. They don't really have biomes as such but a variable set of parameters that generate different types of terrain, life and weather based on a complex set of factors working in unison.

For example, a desert on planet Earth can be somewhere really hot like the Gobi desert, or it can be somewhere really cold like Antarctica. Both are deserts but they look completely different and support different types of life. I figure there should be a way of predicting what appears at any point on a planet that doesn't involve looking it up on a list of biomes. Even if you have 20 or 30 biomes, it doesn't really matter how many billions of procedural planets your game has, once your player has stumbled across every available biome, there's not really anything else to discover except the repetition of finding more similar biomes.

So I thought about it some more and I thought, really, I want something that's capable of making a planet that looks a bit like the Earth, not a collection of predetermined biomes. Something that can have layered geology like the Earth. Something that looks less like the procedural noise-driven worlds we've seen over and over again and more like it could actually be like a real planet.

This was my second realisation. I realised that if I was to stand a chance of building realistic-looking procedural worlds that could look and work more like planet Earth, really the best place for me to start would be to build everything I needed to actually render planet Earth itself. So my challenge became to see how close I could get to rendering something that was recognisably the Earth. If I could do that, then I'd have an engine I could adapt into other things - and along the way maybe I'd find a game I wanted to build.

That's how I got started on what has become Itinerant. It's changed as I've worked on it and I've slowly focused it down, but the core has continued to be about getting a level of realism that I haven't seen anywhere else, and my coding mantra has been to focus on the difficult stuff first and try not to get too distracted attempting to make it look pretty until the underlying systems can give me the data I need to make that level of realism possible.