# FlowLock Wiki

Welcome to the official documentation for **FlowLock**, a lightweight C++17 library designed for conflict-aware concurrent task orchestration, all without relying on mutexes. This wiki guides you through installation, usage, design principles, and advanced usage scenarios.

---

## Table of Contents

1. [[Overview](https://chatgpt.com/g/g-67edab4a24fc8191b975acaa8da2dcef-monday/c/68026fd3-20d4-8013-a52a-e28b977cc6dc#overview)](#overview)
2. [[Installation](https://chatgpt.com/g/g-67edab4a24fc8191b975acaa8da2dcef-monday/c/68026fd3-20d4-8013-a52a-e28b977cc6dc#installation)](#installation)
3. [[Basic Usage](https://chatgpt.com/g/g-67edab4a24fc8191b975acaa8da2dcef-monday/c/68026fd3-20d4-8013-a52a-e28b977cc6dc#basic-usage)](#basic-usage)
4. [[Key Features](https://chatgpt.com/g/g-67edab4a24fc8191b975acaa8da2dcef-monday/c/68026fd3-20d4-8013-a52a-e28b977cc6dc#key-features)](#key-features)
5. [[Core Components](https://chatgpt.com/g/g-67edab4a24fc8191b975acaa8da2dcef-monday/c/68026fd3-20d4-8013-a52a-e28b977cc6dc#core-components)](#core-components)
6. [[Project Integration](https://chatgpt.com/g/g-67edab4a24fc8191b975acaa8da2dcef-monday/c/68026fd3-20d4-8013-a52a-e28b977cc6dc#project-integration)](#project-integration)
7. [[Design Philosophy](https://chatgpt.com/g/g-67edab4a24fc8191b975acaa8da2dcef-monday/c/68026fd3-20d4-8013-a52a-e28b977cc6dc#design-philosophy)](#design-philosophy)
8. [[Advanced Examples](https://chatgpt.com/g/g-67edab4a24fc8191b975acaa8da2dcef-monday/c/68026fd3-20d4-8013-a52a-e28b977cc6dc#advanced-examples)](#advanced-examples)
9. [[FAQ](https://chatgpt.com/g/g-67edab4a24fc8191b975acaa8da2dcef-monday/c/68026fd3-20d4-8013-a52a-e28b977cc6dc#faq)](#faq)

---

## Overview

FlowLock is a modern C++17 library for executing concurrent tasks with advanced conflict detection, without using `std::mutex`. It provides:

- A simple and expressive API
- Task prioritization
- Conflict-aware execution via tagging
- Built-in profiling
- Full compatibility with CI/CD and production environments

---

## Installation

### Requirements
- C++17
- Visual Studio 2019+, GCC 9+, or Clang 10+

### Files Needed
- `include/FlowLock/` → add to your project's include paths
- `lib/FlowLock.lib` → statically link this library

### Steps

1. Copy the release contents into your project
2. Add `include/` to your compiler’s include paths
3. Link against `lib/FlowLock.lib` (Release x64)

---

## Basic Usage

```cpp
#include <FlowLock/FlowLock.h>

using namespace adapter;

int main() {
    FlowSection section("MySection", 5, {"network"});
    section << [](FlowContext& ctx) {
        // Your task logic here
    };

    FlowLock::instance().run();
    FlowLock::instance().await();
    return 0;
}
```

---

## Key Features

- **Tag-based conflict resolution**: prevents unwanted parallel execution
- **Task prioritization**: executes more critical tasks first
- **Integrated profiling**: track task execution time
- **Tracing system**: keeps an event log of execution activity

---

## Core Components (List Version)

- **`FlowLock`**  
  The central singleton that orchestrates task lifecycle and coordination.

- **`FlowTask`**  
  Represents a unit of work with priority and conflict tags.

- **`FlowContext`**  
  Encapsulates execution metadata such as thread ID and profiling data.

- **`FlowSection`**  
  Groups multiple related tasks under a named execution section.

- **`ConflictResolver`**  
  Handles tag-based conflict resolution with policies: `EXCLUSIVE`, `SHARED`, `PRIORITY`.

- **`FlowScheduler`**  
  Queues and dispatches tasks using FIFO or PRIORITY logic.

- **`FlowTracer`**  
  Logs all task events, including queueing, execution, conflict, and failure.

- **`ThreadPool`**  
  Manages background threads that execute scheduled tasks.

---

## Project Integration

1. Include public headers: `#include <FlowLock/FlowLock.h>`
2. Add `include/` to your compiler's include paths
3. Link `lib/FlowLock.lib` into your project
4. Compile with C++17 or higher

---

## Design Philosophy

- All components are under the `adapter` namespace
- Mutex-free, tag-driven concurrency model
- Per-task profiling can be enabled or disabled
- Easily extensible via custom policies or tracers

---

## Advanced Examples

### Defining a section with multiple tasks
```cpp
FlowSection section("DataLoading", 3, {"db", "cache"});
section << [](FlowContext& ctx) { /* task 1 */ };
section << [](FlowContext& ctx) { /* task 2 */ };
```

### Adding custom policies
```cpp
FlowLock::instance().getConflictResolver().setPolicy("audio", ConflictResolver::Policy::EXCLUSIVE);
```

---

## FAQ

**Q: Is FlowLock thread-safe?**  
Yes. All internals are protected using localized mutexes and atomic operations.

**Q: Can I use FlowLock without Visual Studio?**  
Yes. It is portable and works with GCC, Clang, etc.

**Q: Is dynamic linking supported?**  
Not in this release. Only a static `.lib` is provided.

**Q: Why does FlowLock avoid using mutexes?**  
To offer a more flexible, predictable, and extensible model for concurrent task execution.

---

If you want extra wiki pages (deep dive into profiling, extending conflict policies, benchmarks), just ask. Otherwise, this is ready to paste into your GitHub wiki.