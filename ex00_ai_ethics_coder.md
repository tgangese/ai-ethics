
# Part A: The Critical Distinction

# 1. Write down your honest answers:

# How have you used AI for coding so far?

  I use AI to help me understand the logic behind my code.

# Do you ask AI for solutions before trying yourself?

   No, i usually try to solve problems my self before seeking for help.
   Note:I usally seek the help of AI to learn when facing challenges beyond my control as a beginner.

# Can you explain code you've submitted without AI's help?

     definently, if I'm able to write code myself, i should be able to explain it without the use of AI.
     I only seek the help of Ai when i want details explaination of my code to learn more.

# What would happen if AI was suddenly unavailable during an exam or interview?

  In a situation where AI is unavailable during exam or job test, I belived my experience in Golang and so many checkpoint and paneling during my piscine, i should be able to attempt the question.

 # 2. Identify your current pattern: Which learner are you now? Learner A: "AI is my answer generator" Learner B: uses AI as a learning amplifier.

    My current pattern is Learner B, I uses AI as a learning amplifier. I use AI to explore deeper, not to avoid thinking

# 3.    Write a brief paragraph: Where are you now, and where do you want to be?
 Right now, I'm a intermediate learner, I use AI to explain and to guide me, but i still think and decide on what to do.
 My goal is to become someone who can think and explain code myself and only use Ai as a support tool.



 # Part B: The Wrong Way vs. The Right Way

# Track B The Right Way

# Write pseudocode for a palindrome check

My function name is check_Palindrome, Imagine someone gives you a word, like madam, or a number, like 121. Keep the original safe. Write it down exactly as it was given. Make a backwards version. Read the word or number from the end back to the beginning. For madam, reading backwards gives madam. For 121, reading backwards gives 121. For hello, reading backwards gives olleh. Compare the two versions. If the original and the backwards version are the same, then it’s a palindrome. If they are different, then it’s not a palindrome. Say the result. Example: madam “The value entered is a palindrome.” Example: hello “The value entered is not a palindrome.”


# Implement your solution in Python
``` python
def check_palindrome(string):

    original = string


    reversed_string = original[::-1]

    if original == reversed_string:
        
        print("The value entered is a palindrome.")
    else:
        print("The value entered is not a palindrome.")

user_input = input("Enter a word or number: ")
check_palindrome(user_input)
 

 # debug code 

 def check_palindrome(string):
    # Remove spaces and convert the string to lowercase
    # This ensures that case differences and spaces don't affect the palindrome check
    string = string.replace(" ", "").lower()
  
    # Store the cleaned version of the string
    original = string

    # Reverse the string using slicing
    reversed_string = original[::-1]

    # Compare the original and reversed strings
    if original == reversed_string:
        # If they match, it's a palindrome
        print("The value entered is a palindrome.")
    else:
        # If they don't match, it's not a palindrome
        print("The value entered is not a palindrome.")

# Prompt the user to enter a word or number
user_input = input("Enter a word or number: ")

# Call the function with the user's input
check_palindrome(user_input)

# Step 2: Strategic AI use After you have a working solution.

# Time Complexity

    String reversal ([::-1]) → O(n), where n is the length of the string.

    Comparison (==) → also O(n), since Python must check each character.

    Overall complexity → O(n).
    This is optimal because you must inspect every character at least once to determine if it’s a palindrome.

# Edge Cases You Might Be Missing

    Empty string → should it count as a palindrome? (By convention, yes.)

    Single character → always a palindrome.

    Mixed case → you handled this with .lower().

    Whitespace → handled with .replace(" ", ""), but what about tabs, newlines, or multiple spaces?

    Punctuation → "A man, a plan, a canal: Panama" won’t be recognized unless you strip punctuation.

    Numbers with formatting → "12321" works, but "12,321" won’t unless commas are removed.

    Unicode characters → accents, emojis, or non-Latin scripts may behave unexpectedly.

# Alternatives and Trade-offs

    Two-pointer approach

        Compare characters from both ends moving inward.

        Avoids creating a reversed copy → saves memory.

        Still O(n), but more space-efficient.

    Recursive approach

        Elegant but less efficient for very long strings due to recursion depth limits.

    Regex cleaning

        Use regex to strip non-alphanumeric characters before checking.

        More flexible for punctuation-heavy inputs.

    Built-in utilities

        Libraries like re or collections.deque can simplify preprocessing or comparisons.

# Performance on Very Long Strings

    Memory usage: [::-1] creates a full copy of the string, doubling memory usage. For extremely large strings (hundreds of MBs), this can be costly.

    Speed: Still linear, but Python’s slicing is highly optimized in C, so it’s fast in practice.

    Alternative for huge inputs: The two-pointer method avoids copying and works in-place, making it more memory-efficient.

# Summary:
Your approach is clean and efficient for typical use cases. For production-grade palindrome checking (especially with sentences or very large inputs), you’d want to:

    Normalize input more thoroughly (strip punctuation, handle Unicode).

    Consider a two-pointer approach for memory efficiency.

Would you like me to show you a two-pointer implementation with comments, so you can compare it directly to your current slicing-based version?

# Step 3: Reflection

   # What did you learn by struggling first?
   I learnt so many approach to solve problems when my code is not giving me desire results.

   # How is your understanding different than if you'd just asked for the solution?
   My understaning is different now because: 
   I  have more confidence in myself and i get enligthen the more whenever i solve a particular challenge 
    myself.

# Can you now implement similar functions (reverse a string, find duplicates) without AI?
yes, i can write similer function but not to perfection.
# What mental model did you build?
My cognitive ability to understand, predict,decision-making and problem-solving. 

# Part C: Testing Your Understanding


# use AI strategically:
Edge Cases Still Missing

    Punctuation and symbols: "A man, a plan, a canal: Panama" won’t be recognized unless you strip commas, colons, etc.

    Tabs/newlines/other whitespace: .replace(" ", "") only removes regular spaces, not \t or \n.

    Unicode characters: Accents (é vs e), emojis, or non-Latin scripts may behave unexpectedly.

    Numbers with formatting: "12,321" won’t be recognized as a palindrome unless commas are removed.

    Empty string: By convention, usually considered a palindrome.

    Case sensitivity bug: In Python, it should be .replace(" ", ""), not .Replace(" ", "") (capital R will throw an error).

# Efficiency Considerations

Your current approach:

    Time complexity: O(n) for reversal + O(n) for comparison → overall O(n).

    Space complexity: O(n) because slicing creates a full reversed copy.

For most inputs, this is perfectly fine. But for very long strings (hundreds of MBs):

    Memory overhead from creating a reversed copy can be significant.

    A two-pointer approach avoids copying:
    python

    def check_palindrome(string):
        string = ''.join(ch.lower() for ch in string if ch.isalnum())  # keep only letters/numbers
        left, right = 0, len(string) - 1
        while left < right:
            if string[left] != string[right]:
                print("Not a palindrome.")
                return
            left += 1
            right -= 1
        print("Palindrome.")

        Same O(n) time.

        O(1) extra space (no reversed copy).

 # Alternatives and Trade-offs

    Regex cleaning: re.sub(r'[^a-z0-9]', '', string.lower()) → strips punctuation and symbols in one step.

    Deque approach: Pop from both ends for comparison. More explicit but less efficient than slicing.

    Recursive check: Elegant but limited by recursion depth.

# Summary:
Your function works well for simple cases, but you’ll want to:

    Fix .Replace → .replace.

    Handle punctuation and all whitespace.

    Consider a two-pointer approach for very large strings to save memory.

# Part D: The Fairness Contract:

   # 1. I will use AI when:

    After I've attempted a problem for at least 20 minutes

    To understand why my solution works/doesn't

    To explore alternatives after I have a working solution


   # 2. I will NOT use AI when:

    I haven't tried the problem myself

    I'm taking an assessment or test

    I need to build fundamentals


 # 3. I know I'm using AI fairly when:

    I can explain my code without looking at AI's response

    I could solve similar problems without AI

    I feel more confident in my abilities
# Sign and date this contract. GANGESE TERKULA 2026-02-15


# Part E: Real-World Scenario Analysis

# Interview: "Explain how you'd implement a caching system." If you always relied on AI, can you answer?
 No,relying on AI will always be a big challenge when you are faced with the real world scenerios.
  In a system where people are no longer learning to solve problem themselves but rely on AI, their level of incompitence will always show.

  # Production bug at 2 AM: AI is unavailable. Can you debug code you don't fully understand?

  That will be a very big challenge when you depends on AI to fix issues,that is why it's good to learn how to debug code yourself and only use AI as a tool to learn and not to depends on it to solve problems.

  # New tech with little documentation: If you never learned to read docs and experiment, what happens

  It will be a very difficut task if you never learned to read docs and experiment
# Write a paragraph: How does using AI fairly now prepare you for these scenarios?
 using AI fairly today will prepared you for real-world challenges because:
 when using it to learn,it will help you to have indept knowledge in your profession and in turn make you discover a lot of hidden potential. 

# Part F: Building Irreplaceable Skills


  Rate yourself 1–5 and write an improvement plan for your lowest area:

    Problem decomposition                    4/5
    Systems thinking                         3/5
    Critical evaluation                      3/5
    Debugging mindset                        3/5
    Conceptual understanding (the "why")     3/5

# Action plan: 3 specific actions this week to improve it without outsourcing thinking to AI.

Practice solving coding challenges.
Reading documentation.
Review peers code, learn performance.
