# Summary

[Introduction](./introduction.md)

---

# Getting Started

- [What is copper-rs?](./what-is-copper.md)
- [copper-rs vs ROS](./copper-vs-ros.md)
- [Setting Up Your Environment](./setup.md)

---

# Your First Copper Project

- [Project Structure Overview](./project-structure.md)
- [The Task Graph: copperconfig.ron](./task-graph.md)
- [Defining Messages](./messages.md)
- [Writing Tasks: tasks.rs](./task-traits.md)
- [Task Anatomy: Types and Methods](./task-anatomy.md)
- [Task Lifecycle](./task-lifecycle.md)
- [The Remaining Files and Running](./main-rs.md)

---

# Modify Our First Copper Project

- [Controlling the Loop Frequency](./frequency.md)
- [Feedback Loops and Delayed Delivery](./feedback-loops.md)
- [Shared Reference Time](./clock-sync.md)
- [Adding the Console Monitor](./monitoring.md)
- [Logging and Replaying Data](./logging-replay.md)
- [Self-Describing Logs](./self-describing-logs.md)
- [Exporting Data to Other Formats](./export-formats.md)
- [Streaming Logs and Live Telemetry](./logstream-telemetry.md)
  - [Transport and Receiver Reference](./logstream-reference.md)
- [Using Missions](./missions.md)
- [Choosing an Application Lifecycle](./app-lifecycle.md)
- [Keeping State Across a Mission Switch](./mission-migration.md)

---

# Let's get organized

- [From Project to Workspace](./workspace.md)
- [Modular Configuration](./modular-config.md)
- [Reusing Community Components](./ecosystem.md)
- [Automating Tasks with Just](./justfile.md)

---

# Going Further

- [Advanced Task Features](./advanced-tasks.md)
- [Writing a Bridge](./bridges.md)
- [Interfacing a Simulator](./simulators.md)
- [Useful Resources](./resources.md)
- [Python Support](./python.md)

---

# Performance and Stack Tuning

- [Performance Basics](./performance-basics.md)
- [Reading Performance Metrics](./reading-performance-metrics.md)
- [Troubleshooting Performance](./troubleshooting-performance.md)
- [Thread Pools, Affinity, and Real-Time Scheduling](./thread-pools.md)
- [Profile-Guided Scheduling](./profile-guided-scheduling.md)
