# Software Requirements Specifications (SRS)

## IEEE Standard in a nutshell 

### Nature of SRS

The basic issues that the SRS writer shall address are the following:
- Functionality
- External interfaces
- Performance
- Attributes
- Design constraints imposed on the implementation
SRS should define all of the software requirements without describing any design or implementation details and without adding any additional constraints to ones needed.

### Characteristics of a good SRS

- _Correct_ <=> every requirement stated shall be meet by the software.
- _Unambiguous_ <=> there's only one interpretation for what's written.
- _Complete_ <=> it contains all significant requirements, all possible responses to different inputs, all references, definitions of specific terms and units of measure.
- _Consistent_ <=> it's internally consistent.
- _Ranked for importance or stability_ <=> each requirement has a unique identifier to indicate its importance/stability.
- _Verifiable_ <=> every requirement stated can be verified with some finite cost-effective process.
- _Modifiable_ <=> the structure and style make the requirement easy to change while keeping consistency and correctness.
- _Traceable_ <=> the origin of each of its requirements is clear and facilitates referencing.

### SRS preparation and evolution

In a real project customer and supplier should jointly prepare the SRS writing all is known at that time. The SRS could be (and often are) updated as the software development progresses.

### The parts of an SRS

- **1. Introduction**
  - Purpose --> purpose and audience
  - Scope --> identify the software products
  - Definitions, acronyms and abbreviations --> to properly understand the document
  - References --> list of referenced document and sources
  - Overview 
- **2. Overall description**
  - Product perspective --> put the product into perspective with other related products (system interfaces, user interfaces, hardware interfaces, software interfaces, ...)
  - Product functions --> major functions that the software will perform
  - User characteristics
  - Constraints
  - Assumptions and dependencies --> factors that affect the requirements
- **3. Specific Requirements**  
This section should contain all of the software requirements to a level of detail sufficient to enable designers to design a system to satisfy those requirements, and testers to test that the system satisfies those requirements. Example of fields: external interfaces, functions, performance requirements, design constraints, attributes, ...

## SRS standard applied to this project

The SRS should follow the outline described in the **Parts of an SRS**, but it'll be restricted only to the parts relevant for our small project. We'll focus mainly on the third part in order to write **functional requirements**.
Each requirement has:
- name/ID
- title
- description
- optional fields as appropriate
In order to fulfil the IEEE standard the resulting SRS should have all the **Characteristics of a good SRS**.

Reference: IEEE Recommended Practice for Software Requirements Specifications (IEEE Std 830-1998).