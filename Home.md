![Simple Sonora logo](https://raw.githubusercontent.com/UFSCar-CS-011/simple-sonora/71a1a438358f18187928d42df57a90f3f578927e/docs/simple-sonora-logo.png)

# Simple Sonora

* [Beginning](#beginning)
* [Inspiration](#inspiration)
* [Language](#language)
* [Output](#output)
* [Tools](#tools)

##Beginning
This musical programming language was created as the final project for Compiler Design class with Professor Daniel Lucrédio at the Universidade Federal de São Carlos - Brazil. Our motivation was to build a compiler where we could use a simple but efficient language that would allow a _musician_ (and hopefully any person) to write a song, transposing or composing it's own, in a fast and simplified way without wasting time with obnoxious interfaces that sometimes make this process harder.

##Inspiration
We started with lots of ideas about what the language should be but we also researched musical programming languages that were similar to what we wanted to create.  We learned about a lot of projects about music and programming that helped shape the development of our language: 
* _[ChucK](http://chuck.cs.princeton.edu)_ : "...a programming language for real-time sound synthesis and music creation." - from their homepage.
* _[Extempore](https://github.com/digego/extempore)_ : "...a systems programming language designed to support the programming of real-time systems in real-time. Extempore promotes human orchestration as a meta model of real-time man-machine interaction in an increasingly distributed and environmentally aware computing context. " - from readme file on GitHub page.

We drew a lot of inspiration from the language _[Alda](https://github.com/alda-lang/alda)_, which according to their GitHub "...aims to be a powerful and flexible programming language for the musician who wants to easily compose and generate music on the fly, using naught but a text editor." We tried their language with multiple songs and took notes on what worked well.  We used what we learned as a base for Simple Sonora.

## Language
Our purpose is to define a simple syntax for a intuitive and fast learning of the language.
You will find more information about the language and examples [here]().

## Output
The output of Simple Sonora is a _[MIDI](https://en.wikipedia.org/wiki/MIDI)_ file that can be played using any synthesizer of your preference. We strongly recommend the use of any software that allow the use of VST instruments for a better playback experience.

## Tools
We used _[ANTRL](http://www.antlr.org)_ v4.5 for our past Compiler Design projects. However, for this project our professor suggested that we use _[XText](https://eclipse.org/Xtext/)_ which runs on top of ANTRL. XText is an Eclipse plugin which runs another instance of Eclipse with itself on it. This allows us to focus on the Grammar and Code Generation and use the Eclipse interface with the final product.

To be more specific, we are currently using:
* Eclipse Mars.1 Release (4.5.1)
* XText 2.8.0

For _[MIDI](https://en.wikipedia.org/wiki/MIDI)_ generation we are using Java library _[JFugue 5.0](http://www.jfugue.org)_ 