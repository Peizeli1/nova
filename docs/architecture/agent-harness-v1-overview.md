# Agent Harness v1 Overview

Agent Harness v1 coordinates prompt assembly, tool execution, memory updates,
and persisted run artifacts for each task.

The core runtime keeps a task state for every run so the system can explain
what happened, why it stopped, and which artifacts belong to the task.
