This page is designed to introduce new members to the languages, tools, frameworks used, and the codebase as a whole. It also tries to introduce the rules of the Robomaster competition.

If you are a new member and you haven't already done the dev setup, check out the [readme](../blob/main/README.md)

# Overview

To provide an overview of our task, this guide will first introduce the premise of Robomaster, some high-level software goals, some potential tasks for the upcoming year, and then an introduction to our existing codebase. It will then jump into tutorials regarding our different tools and guide you to create your own package and branch in this repository. 

## Robomaster

### The Game

Robomaster at heart plays like a combination of an FPS shooter and League of Legends. Each team gets a set of robots, which they control through a GUI on a computer using WASD and a mouse. Each robot has an amount of health, ammo, and, depending on the game format, potentially a level-up system or respawn system. Operators can drive and control these robots to shoot at opponents' armor plates. Shooting armor plates is the primary way to deal damage to other robots and is a key factor in the game.

There are two primary formats in RMUL (our competition): a 1v1 format, where two standard robots battle to death, and a more complicated 3v3 format. The 1v1 format is straightforward: two standard robots on a playing field with some terrain shoot at each other until one runs out of health. 

The 3v3 format is more like League of Legends. There are three bots on the field: the standard, the hero, and the sentry robots. There is also a home base with a set amount of health that, when destroyed, ends the match. The standard and the hero are human-controllable, while the sentry is fully autonomous. The standard is meant to be designed for dueling, shooting smaller projectiles that deal less damage.

In contrast, the hero is designed to be a heavy hitter, intended primarily to deal extra damage to the opposing home base. Finally, the fully autonomous sentry is usually used to defend the home base against opposing robots. These robots must maneuver and kill the opponent's robots to reach the opponent's home base to win the game.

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

The primary framework we use in software is ROS or Robot Operating System. This guide will explain how it works more in-depth soon, but for the moment, ROS can be understood as a framework for running various modules simultaneously and organizing their communication with each other.

In our repository, we also write ROS packages in C++, so this onboarding will cover C++.

Lastly, we will move toward using OpenCV in our repository as well. OpenCV is a library that supports a wide variety of common image processing and computer vision functions. We should look to use it, as it will likely be more efficient and standard than what already exists.

## Repository Format

All of our ROS code is contained within the `src` folder. Subfolders within this generally represent ROS packages. There are cases where there can be nested folders and where the top-level folder is not a package. You will be able to tell if a folder is a ROS package based on whether it has a `package.xml` file. Generally, packages also have a `src` directory that holds the source code for that package as well. The later ROS tutorial will cover this in further detail.

The `docker` folder holds the file that generates the Docker container and some scripts that run inside of it. In most cases, this should not be modified, and any changes will likely require all members to rebuild their Docker containers.

The `scripts` folder holds a set of executable scripts that run a series of common tasks, including launching the Docker container and running the Realsense camera.

The `launch` folder holds the configuration for ROS launch setups.

The `models` folder should be kept empty on GitHub. Later, our parameters will be placed here so we can run our models.

## Guiding Principles

# Framework Onboarding

## Terminal/Linux

If you haven't already, you should become familiar with Linux/Unix systems, specifically the terminal.

If you are unfamiliar with Linux, try checking out our [VexU team's Linux onboarding](https://ghost-vexu.notion.site/Linux-Tutorials-b02c774b0fd54e0bbeff4e763c8eab40). Not all of it is applicable, but it will be useful.

## Git

Similarly, if you are unfamiliar with Git, check out the [VexU team's Git onboarding](https://ghost-vexu.notion.site/Git-Tutorials-1e822305acb840d78ae15ff241ce87b8).

## C++

For general C++ knowledge, check out [this guide](https://www.learncpp.com/), specifically sections 0.1-0.8, 1.1-1.x, 2.1-2.x, 3.1-3.5, 4.1-4.x.

You can write and test some code using [Programiz](https://www.programiz.com/cpp-programming/online-compiler/) or [Godbolt](https://godbolt.org/).

## ROS



## OpenCV



