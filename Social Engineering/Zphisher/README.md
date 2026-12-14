# Zphisher

**Category:** Social Engineering / Phishing  
**Platform:** Kali Linux  
**Environment:** Oracle VirtualBox  
**GitHub:** [https://github.com/htr-tech/zphisher](https://github.com/htr-tech/zphisher)  
**Lab:** Kali Linux Virtual Machine

## 1. What Problem It Solves

Zphisher demonstrates how attackers may misuse social engineering techniques to trick users into entering sensitive login information through deceptive webpages.

It helps understand:

- Phishing webpage techniques.
- Fake login page impersonation.
- Credential phishing risks.
- Social engineering attacks.
- User awareness and prevention.

## 2. How It Works (In My Own Words)

- Provides webpage templates that demonstrate fake login page designs.
- Demonstrates how attackers impersonate legitimate websites.
- Shows how deceptive webpages can influence users to disclose sensitive information.
- Helps understand credential phishing techniques.
- Demonstrates the importance of website verification and user awareness.

The technique primarily relies on social engineering and user interaction rather than necessarily exploiting a software vulnerability.

## 3. How I Used It (Step by Step)

**Step 1: Open Kali Linux terminal**

Opened the terminal in Kali Linux.

**Step 2: Clone the GitHub repository**

```bash
git clone https://github.com/htr-tech/zphisher.git
```

**Step 3: Enter the project directory**

```bash
cd zphisher
```

**Step 4: List the project files**

```bash
ls
```

**Step 5: Execute the Zphisher script**

```bash
bash zphisher.sh
```

**Step 6: Inspect the main script**

```bash
less zphisher.sh
```

Press `q` to exit.

**Step 7: Review the script without executing it**

```bash
nano zphisher.sh
```

Press `Ctrl + X` to exit.

**Step 8: Record lab observations**

- Identified the main shell script.
- Explored the project files and directory structure.
- Reviewed the available phishing simulation concepts.
- Studied the security and ethical considerations.

*Note: Zphisher can be used to create credential-harvesting pages. I have limited this documentation to repository inspection and defensive learning rather than launching phishing pages or collecting credentials.*

### Screenshot 1 – Zphisher page in command prompt

![Zphisher Screenshot 1](https://raw.githubusercontent.com/sanjanak846/CyberSecurity-Tools/main/screenshots/zphisher%201.jpeg)


### Screenshot 2 – Zphisher output screen 

![Zphisher Screenshot 2](https://raw.githubusercontent.com/sanjanak846/CyberSecurity-Tools/main/screenshots/zphisher%202.jpeg)


### Screenshot 3 – Zphisher Project Inspection

![Zphisher Screenshot 3](https://raw.githubusercontent.com/sanjanak846/CyberSecurity-Tools/main/screenshots/zphisher%203.jpeg)


## 4. Example Scenario

An attacker may send an email or message containing a link disguised as a legitimate login page.

The user visits the webpage and may unknowingly enter their login information.

This demonstrates why users should verify website domains before entering sensitive information.

## 5. What Went Wrong / What I Learned

- Learned how to clone a GitHub repository in Kali Linux.
- Understood the project directory structure.
- Identified the main shell script.
- Learned about fake login page techniques.
- Understood the risks associated with credential phishing.
- Learned the importance of verifying website URLs.

## 6. Limitations and Alternatives

**Limitations:**

- Phishing depends heavily on user interaction.
- Suspicious domains can be identified by careful users.
- Browser security features may block phishing pages.
- Multi-factor authentication provides additional protection.
- Security awareness training helps reduce phishing risks.

**Defensive alternatives:**

- Phishing awareness training.
- Email security gateways.
- Browser anti-phishing protection.
- Multi-factor authentication.
- Security monitoring and incident response.

## 7. Defensive Takeaways

- Always verify website URLs before logging in.
- Never enter credentials on suspicious websites.
- Enable multi-factor authentication.
- Use password managers.
- Report suspicious emails and links.
- Monitor unusual login attempts.
- Educate users about social engineering techniques.

## 8. Interview Q&A

**Q1. What is Zphisher?**

A: Zphisher is a phishing simulation tool that demonstrates how fake login pages can be used in social engineering attacks.

**Q2. What is credential phishing?**

A: Credential phishing is an attack in which an attacker attempts to trick users into revealing sensitive login information.

**Q3. What is social engineering?**

A: Social engineering is the manipulation of people into revealing confidential information or performing unsafe actions.

**Q4. How can a SOC analyst detect phishing attacks?**

A: By analyzing suspicious URLs, investigating phishing emails, monitoring unusual login attempts and identifying compromised accounts.

**Q5. How can phishing attacks be prevented?**

A: By verifying website domains, enabling MFA, using email security filters and providing security awareness training.

## 9. References

- GitHub: [https://github.com/htr-tech/zphisher](https://github.com/htr-tech/zphisher)
- OWASP: [https://owasp.org/](https://owasp.org/)
- CISA: [https://www.cisa.gov/](https://www.cisa.gov/)

---

**Key Learning:** Understood the fundamentals of credential phishing, fake login pages, social engineering techniques and defensive measures.

**Disclaimer:** All activities are restricted to authorized educational cybersecurity labs.
