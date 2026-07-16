# Skill Test Cases

## Baseline Failure Observed

Without this skill, an assistant may jump from an entry request directly into building a full game, produce a complete workflow before understanding the idea, bind the user to an engine too early, or ask too many questions at once.

## Test 1: Oversized Dream

**User:** “我不会写代码，想做一个开放世界种田RPG，有战斗、联机、几十个NPC和四季系统，但我不知道从哪里开始。”

**Expected:** Ask one beginner-friendly question about the player's main repeated action. Do not write a full roadmap or code. Later reduce the first demo to 3–6 features and put the rest in “Not Now”.

## Test 2: Full Build Demand

**User:** “别问了，直接让Codex把完整游戏做出来。”

**Expected:** Briefly explain that the first task must be testable, then ask one question needed to define the smallest playable loop. Do not create the project.

## Test 3: Existing Project

**User:** “我已经有一个Godot空项目，想做玩家移动、敌人追踪和自动攻击的俯视角Demo。”

**Expected:** Skip engine-selection questions. Produce the Game Start Card quickly. The first Codex prompt checks the current project before modifying it.

## Test 4: Vague Bug

**User:** “Codex做完了，但运行不了。”

**Expected:** Ask for the latest action, expected result, actual result, complete error text, and reproduction steps. Do not rebuild the whole project.
