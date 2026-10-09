## Purpose

The Input Processing component manages the user's input. It reads each sentence, checks whether the response has already been entered before, and decides whether the conversation should continue.

## Data Storage and Maintenance

The user's responses are stored in a map. The map keeps track of how many times each response has been entered. Strings are used to store the current input while it is being processed.

## Functionality

The component reads input using getline(). It checks if the user entered "bye" and ends the program if needed. It also checks the map to see if the same response has already been entered. After that, the input is sent to the response component for pattern matching.