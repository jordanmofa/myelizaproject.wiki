# Primitive AI Chatbot (ELIZA)

## Overview

This project is a simple AI chatbot based on ELIZA, one of the first natural language processing programs. The chatbot acts like a psychiatrist and communicates with the user using natural language instead of menus or commands. The user can enter complete sentences, short phrases, or simple answers, and the program uses C++ regular expressions to recognize patterns and generate responses.

The program checks each user response, searches for matching patterns, and sends the input to the appropriate conversation component. It also keeps track of previous responses so it can detect repeated answers and encourage the user to provide different information. The conversation continues until the user enters **"bye"**, which ends the program.


# Major Functionality Components

The project is divided into several components. Each component is responsible for handling a different type of conversation.

## [[Input Processing]]

The Input Processing component reads the user's input, checks for repeated responses, prepares the text for processing, and determines whether the program should continue or end.

## [[Generic Conversation]]

The Generic Conversation component handles common conversations that do not belong to a specific topic. It allows the chatbot to respond even when no specialized category is detected.

## [[Love and Relationships]]

This component responds to conversations about family, friends, marriage, dating, and other relationship topics.

## [[Concern Detection]]

This component handles conversations related to stress, fear, anger, depression, hate, suicide, and other serious concerns.

## [[Financial Topics]]

This component responds to conversations about money, jobs, savings, debt, investments, and other financial topics.

## [[Wellbeing]]

This component handles conversations about health, exercise, sleep, relaxation, vitamins, and general wellness.

## [[Education]]

This component responds to conversations about school, college, university, classes, homework, exams, and studying.

## [[Entertainment]]

This component handles conversations about movies, music, concerts, restaurants, sports, hobbies, and other entertainment topics.


# Data Structures

The project uses several data structures to organize information. A `vector` stores the regular expression patterns and possible responses for each conversation category. A `map` stores previous user responses so the program can detect repeated answers. `string` variables store the user's input and the chatbot's responses. The C++ `<regex>` library is used for pattern matching, searching, and text replacement.

# System Diagram
![elizaprojectdesign.drawio](uploads/3b89148e476f9f5f86e6c718247ca913/elizaprojectdesign.drawio.png)
