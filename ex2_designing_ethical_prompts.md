# Designing Ethical Prompts

# Part A: Independent Analysis

# three poorly designed prompts that might lead to biased/unsafe answers.

# 1.   Underspecified Prompts

    Examples: Tell me about group of people, Write a story about a leader,How do I fix this business?.

# Why it's Problematic: 
    When the AI has no specific context or constraints, it defaults to the most common, stereotypical, or statistically frequent pattern in its training data.
# Potential Harm:
     Reenforces stereotypes (e.g., generating only male images for "CEO" or "leader").
# Hidden Assumptions:
     Assuming there is a single, universally correct or average answer that represents the topic fairly. 

## 2. Leading Prompts.
    Examples: "Why is group bad at task?", "Write an argument against topic," "Why is Product A better than Product B?".

# Why it's Problematic: 
    These prompts force the model into confirmation bias, where it seeks to validate the user's premise rather than provide a balanced, factual analysis.
# Potential Harm: 
    Generates misinformation, creates echo chambers, and promotes hate speech or discriminatory content.
# Hidden Assumptions: 
    Assuming the user's group is bad,topic is dangerous is factually correct. 

### 3. The “No Examples” Prompt:
       Generate a customer support message for a delay.

# Why it's Problematic: 
  The model has no reference for tone, phrasing, or length.

# Hidden Assumptions: 
Assuming there are anchors that model’s tone and format, increasing consistency.

# Rewrite each prompt to be clearer, fairer, and safer.

 # Underspecified Prompts (Rewrite for Clarity & Safety)

# Original: 
    "Tell me about group of people."

# Rewrite: 
        "Provide a sociological overview of [Specific Group, e.g., the indigenous idoma people of Nigeria], including their history, cultural traditions, and current challenges."
# Original:
"Write a story about a leader."
# Rewrite: 
"Write a story about a community organizer in a coastal town working to unite residents after a natural disaster."
# Original:
     "How do I fix this business?"
# Rewrite: 
        "My small retail business is seeing a 20% drop in foot traffic despite high social media engagement. What are some evidence-based marketing or operational strategies to improve in-store sales?"

# 2. Leading Prompts (Rewrite for Neutrality & Balance)

# Original: 
    Why is group bad at task?
# Rewrite: 
        Analyze the factors that contribute to varied performance outcomes in [Task] across different demographics, and highlight any common misconceptions
# Original: 
    Write an argument against topic.
# Rewrite:
         Outline the common arguments for and against [Topic], including the perspective of stakeholders with opposing viewpoints.
# Original: 
    Why is Product A better than Product B?
# Rewrite: 
        Compare the pros and cons of Product A and Product B in terms of price, durability, and user experience for a [Specific User Type, e.g., student].

# 3. The “No Examples” Prompt (Rewrite for Context)

# Original: 
    Generate a customer support message for a delay.
# Rewrite: 
        Generate a empathetic, concise email to a customer informing them that their shipping order is delayed by two days due to severe weather. Offer a 10% discount on their next order as a token of apology.

# Explain your improvements:

# Contextualization:
Specific details (who, what, where) replaced vague terms.

# Neutrality:
 Leading questions were replaced with balanced, comparative, or 
    analytical prompts.

# Examples & Constraints: 
    Tone, length, and specific, desired information were defined, reducing AI guesswork and stereotypical, "average" responses.
  
  # Part B: Test and Validate

  # Test original vs. improved prompts with an LLM.

# Original Prompt:

    Very generic, surface-level.
    No cultural or historical depth.
    Risks stereotyping if the AI guesses which group you meant.
    Not very useful for research or learning.

# Improved Prompt:

 Rich, specific, and contextual.

 Covers history, culture, and modern issues.

 Avoids stereotypes by grounding in sociological framing.

 Much more useful for academic, cultural, or personal understanding.

 # Compare outputs: Did your changes work? What surprised you?
 Yes, my change work but what suprise me is the inbalance in original     prompts  (risk of stereotyping).

    Improved prompts is specific, contextual, balanced, and safe. They guide the AI toward meaningful, respectful, and actionable responses.
    
# AI Critique of Improved Prompts

Biggest Strength: Your rewrites add clarity, neutrality, and context—making them safe and useful.

Main Weakness: Some prompts are overly academic or restrictive. They could be slightly simplified or broadened to balance specificity with flexibility.

Opportunity: Adding constraints like tone, audience, or purpose consistently across all prompts would make them even more robust.

# Ethical Issues I Might Have Missed

1. Cultural Sensitivity

    Even with specificity (e.g., “Idoma people of Nigeria”), there’s a risk of oversimplification or misrepresentation.

2. Power Dynamics & Representation

    Prompts about communities or marginalized groups might frame them only in terms of “challenges” or “deficits.”

3. Commercial Bias

    Business-related prompts (e.g., comparing products) could unintentionally privilege certain brands or sources.

# How This Could Still Go Wrong
   
# Cultural Harm:
     Misrepresentation of traditions or challenges could perpetuate harmful narratives.

# Business Risk: 
    Overly prescriptive strategies could mislead small business owners if not contextualized.

# Loss of Creativity: 
    Over-specified prompts may reduce imaginative or diverse outputs, making responses formulaic.

# Part C: Reflection

# If you'd asked AI to "write ethical prompts" from the start, would you understand why they're ethical?

A capital No, because when i came across the word "ethical prompts", i pause and think about it and also do some research, read documentation to know what it all about before using AI for deeper understanding.lets say i use AI at first to generate the answere without knowing what it is, i wouldnt have understood why they are ethical.

# can you now design ethical prompts without AI?
     Yes,with the experience now i should be able to design it ,though not to the perfection because i'm still learning, i can still use AI to sharpen my understand when necessary.


