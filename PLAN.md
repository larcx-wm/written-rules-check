# Written rules check

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
Turn written safety, site or traffic rules into exact checks that every imagined future or plan must pass before the machine moves.

## Has anyone done it?
Nearly. No company was found doing this for world models, but a September 2026 paper already does it in a small simulation: it puts written rules into formal logic and checks a world model's predicted futures against them before the robot acts.

## What is still missing
A real-robot test, a rule set larger than a toy grid, and a tool a safety manager could use and sign off. The closest paper names two hard problems: errors in the world model and in reading its state feed false facts to the rules, and one rule can be turned into several reasonable checks that give very different results. No buyer was found.

## The simplest thing people would do instead
Keep-out zones, speed and force limits and certified scanners; for rules about meaning, a language or vision-language model that writes logic checks on the plan, with no world model.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
