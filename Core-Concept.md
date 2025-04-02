# What is the Problem?
Threat modeling is a vital part of building secure systems, but it’s no walk in the park. It’s a process that blends creativity with precision, requiring threat modelers to juggle multiple skills at once. Here’s what makes it so challenging:

- Understanding Complex Designs: Threat modelers need to dig into design documents—think diagrams, technical descriptions, and assumptions—and interpret them accurately. Missing a detail could mean overlooking a critical vulnerability.
- Applying Security Know-How: It’s not enough to understand the design; you also need deep knowledge of security principles. For example, spotting threats across categories like STRIDE (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege) takes expertise.
- Balancing Logic and Creativity: Identifying potential threats isn’t a straightforward checklist—it’s a brain-intensive exercise. You have to think logically about how a system works while creatively imagining where attackers might strike.
This combination makes threat modeling both mentally exhausting and time-consuming, especially for large or intricate systems. Plus, it often requires a level of skill that not every team has on hand, leaving many struggling to keep up.

# Overview of Deep-TM
Deep-TM is here to make threat modeling easier, more reliable, and accessible to everyone. It does this with a team of three specialized agents, each tackling a key piece of the puzzle:

1. Relationship Agent:
This agent kicks things off by processing your design document—whether it’s Mermaid diagrams, text descriptions, or assumptions. Drawing inspiration from Microsoft’s GraphRAG, it extracts entities (like components or users) and their relationships (how they connect). By organizing the document into a structured format, it sets the stage for accurate analysis and helps avoid LLM slip-ups.
2. STRIDE Agent:
Next up, this agent takes the relationships and runs them through the STRIDE framework. For each connection, it aims to identify at least three potential threats per category—Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, and Elevation of Privilege. If a category doesn’t apply, it marks it as “not applicable.” This ensures a thorough, tailored threat list.
3. Mitigation Agent:
Finally, this agent steps in to pair each threat with practical solutions. Using a deep search approach, it scours trusted sources like NIST, OWASP, MITRE, and cloud provider docs to find and validate mitigations. The result? Context-specific strategies you can actually implement.

Together, these agents automate the toughest parts of threat modeling while keeping the output dependable—perfect for real-world use.