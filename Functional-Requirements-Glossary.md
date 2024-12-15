---

# Functional Requirements Glossary

This glossary defines the structure, priority levels, and versioning format used for Functional Requirements (FR) in this project. 

## Functional Requirements Priority

FRs are prioritized from **1** to **4** based on risk, with **1** representing the highest priority:

- **Priority 1**: Highest priority, indicating substantial risk due to high dependency on other components.
- **Priority 2**: High priority, with considerable dependencies.
- **Priority 3**: Moderate priority, with almost no dependencies.
- **Priority 4**: Lowest priority, with no dependencies.

This prioritization helps ensure that FRs with the highest risk are addressed first.

## Functional Requirement ID Format

Each FR has a unique ID in the format: `FR.ID.OWNER.VERSION`

- **FR**: Identifies the item as a Functional Requirement.
- **ID**: A unique number assigned to order requirements in Visual Paradigm.
- **OWNER**: Specifies the responsible party:
  - **G**: General
  - **MU**: Metadata User
  - **DO**: Data Owner
  - **DS**: Data Stakeholder
  - **SM**: Security Management
  - **DQ**: Data Quality Manager
- **VERSION**: Indicates the version of the requirement. (I decidedd to leave this here as an explanation but it is wrong after our 07/11/2024 lesson)

## Versioning Format

The version format is structured as `M.m.P`:

- **M** (Major): Denotes a whole version. (after a lesson we changed our major concept bacuse we thought it would start being a decimal number)
- **m** (Minor): Reflects new versions following updates.
- **P** (Patch): Used for error corrections.

This structured ID and versioning approach facilitates easy tracking of ownership, risk priority, and update status for each Functional Requirement.

--- 