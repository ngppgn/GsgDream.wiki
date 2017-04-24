# Scripting

Scripting allows to modify dynamically the world and govern A.I. character behaviors. I
Scripting is event-based, with the engine being optimized to filter and process massive amounts of events on different types of entities.
The structure is based on definitions of entities, that have:
properties (or "flags")
pre-defined functions (or "blocks") attached and called in a specific order by the engine, and containing scopes, conditions and commands.
A relatively unique characteristic is the engine ability to display dynamically a textual representation of those "blocks" (each scope, condition and command being localized), for the player to preview the effects of an action before taking it or know why a decision isn't available, and without any extra work required by modders.

# Basics

The scripts are plain .txt files and have a _off-side rule_ syntax similar to that of programming languages like python (though closer to written English):
* spaces separate key from value
* if a key has a simple value, the value must be in the same line as the key
* otherwise, the value must be specified in the following lines, with an extra level of indentation. In general, indentation is used to mark the scopes of operators, thus avoiding any ambiguity.
* in a line, everything after a # is ignored
* after a \#\* at the start of a line, everything in the text will be ignore until a \*\# appears at the start of a line.

   `\# Definition of entity_1
   entity_1
     property_1 value1
   property_2 value2
   \n
     block_1 \# A condition block
       scope
         condition1
         not condition2
     block_2  \# A command block
       scope
         command 
    \n
   \# More entities
   entity_2
   \#\*
  ...
   \*\#`