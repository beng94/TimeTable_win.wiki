Project: Configuration visualization

Brief description

Creating a complicated configuration for syslog-ng, especially one that spans multiple configuration files and uses advanced features like blocks or junctions is no small task. Debugging them is even harder. The goal of this project is to write a tool that gives an overview of syslog-ng's configuration: a visual graph of how the different pieces are connected. This tool would consist of two parts: one embedded in syslog-ng that works on the instantiated internal structures of syslog-ng, and an external part that does the actual visualization.

# Benefits
- full scale picture about the system
- easier to debug
- detect potentially long routes

# Deliverables

# Implementation
- using built in parser
- building up a graph
- output format? (JSON, XML)
- visualizer? (graphviz)

# Timeline
From 21 April to 19 May:
Reading documentation of syslog-ng and the AMQP specification.
Getting familiar with the syslog-ng's configuration files and how it's parsed

From 20 May to 22 June:
Designing the structure of the new source plugin
Implementing and integrating at least the basics of the new source plugin

From 23 June to 27 June:
Implementing all of the suggested features of the source plugin

From 28 June to 3 August:

From 4 August to 17 August:
Finalizing the changes in the content.
Refactoring, writing tests, improving documentation

From 18 August to 22 August:
Finalizing the code for the final evaluation

# About me
I'm an undergraduate student at Budapest University of Technology and Economics, Hungary learning Computer Science.

I'm interested in algorithm theory especially when it comes to performance. I always try to implement the fastest algorithms. Before I implement the actual algorithm I usually try to figure out my own algorithm, that can solve the problem. If I'm lucky I get a good solution that's nearly as fast as the 'official' one. After that I can look for the differences in my code and in the other one. I found this way of learning very useful, because this way I can understand the problem and the algorithm in depth.

I learned algorithm theory for two years, so I've seen several algorithms that might be useful for this project. I've participated in a few projects related to OpenCV, OpenGL and OpenCL. I'm familiar with C, C# and C++. I've alredy worked on a small issue (#197) at syslog-ng, so I've got a basic view of the code base.

# Contact information

Name: Tamás Bence Gedai

e-mail: gedai.bence@gmail.com

Desirable skills:
Familiarity with syslog-ng on at least a strong user level
Familiarity with the C language (deep knowledge not required, but C coding experience is strongly recommended)
Familiarity with (or willingness to learn) data structures in C and Glib (trees, hash maps, arrays, and so on)
Fundamental skills in graph theory, and theory of graph drawing
Prior knowledge of the syslog-ng code base is recommended, but not required
