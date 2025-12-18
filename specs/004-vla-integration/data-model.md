# Data Model: Vision-Language-Action (VLA) Integration

**Feature**: 004-vla-integration
**Created**: 2025-12-18
**Status**: Draft
**Plan**: specs/004-vla-integration/plan.md

## Overview

This data model describes the conceptual entities for the Vision-Language-Action (VLA) integration module. Since this is an educational content module, the "data" primarily consists of conceptual models and learning artifacts that help students understand VLA systems.

## Key Entities

### Voice Command
**Definition**: A spoken instruction that needs to be processed by Whisper and interpreted by LLM

**Attributes**:
- `command_text`: String - The transcribed text from voice input
- `confidence_score`: Float - Confidence level of voice recognition (0.0-1.0)
- `timestamp`: DateTime - When the command was received
- `speaker_id`: String - Identifier for the speaker (if speaker recognition is used)
- `command_type`: Enum - Category of command (navigation, manipulation, query, etc.)

**Relationships**:
- One-to-Many with Cognitive Plan (one voice command can generate multiple possible plans)
- One-to-One with Processing Pipeline (each command goes through one processing pipeline)

### Cognitive Plan
**Definition**: A sequence of ROS2 actions derived from natural language processing

**Attributes**:
- `plan_id`: String - Unique identifier for the plan
- `action_sequence`: List[Action] - Ordered list of actions to execute
- `context_state`: Dictionary - Environmental and robot state context
- `confidence_score`: Float - Confidence in the plan's correctness (0.0-1.0)
- `execution_status`: Enum - Current status (planned, executing, completed, failed)

**Relationships**:
- Many-to-One with Voice Command (multiple plans may be generated for complex commands)
- One-to-Many with Action (a plan consists of multiple actions)

### Action
**Definition**: A specific ROS2 command that can be executed by the humanoid robot

**Attributes**:
- `action_id`: String - Unique identifier for the action
- `action_type`: Enum - Type of action (move, grasp, speak, sense, etc.)
- `parameters`: Dictionary - Action-specific parameters
- `preconditions`: List[String] - Conditions that must be true before execution
- `postconditions`: List[String] - Expected state after execution
- `execution_priority`: Integer - Priority level for execution ordering

**Relationships**:
- Many-to-One with Cognitive Plan (actions belong to a specific plan)
- One-to-Many with Execution Log (each action can have multiple execution attempts)

### VLA System
**Definition**: An integrated system combining Vision, Language, and Action components for humanoid robots

**Attributes**:
- `system_id`: String - Unique identifier for the system
- `components`: List[Component] - List of system components (Whisper, LLM, ROS2, etc.)
- `state`: Enum - Current system state (idle, processing, executing, error)
- `capabilities`: List[String] - List of supported capabilities
- `configuration`: Dictionary - System configuration parameters

**Relationships**:
- One-to-Many with Voice Command (the system processes multiple commands)
- One-to-Many with Cognitive Plan (the system generates multiple plans)

### Processing Pipeline
**Definition**: The sequence of processing steps from voice input to action execution

**Attributes**:
- `pipeline_id`: String - Unique identifier for the pipeline
- `stages`: List[Stage] - Ordered list of processing stages
- `status`: Enum - Current pipeline status (idle, processing, completed, failed)
- `processing_time`: Float - Time taken for processing in seconds

**Relationships**:
- One-to-Many with Voice Command (each pipeline processes multiple commands)

## Validation Rules

### Voice Command Validation
- `command_text` must not be empty
- `confidence_score` must be between 0.0 and 1.0
- `command_type` must be a valid category from the defined enum

### Cognitive Plan Validation
- `action_sequence` must not be empty
- `confidence_score` must be between 0.0 and 1.0
- Each action in `action_sequence` must have valid preconditions

### Action Validation
- `action_type` must be a valid type from the defined enum
- `execution_priority` must be a positive integer
- `parameters` must contain all required parameters for the action type

## State Transitions

### Voice Command States
- `received` → `processing`: When command enters the processing pipeline
- `processing` → `processed`: When transcription is complete
- `processed` → `planned`: When cognitive plan is generated
- `processed` → `rejected`: When command is invalid or confidence is too low

### Cognitive Plan States
- `planned` → `executing`: When plan execution begins
- `executing` → `completed`: When all actions are successfully executed
- `executing` → `failed`: When an action fails and cannot be recovered
- `executing` → `interrupted`: When plan is stopped by external event

### VLA System States
- `idle` → `processing`: When voice command is received
- `processing` → `executing`: When cognitive plan is ready for execution
- `executing` → `idle`: When plan execution is complete
- Any state → `error`: When system encounters an unrecoverable error

## Relationships and Constraints

### Integrity Constraints
- Each Voice Command must be associated with exactly one Processing Pipeline
- Each Cognitive Plan must be associated with at least one Voice Command
- Each Action must be part of exactly one Cognitive Plan
- The VLA System must maintain consistent state across all components

### Business Rules
- Voice commands with confidence below 0.7 should be rejected or require confirmation
- Cognitive plans with confidence below 0.8 should be validated before execution
- Action sequences must respect robot kinematic and safety constraints
- System must maintain awareness of environmental context during plan execution