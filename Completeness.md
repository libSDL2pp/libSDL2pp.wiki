This chapter contains information on availability of wrappers for each specific libSDL2 function. The structure copies SDL2 [wiki](http://wiki.libsdl.org/APIByCategory).

Note that it's always possible to use native SDL2 functions with SDL2pp, as all SDL2pp wrapper objects provide getters for native SDL objects. Some functions do not require wrapping at all (such as SDL_Delay(), which doesn't use any objects which require lifetime management and does not return any errors), some are not needed in c++11 as it has native constructs providing specific functionality (threads, for example). However some of these may still be wrapped for the sake of uniformity.

## Basics

- [[Initialization and Shutdown|Completeness/CategoryInit]]
- [[Error Handling|Completeness/CategoryError]]

## Video

- [[Display and Window Management|Completeness/CategoryVideo]]
- [[2D Accelerated Rendering|Completeness/CategoryRender]]
- [[Rectangle Functions|Completeness/CategoryRect]]
- [[Surface Creation and Simple Drawing|Completeness/CategorySurface]]

## Input Events

## Force Feedback

## Audio

- [[Audio Device Management, Playing and Recording|Completeness/CategoryAudio]]

## Threads

## Timers

## File Abstraction

- [[File I/O Abstraction|Completeness/CategoryIO]]

## Shared Object Support

## Platform and CPU Information

## Power Management

## Additional
