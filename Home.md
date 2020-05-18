## Welcome to the MelodyWizard wiki!

![](https://github.com/HardipSroa/MelodyWizard/blob/master/PureData.PNG)

## Introduction
The problem identified in this module is writer's block, which could prevent one’s ability to compose music. A random melody generator called ‘MelodyWizard’ was designed as the solution to this problem. This wizard has been designed to assist a user by generating random melodies which provides an alternative approach to composition. 

## Aims
The aim of this project was to design a random melody generator which could help assist a user that is experiencing writer's block. However, some believe that writer's block is “all in your head” and some believe that it is a ‘genuine disorder’. Regardless of belief, we can all agree that writer's block can be difficult to overcome. 

## Background of Algorithmic Composition
Algorithmic composition allows you to create a system, set of rules or a function that then creates music for you. One of the first examples of algorithmic composition was brought forth by Mozart and was called “Musikalisches Würfelspiel”. This was a dice game where the numbers on the dice would determine which instrumentation and music parts were going to be used. This game would fall under the category of probabilistic methods styled algorithmic composition. There are many other styles of algorithmic composition and these could be categorised into the following, grammatical representations, neural networks, rule-based systems, mathematical models, evolutionary algorithms and AI-based models. The design of the MelodyWizard would fall under the category of mathematical models. (Vico and Fernandez, 2013)

## What does the patch do?
This Wizard allows a user to make alterations to the metronome, dynamics, and the duration of notes. In the Bm patch, the metronome triggers a random number generator at a user-determined interval. This random number generation has a range of 0-26 and is used as the input for a look-up table. Values in the table correspond to a B minor scale. When using this patch it is possible to use any scale by inserting the correct MIDI values in the array table.

## Why PureData?
When designing the MelodyWizard two softwares were considered - ‘PureData’ and ‘SuperCollider’. A notable difference between these softwares is that PureData is a visual-based program and SuperCollider is visual/text-based. Upon experimenting with both softwares, the general analysis was that PureData seemed to be better suited for me as the software is based around modular synths which also caters for electronic musicians. SuperCollider is a text-based software and seems to be better suited for somebody with a computer background. Using PureData helped with the general workflow and seemed more user-friendly as I have experience with modular synths, making it easier to design the MelodyWizard.

## Evaluation
Due to the limited amount of research surrounding writer's block, it is difficult to identify whether or not this project went successfully. However, the MelodyWizard is considered to be successful as it was designed to generate random melody patterns and is able to so. 

What was set out from the start of the project was achieved, and there is an option for the user to use the design for a creative purpose or assist with writer's block. Some hold the view that algorithmic composition is not capable of attaining true creativity. It has been suggested by Kugel (1990), that musical creativity is not effectively computable, thus preventing computer systems from completely imitating human composers. However, it is open to debate as Kugel’s view remains to be an unambiguous definition of creativity.  

## Future Work
It is important to understand that there is still an unlimited amount of alteration which could be made to MelodyWizard. For example, musical structure, timbre, expression and having the ability to record.

## References 
Vico, F. and Fernandez, J., 2013. AI Methods in Algorithmic Composition: A Comprehensive Survey. Journal of Artificial Intelligence Research, 48, pp.513-582.

Berkowitz, A., 2010. The Improvising Mind. Oxford: Oxford University Press, p.65.

Kugel, P. (1990). Myhill’s Thesis: There’s more than computing in musical thinking. Computer Music Journal, 14(3), 12–25. 

