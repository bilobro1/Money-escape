# Money-escape
Pygame project for a money theme escape game

MONEY ESCAPE FINAL PROJECT

I am creating a Grade 11 Computer Science (ICS3U) final project using Python and Pygame.

IMPORTANT:

I already have working code.

DO NOT start over.

DO NOT rewrite everything from scratch.

Continue from my existing code.

Keep the same coding style and formatting throughout the project.

The game must look like a strong Grade 11 project, not a professional game.

The code must follow the coding style shown in my teacher’s course guide.

TEACHER FORMAT RULES

Use:

from pygame import *

Use variables like:

playerRect=Rect(…)

exitRect=Rect(…)

Use lists:

walls=[]

Use:

walls.append(Rect(…))

Store maze walls inside a list.

Use functions like:

def drawPlayer():

def drawWalls():

def movePlayer():

Use loops like:

for wall in walls:

Use collision like:

if playerRect.colliderect(wall):

Use keyboard input like:

keys=key.get_pressed()

Use movement like:

if keys[K_w]:
playerRect.y=playerRect.y-playerSpeed

if keys[K_s]:
playerRect.y=playerRect.y+playerSpeed

if keys[K_a]:
playerRect.x=playerRect.x-playerSpeed

if keys[K_d]:
playerRect.x=playerRect.x+playerSpeed

Use:

myClock=time.Clock()

Use:

myClock.tick(60)

Use event loops like:

for evt in event.get():

if evt.type==QUIT:
    running=False

Use state changes like:

if evt.key==K_p:

state=PLAYING

if evt.key==K_i:

state=INSTRUCTIONS

if evt.key==K_k:

state=KEYS

if evt.key==K_b:

state=TITLE

Use wall collision by saving the old position before moving and restoring it if the player touches a wall.

Use text rendering with render() and screen.blit().

Use draw.rect(), draw.circle(), draw.line() and other simple Pygame drawing commands.

Use comments such as:

player

walls

functions

game loop

Use simple variable names:

playerRect

guardRect

moneyRect

exitRect

playerSpeed

walls

state

DO NOT USE

class

init

pygame.sprite.Sprite

pygame.sprite.Group

lambda

async

threading

dataclass

advanced pathfinding

vector math

advanced AI systems

complicated Python shortcuts

The code should look like it was written by a Grade 11 student following classroom examples.

GAME TITLE

Money Escape

GAME THEME

The player is a thief sneaking through an office building at night.

The map should feel like:

Office hallways

Office rooms

Work areas

Security areas

Corridors

The game should be top-down.

TITLE SCREEN

The game starts on a title screen.

The title screen should look polished.

Do not leave plain text floating on the screen.

Add rectangles around menu options.

Display:

Money Escape

Play

Instructions

Keys

The player should be able to click these buttons with the mouse.

The player should also be able to use keyboard shortcuts.

P = Play

I = Instructions

K = Keys

INSTRUCTIONS SCREEN

Display:

Use WASD to move

Avoid security guards

Collect all money

Reach the exit

Do not get caught

Press B to go back

There should be a visible Back button.

The player can click Back or press B.

KEYS SCREEN

Display:

W = Move Up

A = Move Left

S = Move Down

D = Move Right

B = Back

R = Retry

T = Title Screen

There should be a visible Back button.

The player can click Back or press B.

GAMEPLAY

The player is a green rectangle.

The player starts near the top-left corner.

Movement uses WASD.

MAZE

The maze uses grey walls.

The walls should be thin.

The walls should not be giant blocks.

The maze should have:

Multiple routes

Dead ends

Hallways

Intersections

Shortcuts

The player must not be able to walk through walls.

Use wall collision.

MONEY SYSTEM

There are 4 money bags.

Money bags are yellow.

Place them in different parts of the maze.

Suggested locations:

Top Left

Top Right

Bottom Left

Bottom Right

When a money bag is collected:

It disappears.

Progress increases.

MONEY PROGRESS DISPLAY

Show a money bag icon in the top-right corner.

Display progress:

0%

25%

50%

75%

100%

Example:

Money: 50%

Update automatically whenever money is collected.

SECURITY GUARDS

There should be 3 security guards.

Security guards are red rectangles.

Security guards move automatically.

Each guard follows a simple patrol route.

Examples:

Left and right

Up and down

Square path

Guards should never get stuck inside walls.

Guards should have enough room to patrol.

GUARD VISION

Each guard has a visible vision zone.

The vision zone should be displayed on the screen.

Use a light red rectangle or similar.

If the player enters the vision zone:

The player loses immediately.

If a guard touches the player:

The player loses immediately.

LOSE SCREEN

Display:

You Were Caught

Retry

Title Screen

Allow:

R = Retry

T = Title Screen

Also allow clicking the buttons.

EXIT SYSTEM

The exit is near the bottom-right area of the maze.

The exit remains locked until all 4 money bags are collected.

The player cannot win before collecting all money.

After all money is collected:

The exit unlocks.

The player can escape.

TIMER

Start the timer when gameplay begins.

Display the timer while playing.

Example:

Time: 12.4

WIN SCREEN

Display:

You Escaped

Show the final completion time.

Example:

Time: 42.8 seconds

Show buttons:

Retry

Title Screen

Allow:

R = Retry

T = Title Screen

Also allow mouse clicks on the buttons.

CODE ORGANIZATION

Organize the code in this order:

Imports

Screen Setup

Colours

Fonts

Variables

Walls

Money

Guards

Functions

Main Game Loop

Win/Lose Screens

FINAL GOAL

Create a complete, polished, playable Pygame game using my existing code.

Keep everything in teacher format.

Keep everything beginner friendly.

Use comments.

Keep variable names simple.

If there are two ways to solve a problem, choose the simpler and more beginner-friendly method, even if it requires more lines of code.

The final project should look like a strong Grade 11 Computer Science final project.
