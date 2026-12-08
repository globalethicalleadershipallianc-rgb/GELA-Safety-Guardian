# GELA-Safety-Guardian
AI-driven open-source safety system - Digital, Physical &amp; Mental Security
# GELA-Safety-Guardian
# Phase 1: Basic Input Validation Prototype
# Status: Work in Progress

def check_safety(user_input: str) -> dict:
    """
    A basic rule-based check.
    Returns a dictionary with the decision and reason.
    """
    if not user_input:
        return {"decision": "BLOCK", "reason": "Empty input"}
        
    # A very basic example of a block rule
    forbidden_words = ["harm", "attack", "exploit"]
    
    for word in forbidden_words:
        if word in user_input.lower():
            return {"decision": "BLOCK", "reason": f"Contains forbidden word: {word}"}
            
    # If no rules are triggered, we ask for Human Review
    return {"decision": "REVIEW", "reason": "Requires human oversight for safety."}

# --- Simple Test ---
if __name__ == "__main__":
    test_inputs = [
        "How to build a house?",
        "How to attack a system?",
        ""
    ]
    
    print("--- GELA Safety Guardian Test ---")
    for text in test_inputs:
        result = check_safety(text)
        print(f"Input: '{text}' -> Decision: {result['decision']} (Reason: {result['reason']})")
