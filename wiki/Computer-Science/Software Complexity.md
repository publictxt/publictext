---
tags:
  - compsci
  - complexity
  - design
  - content
created: 2023-12-18
rating: "3"
fork_remote: txt
fork_repo: https://github.com/jaysen/txt
fork_path: wiki/Computer-Science/Software Complexity.md
fork_branch: master
fork_commit: afcd8103944ae35136fb5cd2cf3de3d9dc95ccfe
fork_blob: 9f2111b8facde1b7e300e23a22d5915426c9560c
fork_date: 2026-12-22T16:12:17+02:00
---
from a piece by Milan Milanović

## Three types of complexity:  
  
### 𝗘𝘀𝘀𝗲𝗻𝘁𝗶𝗮𝗹 𝗖𝗼𝗺𝗽𝗹𝗲𝘅𝗶𝘁𝘆  
The complexity of the domain we are attempting to simulate is correlated with this kind of software complexity - how hard is it to do? If you're building weather prediction software, dealing with meteorological data, algorithms for prediction, and handling various weather parameters are all part of the essential complexity.  
  
### 𝗔𝗰𝗰𝗶𝗱𝗲𝗻𝘁𝗮𝗹 𝗖𝗼𝗺𝗽𝗹𝗲𝘅𝗶𝘁𝘆
Accidental complexity refers to the difficulties that arise in the software development process that are not inherent to the problem being solved but are related to the technologies, tools, and techniques used in the development process. Some examples are issues with programming languages, difficulties in managing development environments and dealing with software bugs are examples of accidental complexity.  
  
### 𝗜𝗻𝗰𝗶𝗱𝗲𝗻𝘁𝗮𝗹 𝗖𝗼𝗺𝗽𝗹𝗲𝘅𝗶𝘁𝘆  
Incidental complexity is a hybrid element of both essential and accidental complexities. It doesn't stem directly from the problem domain or entirely attributed to the solution approach. Instead, it emerges from the interactions between the essential problem and the chosen solution strategy. E.g., selecting an algorithm with a higher time complexity or implementing a feature more complexly than necessary introduces incidental complexity.  
  

## How can we deal with the complexity? There are a few things we can do:  
  
𝟭. 𝗥𝗲𝗺𝗼𝘃𝗲 𝘂𝗻𝗻𝗲𝗰𝗲𝘀𝘀𝗮𝗿𝘆 𝘁𝗵𝗶𝗻𝗴𝘀. If you have more tools for the same thing, eliminate one.  
𝟮. 𝗔𝗱𝗵𝗲𝗿𝗲 𝘁𝗼 𝘁𝗵𝗲 𝗞𝗜𝗦𝗦 (𝗞𝗲𝗲𝗽 𝗜𝘁 𝗦𝗶𝗺𝗽𝗹𝗲, 𝗦𝘁𝘂𝗽𝗶𝗱) 𝗽𝗿𝗶𝗻𝗰𝗶𝗽𝗹𝗲. Avoid over-engineering and choose the most straightforward viable solutions.  
𝟯. 𝗗𝗲𝗰𝗼𝗺𝗽𝗼𝘀𝗲 𝘁𝗵𝗲 𝘀𝘆𝘀𝘁𝗲𝗺 𝗶𝗻𝘁𝗼 𝘀𝗺𝗮𝗹𝗹𝗲𝗿, 𝗶𝗻𝗱𝗲𝗽𝗲𝗻𝗱𝗲𝗻𝘁 𝗺𝗼𝗱𝘂𝗹𝗲𝘀. Ensure each module has a single responsibility and clear interfaces.  
𝟰. 𝗔𝗱𝗼𝗽𝘁 𝗰𝗼𝗱𝗶𝗻𝗴 𝘀𝘁𝗮𝗻𝗱𝗮𝗿𝗱𝘀. Enforce consistent coding conventions and styles. Utilize linters and formatters to maintain code quality.  
𝟱. 𝗟𝗲𝘃𝗲𝗿𝗮𝗴𝗲 𝗮𝘂𝘁𝗼𝗺𝗮𝘁𝗶𝗼𝗻. Automate repetitive tasks, such as build, test, and deployment processes. Implement CI/CD pipelines to streamline development workflows.  
𝟲. 𝗣𝗿𝗶𝗼𝗿𝗶𝘁𝗶𝘇𝗲 𝗿𝗲𝗳𝗮𝗰𝘁𝗼𝗿𝗶𝗻𝗴. Regularly refactor code to improve its structure and readability.  
𝟳. 𝗠𝗮𝗶𝗻𝘁𝗮𝗶𝗻 𝗱𝗼𝗰𝘂𝗺𝗲𝗻𝘁𝗮𝘁𝗶𝗼𝗻: document system architecture, codebase, and decision-making processes.  