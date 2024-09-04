This page is designed to introduce new members to the languages, tools, frameworks used, and the codebase as a whole. It also tries to introduce the rules of the Robomaster competition.

If you are a new member and you haven't already done the dev setup, check out the [readme](../blob/main/README.md)

# Overview

To provide an overview of our task, this guide will first introduce the premise of Robomaster, some high-level software goals, some potential tasks for the upcoming year, and then an introduction to our existing codebase. It will then jump into tutorials regarding our different tools and guide you to create your own package and branch in this repository. 

## Robomaster

### The Game

Robomaster at heart plays like a combination of an FPS shooter and League of Legends. Each team gets a set of robots, which they control through a GUI on a computer using WASD and a mouse. Each robot has an amount of health, ammo, and, depending on the game format, potentially a level-up system or respawn system. Operators can drive and control these robots to shoot at opponents' armor plates. Shooting armor plates is the primary way to deal damage to other robots and is a key factor in the game.

There are two primary formats in RMUL (our competition). There is a 1v1 format, where two standard robots battle to death, and a more complicated 3v3 format. The 1v1 format is straightforward: two standard robots on a playing field with some terrain shoot at each other until one runs out of health. 

The 3v3 format is more like League of Legends. There are three bots on the field: the standard, the hero, and the sentry robots. There is also a home base with a set amount of health that, when destroyed, ends the match. The standard and the hero are human-controllable, while the sentry is fully autonomous. The standard is meant to be designed for dueling, shooting smaller projectiles that deal less damage. In contrast, the hero is designed to be a heavy hitter, intended primarily to deal extra damage to the opposing home base. Finally, the fully autonomous sentry is usually used to defend the home base against opposing robots. These robots must maneuver and kill the opponent's robots to reach the opponent's home base to win the game.

[Videos in drive](https://drive.google.com/drive/folders/16SahyUM0eKlh3Aw-9YJ7O1C8-M2Ie7DB?usp=drive_link)

### Software Goals

Hopefully, if not already apparent, the sentry robot should become one of the primary focuses of software. As it is fully autonomous and cannot communicate with other bots whatsoever, it must be able to defend the base on its own using computer vision and similar algorithms. We want to provide inputs to the sentry to tell it when and who to shoot and potentially have it be able to navigate the field on its own to either evade attack or better defend the base. 

Similar capabilities would be helpful for both standard and hero systems. Auto-aim in these systems could help deal with the other team's erratic movement. Some teams have adopted a strategy of perpetually spinning their robots to make their armor plates harder to hit. Odometry could also provide additional information to operators, in the form of a minimap.

In general, our current goals are:
- Auto-aim
- IMU odometry
- Sentry Strategy
- LIDAR/SLAM

## Frameworks

The primary framework we use in software is ROS, or Robot Operating System. This guide will go more in-depth about how it works soon, but for the moment, ROS can be understood as a framework to run various modules at the same time and organize their communication with each other.

In our repository, we write ROS packages in C++ as well, so this onboarding will also cover C++.

Lastly, we will move toward using OpenCV in our repository as well. OpenCV is a library that supports a large variety of common image processing and computer vision functions, that we should look to use, as it will likely be more efficient and more standard than what already exists.

## Repository Format

## Guiding Principles

# Terminal

# C++

# OpenCV

# ROS