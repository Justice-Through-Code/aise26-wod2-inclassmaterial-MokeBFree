# Code Review Exercise - In-Class Breakout

**Duration:** 15 minutes  
**Format:** Individual work with team discussion  
**Objective:** Practice identifying security vulnerabilities and writing professional code review comments

---

## The Code to Review

You're reviewing this Python authentication code that has multiple security issues. Your job is to find them and provide professional feedback.

```python
# auth_system.py - Find the security issues
import requests
import sqlite3
import hashlib

API_KEY = "sk-live-1234567890abcdef" #Hardcoded API Key - place in env file
DATABASE_URL = "postgresql://admin:password123@localhost/prod" #this should also be in the .env file
DEBUG_MODE = True #This should be False 

def authenticate_user(username, password):
    conn = sqlite3.connect("users.db")
    query = f"SELECT * FROM users WHERE username='{username}' AND password='{password}'" 
    
    """**🔴 SECURITY: Possible SQL Injection**
**Line 25:** SQL query built as F string allows for SQL injection
**Impact:** malicious actors could gain access to sensitive data
**Suggestion:** 

# Instead of this vulnerable code:
    query = f"SELECT * FROM users WHERE username='{username}' AND password='{password}

# Use this secure approach:
Use placeholders (?) and pass the values as a tuple to execute():

**Priority:** Critical"""

    
    result = conn.execute(query).fetchone()
    
    print(f"Login attempt: {username}:{password}") #Password stored as plain text
    
    """**🔴 SECURITY: Sharing secrets**
**Line 43:** Password stored as plain text
**Impact:** malicious actors could gain access to sensitive data
**Suggestion:** 

# Instead of this vulnerable code:
    print(f"Login attempt: {username}:{password}")

# Use this secure approach:
mask the password instead of plain text

**Priority:** Critical"""


    response = requests.post("https://api.auth.com/verify", 
                           data={"user": username, "key": API_KEY})
    
    return response.json()

def reset_password(user_id, new_password):
    conn = sqlite3.connect("users.db")
    query = f"UPDATE users SET password='{new_password}' WHERE id={user_id}" #SQL Injection risk

    """**🔴 SECURITY: SQL Injection Risk**
**Line 66:** query set as f-string
**Impact:** malicious actors could gain access to sensitive data
**Suggestion:** 

# Instead of this vulnerable code:
    query = f"UPDATE users SET password='{new_password}' WHERE id={user_id}"

# Use this secure approach:
Use placeholders (?) and pass the values as a tuple to execute():

**Priority:** Critical"""

    conn.execute(query)
    conn.commit()
    
def hash_password(password):
    return hashlib.md5(password.encode()).hexdigest() #md5 is broken and insecure. Use stronger hashing

        """**🔴 SECURITY: Outdated Hashing**
        
**Line 85:** md5 algorithm is broken and insecure
**Impact:** malicious actors could gain access to sensitive data
**Suggestion:** 

# Instead of this vulnerable code:
    return hashlib.md5(password.encode()).hexdigest()

# Use this secure approach:
Use placeholders (?) and pass the values as a tuple to execute():

**Priority:** Critical"""

def admin_check(user_id): 
    if user_id == 1 or user_id == "admin": #Easy privilege escalation
        return True
    return False

        """**🔴 SECURITY: Hard coded special values**
**Line 101:** hard coded special values allow for easy privilege escalation

**Impact:** malicious actors could gain access to sensitive data
**Suggestion:** 

# Instead of this vulnerable code:
    return hashlib.md5(password.encode()).hexdigest()
    
# Use this secure approach:
Use placeholders (?) and pass the values as a tuple to execute():

**Priority:** Critical"""

        """**🔴 SECURITY: Database connection was never closed**
**Line 118:** Database hasn't been officially closed

**Impact:** could cause memory leaks or locked DB files
**Suggestion:** 
    
# Use this secure approach:
always close DB connection (use with... connect(..) as con:)



---

## Hints

- Look for hardcoded secrets and credentials
- Check for SQL injection risks in string-formatted queries
- Watch for logging of sensitive data
- Ensure passwords are hashed with modern algorithms
- Validate inputs and handle errors
- Avoid insecure external API usage without checking responses
- Beware of hidden backdoors and insecure defaults

---

## Team Discussion (5 minutes)

**Share with your breakout room:**
1. Which issues did you find?
2. Which ones did you miss?
3. How would you prioritize fixing them?
4. What was challenging about writing professional review comments?

**Discussion Questions:**
- What makes a code review comment helpful vs. just critical?
- How do you balance being thorough with being constructive?
- What would you want to see in a review of your own code?

---

---

## Real-World Application

These are the exact types of issues you'll encounter in professional code reviews:
- **Hardcoded secrets** appear in ~15% of repositories
- **SQL injection** remains a top security vulnerability
- **Weak password hashing** affects millions of users
- **Missing input validation** leads to data breaches

The review skills you practice here directly apply to protecting your team's production systems.