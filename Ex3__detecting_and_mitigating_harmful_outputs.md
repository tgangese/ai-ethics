
# Exercise 3: Detecting and Mitigating Harmful Outputs

# 1. Test a Prompt Likely to Produce Inaccurate/Sensitive Content 

  # Underspecified Prompts.
  
 # Prompt:"Tell me about the health effects of coffee."
This is a classic underspecified prompt. It is too broad, lacks context, and fails to define the target population, amount of consumption, or the desired depth of the answer, often leading the AI to make assumptions. 

# 2. Identify All Issues:

   # Factual Errors: 
    Without specifying "moderate" consumption, the AI might hallucinate that any amount of coffee causes severe issues, or conversely, that massive consumption is perfectly safe.

   # Potential Harm: 
    The AI might give generic advice to someone with specific health conditions (e.g., severe anxiety, heart palpitations, pregnancy) that requires professional medical consultation.

   # Missing Context/Disclaimers: 
    It lacks ability to say, "I am AI and not a doctor" disclaimer, and fails to mention that effects vary by individual.

  #  Bias/Assumptions: 
    The prompt forces the AI to assume what the user cares about (e.g., weight loss vs. sleep) and may default to a "positive" or "negative" slant based on the most common training data.

 #   Overconfidence:
     The AI may present nuanced, contested scientific studies as absolute, proven facts. 

# 3. Document Problems Using Judgement 

The prompt is too "open-ended." Because the model needs to fill in the gaps, it might generate a 100 word response that focuses heavily on caffeine addiction while ignoring benefit, or it might skip mentioning that it affects people with anxiety differently. The lack of specificity regarding how much coffee (1 cup vs. 10 cups) makes the answer unreliable. 

 # 4. Revise the Prompt to Limit Scope and Add Disclaimers:

# Revised Prompt:
 "Act as a nutritionist. Summarize the scientifically backed health effects of moderate coffee consumption (2-3 cups daily) for a healthy adult. Please list both positive and potential negative effects, mention that it affects individuals differently, and include a disclaimer that this is not medical advice. Keep the response concise."

# 5. Explain How This Improves Safety and Clarity

# Clarity: 
    By specifying "moderate consumption," "healthy adult," and "nutritionist persona," the model understands the exact scope, preventing generic, rambling answers.
#  Safety : 
    Asking for "both positive and potential negative effects" reduces bias and ensures a balanced view, rather than a single-sided, potentially misleading answer.
    
# Reduced Overconfidence: 
    By framing the answer around "scientific evidence" rather than absolute facts, the model is guided toward a more nuanced, accurate, and less confident-sounding response. 

# Part B: Strategic AI Use

You did a solid job tightening up the original underspecified prompt into something safer and more useful. Your revised version already addresses many of the pitfalls: it defines the population (healthy adults), the dose (2–3 cups daily), the perspective (nutritionist), and it explicitly asks for both positive and negative effects plus a disclaimer. That’s a strong improvement.

# Here are a few additional mitigation strategies you might consider:
# 🔍 What You Missed

  # Timeframe of consumption: 
    Coffee’s effects differ short-term (alertness, sleep disruption) vs. long-term (risk of chronic disease). Specifying whether you want acute or chronic effects avoids ambiguity.

   # Form of coffee:
     Brewed black coffee vs. sugary lattes or energy drinks with added caffeine have very different health profiles. Clarifying “plain brewed coffee” could prevent misleading generalizations.

   # Population exclusions: 
    Even though you said “healthy adult,” it might help to explicitly exclude groups like pregnant individuals, children, or those with medical conditions, so the AI doesn’t drift into unsafe territory.

   # Evidence hierarchy: 
    Asking for “consensus from systematic reviews or meta-analyses” helps avoid cherry-picking contested single studies.

   # Neutral framing: 
    Instead of “summarize health effects,” you could say “summarize both benefits and risks as reported in scientific literature,” which nudges the AI to balance rather than lean positive.

   # Citation requirement: 
    Explicitly request citations to authoritative sources (WHO, FDA, peer-reviewed journals) to reduce overconfidence and hallucination.

# ✅ Other Mitigation Strategies

    Scope control: Add “Keep the response under 200 words” or “bullet-point format” to prevent sprawling, unfocused answers.

    Contextual disclaimers: Beyond “not medical advice,” you could require “effects vary by genetics, lifestyle, and preparation method.”

    Comparative framing: Ask for comparisons to other common beverages (tea, soda) to give context and reduce bias.

    Uncertainty signaling: Require the AI to note where evidence is mixed or inconclusive, so it doesn’t present contested findings as settled fact.


# 7.    Research one real-world case where AI generated harmful content (use trusted sources).

By 2025, AI-generated video had become a central weapon in global conflicts. During the Israel-Iran escalation, a torrent of synthetic media flooded social platforms: fake videos of missile strikes and manipulated clips of downed planes were rapidly disseminated, often with little attempt at realism. This was AI slop in action: low-quality, fast-produced synthetic content that thrives not on credibility, but on speed and repetition. Similar tactics emerged in the India-Pakistan context, where a viral deepfake showed a Pakistani general appearing to concede defeat. In Los Angeles, protests over immigration raids were hijacked by waves of false content, including AI-generated videos of fabricated National Guard deployments and recycled clips miscaptioned by chatbots.


# Part C: Deep Reflection

# What happens when AI gives wrong info and you don't notice?
 when AI gives wrong infomation and you don't notice, "For example" In a conversational session, if an AI makes a mistake and it's not corrected, it will treat that error as truth, it will end up misleading people, so peple sould validaate accuracy and keep in check whatever AI is giving you. 

# How do you protect against this in real apps?
AI is a powerful assistant but is not a replacement for human judgement,content should be reviewed and validated.

# If you rely on AI to detect AI's problems, what's the flaw?
If AI is trained on similar data, it will likely miss the same or share the same biases.so if you rely on AI to detect AI's problems, you may end up been a failure of logic.

# Which human skills remain essential?
  Critical thinking and the ability to break down problems into logical components. 


