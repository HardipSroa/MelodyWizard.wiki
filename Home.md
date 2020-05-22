## Welcome to the MelodyWizard wiki!

![Image of Bm patch](https://github.com/HardipSroa/MelodyWizard/blob/master/Bm%20Patch.PNG)

## Introduction
The background to the computer science problem that has been addressed in this module is writer's block. During musical composition, it is possible for a composer to experience writer's block. This can make it difficult for a composer to write music and for this reason, MelodyWizard was designed. This Wizard was designed to help assist a user by generating random melody patterns which can provide an alternative approach to composition. 

## Identification of the problem 
This Wizard allows a user to make alterations to the metronome, dynamics, and the duration of notes. In the Bm patch, for example, the metronome triggers a random number generator at a user-determined interval. This random number generation has a range of 0-26 and is used as the input for a look-up table. Values in the table correspond to a B minor scale. When using this patch it is possible to use any scale by inserting the correct MIDI values in the array table. 

## Aims
The aim of this project was to design a random melody generator which could help assist a user that is experiencing writer's block. However, some believe that writer's block is “all in your head” and some believe that it is a ‘genuine disorder’. Regardless of belief, it can be agreed that writer's block can be difficult to overcome. 

## Background of Algorithmic Composition
Algorithmic composition allows one to create a system, set of rules or a function that then creates music itself. One of the first examples of an algorithmic composition was brought forth by Mozart and was called “Musikalisches Würfelspiel”. This is a dice game in which the numbers on the dice would determine which instrumentation and music parts are going to be used, which in turn, leaves the creative decisions in the hands of chance (Vico and Fernandez, 2013).

There are many different approaches that can be used in computer-assisted algorithmic composition, one way of categorising them could be; stochastic, rule-based, Knowledge-based systems, grammatical (Maurer, 1999).  

* Stochastic approach is usually considered to be the simplest form of algorithmic composition and involves randomness, this can be as simple as generating a random series of notes. The design of MelodyWizard and “Musikalisches Würfelspiel” would both fall under the category of a stochastic approach. A more recent example of a stochastic approach would be the work of Manaris and Brown (2014), who designed an improviser using a stochastic model trained with user input to generated melodies.  

* Rule-based approach could be explained as a series of tests or rules, which progresses within a program. These steps are usually constructed in a way that the product of the steps leads to the next step. An example of a rule-based approach is a programme called Pipilan. This program begins with the user entering a simple melodic sequence, this is then interpreted with a set of rules automatically to produce instrumentals and synthesiser parts (McLean and Dean, 2018).

* Knowledge-based systems are generally based upon a pre-made set of arguments that can be used to compose new work of the same style or genre. This can be accomplished by a set of tests and rules that require fulfilment for the composition to be complete. 

* Grammatical approach can be defined as a set of rules that are used to expand high-level symbols into more detailed sequences of symbols, representing elements of formal languages. A grammatical approach is often used to represent systems with a hierarchical structure, which is reflected in the recursive application of the rules. An example of a grammatical approach is the work of Hamanaka et al (2008) in which they use the generative theory of tonal music to create a melody between a melody, with a systematic order, according to certain numerical measures (Vico and Fernandez, 2013).

It is important to state that categorising algorithmic compositional approaches are difficult as these approaches are sometimes hybridised.

## Why PureData?
When designing the MelodyWizard two softwares were considered - ‘PureData’ and ‘SuperCollider’. A notable difference between these softwares is that PureData is a visual-based program and SuperCollider is visual/text-based. Upon experimenting with both softwares, the general analysis was that PureData seemed to be better suited for one as the software is based around modular synths which also caters for electronic musicians. SuperCollider is a text-based software and seems to be better suited for somebody with a computer background. Using PureData helped with the general workflow and seemed more user-friendly for somebody that has experience with modular synths. Thus, making it easier to design the MelodyWizard. 
Note: The only external library that was used in this patch is 'cyclone' to be able to use the drunk object. 

## Evaluation
Due to the limited amount of research in understanding how to overcome writer's block, it is difficult to identify whether or not MelodyWizard was successful. No test was carried out which makes it difficult for one to assess whether or not the wizard helped a user who is suffering from writer's block. However, from an algorithmic point of view, this project can be seen as a success due to this wizard sharing similar conceptual ideas to the work of Mozart and Manaris and Brown, in that they all consist of a stochastical approach. Furthermore, this wizard was designed to generate random melodies which it is capable of doing. What was set out from the start of the project was achieved, and there is an option for the user to use the design for a creative purpose or possibly assist with writer's block. It can be argued whether or not this melody wizard produces a useful melody pattern as this would be dependent upon the user’s perception of a ‘useful’ melody.

Some hold the view that algorithmic composition is not capable of attaining true creativity. It has been suggested by Kugel (1990), that musical creativity is not effectively computable, thus preventing computer systems from completely imitating human composers. However, it is open to debate as Kugel’s view remains to be an unambiguous definition of creativity. Furthermore, an algorithmic approach to composition can be viewed as rigid, whereas creativity without AI can break rules. 

## Future Work
It is important to understand that there are still further developments which can be put in place for the MelodyWizard. For example, adding musical structure, timbre, expression, repetition, variation, syncopation and effects. 

## References 
Berkowitz, A., 2010. The Improvising Mind. Oxford: Oxford University Press, p.65.

Bozhanov, B., n.d. Computoser - Rule-Based, Probability-Driven Algorithmic Music Composition. [online] https://www.academia.edu/. Available at: <https://www.academia.edu/9696759/Computoser_-_rule-based_probability-driven_algorithmic_music_composition> [Accessed 20 May 2020].

Hamanaka, M., Hirata, K. and Tojo, S., 2020. MELODY MORPHING METHOD BASED ON GTTM. [online] Gttm.jp. Available at: <http://gttm.jp/hamanaka/wp-content/uploads/2015/12/hamanaka_icmc2008.pdf> [Accessed 21 May 2020].

Kugel, P. (1990). Myhill’s Thesis: There’s more than computing in musical thinking. Computer Music Journal, 14(3), 12–25. 

Manaris, B. and Brown, A., 2014. Making Music With Computers. Boca Raton: Taylor & Francis Group.

Matthews, C., 2013. Augmented Gamelan | Pipilan. [online] Ardisson.net. Available at: <http://ardisson.net/gamelan/pipilan/> [Accessed 20 May 2020].

Maurer, J., 1999. The History Of Algorithmic Composition. [online] Ccrma.stanford.edu. Available at: <https://ccrma.stanford.edu/~blackrse/algorithm.html#references> [Accessed 19 May 2020].

McLean, A. and Dean, R., 2018. The Oxford Handbook Of Algorithmic Music. Oxford: Oxford university press, pp.15 of 26.

Vico, F. and Fernandez, J., 2013. AI Methods in Algorithmic Composition: A Comprehensive Survey. Journal of Artificial Intelligence Research, 48, pp.513-582.


