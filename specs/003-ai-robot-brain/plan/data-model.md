# Data Model: AI-Robot Brain (NVIDIA Isaac™)

**Feature**: 003-ai-robot-brain
**Created**: 2025-12-18
**Model Type**: Content Entities

## Content Entities

### Chapter Entity
- **Name**: Chapter
- **Fields**:
  - id: string (unique identifier like "isaac-sim", "isaac-ros", "nav2-humanoid")
  - title: string (chapter title)
  - number: integer (chapter sequence: 1, 2, 3)
  - learningObjectives: array of strings (specific learning goals)
  - contentSections: array of ContentSection entities
  - exercises: array of Exercise entities
  - examples: array of Example entities
  - prerequisites: array of strings (required knowledge)
  - estimatedDuration: integer (minutes to complete)
- **Relationships**:
  - Contains multiple ContentSection entities
  - Contains multiple Exercise entities
  - Contains multiple Example entities

### ContentSection Entity
- **Name**: ContentSection
- **Fields**:
  - id: string (unique section identifier)
  - title: string (section title)
  - type: enum (theory, example, exercise, summary)
  - content: string (markdown content)
  - order: integer (position within chapter)
  - learningObjectives: array of strings (objectives addressed)
- **Relationships**:
  - Belongs to one Chapter entity
  - May reference other ContentSection entities (cross-references)

### Example Entity
- **Name**: Example
- **Fields**:
  - id: string (unique example identifier)
  - title: string (example title)
  - description: string (what the example demonstrates)
  - explanation: string (step-by-step explanation of concepts)
  - relatedConcepts: array of strings (concepts demonstrated)
  - difficulty: enum (intermediate, advanced)
- **Relationships**:
  - Belongs to one Chapter entity
  - References ContentSection entities where it's used

### Exercise Entity
- **Name**: Exercise
- **Fields**:
  - id: string (unique exercise identifier)
  - title: string (exercise title)
  - description: string (what students should understand)
  - instructions: string (step-by-step instructions)
  - expectedOutcome: string (what success looks like)
  - difficulty: enum (intermediate, advanced)
  - estimatedTime: integer (minutes to complete)
  - solution: string (optional solution or guidance)
- **Relationships**:
  - Belongs to one Chapter entity
  - References ContentSection entities for context

### Isaac Technology Concept Entity
- **Name**: IsaacTechnologyConcept
- **Fields**:
  - id: string (unique concept identifier)
  - name: string (concept name like "photorealistic rendering", "visual slam", "footstep planning")
  - description: string (what the concept means)
  - applications: array of strings (where the concept is used)
  - relatedConcepts: array of strings (connected concepts)
  - complexity: enum (intermediate, advanced)
- **Relationships**:
  - Referenced by multiple ContentSection entities
  - May relate to other IsaacTechnologyConcept entities

### Humanoid Robot Entity
- **Name**: HumanoidRobot
- **Fields**:
  - id: string (unique identifier)
  - name: string (robot type/model reference)
  - description: string (humanoid-specific characteristics)
  - movementConstraints: array of strings (bipedal-specific constraints)
  - sensorConfiguration: array of strings (sensor setup for humanoid)
- **Relationships**:
  - Referenced by Nav2 and Isaac ROS content sections
  - Connected to navigation and perception concepts

## Validation Rules

### Chapter Validation
- Each chapter must have at least 3 content sections
- Learning objectives must be specific and measurable
- Estimated duration must be between 30-120 minutes
- Chapter number must be sequential (1, 2, 3)

### ContentSection Validation
- Content must be in valid markdown format
- Type must be one of the defined enum values
- Order within chapter must be sequential without gaps

### Example Validation
- Explanation must clearly connect concepts to practical understanding
- Difficulty level must match the target audience (students with ROS2 knowledge)
- Must reinforce key Isaac technology concepts

### Exercise Validation
- Instructions must be clear and unambiguous
- Expected outcome must be achievable with provided information
- Difficulty must align with the chapter's learning objectives

## State Transitions

### Content Development States
- **Draft**: Initial content creation
- **Reviewed**: Content reviewed by subject matter expert
- **Validated**: Content tested with target audience
- **Published**: Ready for inclusion in documentation

## Relationships Summary

- Chapter [1 to many] ContentSection
- Chapter [1 to many] Example
- Chapter [1 to many] Exercise
- ContentSection [many to many] IsaacTechnologyConcept
- IsaacTechnologyConcept [many to many] IsaacTechnologyConcept (related concepts)
- ContentSection [many to many] HumanoidRobot (when relevant)