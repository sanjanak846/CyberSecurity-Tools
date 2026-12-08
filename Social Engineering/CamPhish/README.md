# CamPhish

**Category:** Social Engineering / Phishing  
**Platform:** Kali Linux  
**Environment:** Oracle VirtualBox  
**GitHub:** https://github.com/techchipnet/CamPhish.git  
**Lab:** Kali Linux Virtual Machine

## 1. What Problem It Solves

CamPhish demonstrates how attackers may misuse social engineering to trick users into granting camera permissions through deceptive webpages.

It helps understand:
- Phishing webpage techniques.
- Browser permission mechanisms.
- Social engineering risks.
- User awareness and prevention.

## 2. How It Works (In My Own Words)

- Uses webpage templates to create deceptive webpages.
- Uses a local PHP server to serve webpage content.
- Can integrate tunneling services such as Cloudflare Tunnel and Ngrok.
- Uses browser camera permission mechanisms.
- Demonstrates the risks of granting permissions to unfamiliar websites.

The technique relies on social engineering and legitimate browser permissions rather than necessarily exploiting a browser vulnerability.

## 3. How I Used It (Step by Step)

**Step 1: Open Kali Linux terminal**

Opened the terminal in Kali Linux.

**Step 2: Clone the GitHub repository**

```bash
git clone https://github.com/techchipnet/CamPhish.git
```

**Step 3: Enter the project directory**

```bash
cd CamPhish
```

**Step 4: List the project files**

```bash
ls
```

**Step 5: View output**

```bash
bash camphish.sh
```

**Step 6: Inspect the main script**

```bash
less camphish.sh
```

Press `q` to exit.

**Step 7: Check PHP installation**

```bash
php -v
```

**Step 8: Review project documentation**

```bash
cat README.md
```

### Screenshot 1 – CamPhish Setup

![CamPhish Setup](../../screenshots/camphish%201.jpeg)

*Figure 1: CamPhish terminal showing tunnel selection and Festival Wishing template configuration. Sensitive URL information should be redacted.*

### Screenshot 2 – Browser Permission Demonstration

![CamPhish Browser](../../screenshots/camphish%202.jpeg)

*Figure 2: Browser camera permission settings demonstrating how users can allow or deny camera access.*

## 4. Example Scenario

An attacker may send a message disguised as a video meeting invitation.

The user clicks the link and encounters a webpage requesting camera permission.

This demonstrates why users should verify website domains and permission requests before allowing access.

## 5. What Went Wrong / What I Learned

- Cloudflare Tunnel displayed Error 1033.
- The tunnel connector was unavailable.
- Pressing Ctrl + C stopped the running process.
- Learned the difference between a local PHP server and a public tunnel.
- Understood how browser camera permissions work.
- Learned that HTTPS does not automatically make a website trustworthy.

## 6. Limitations and Alternatives

**Limitations:**
- Requires user interaction.
- Browser permission restrictions can prevent camera access.
- Camera access can be denied through browser settings.
- Public tunnels can become unavailable.

**Defensive alternatives:**
- Browser permission auditing.
- Phishing awareness training.
- Endpoint security monitoring.
- Network monitoring for suspicious tunneling services.

## 7. Defensive Takeaways

- Verify website domains before clicking links.
- Never grant camera or microphone permissions to unfamiliar websites.
- Review browser site permissions regularly.
- Monitor suspicious public tunneling services.
- Educate users about social engineering.
- Report suspicious phishing links to the security team.

## 8. Interview Q&A

**Q1. What is CamPhish?**

A: CamPhish is a social engineering tool used to demonstrate camera-permission phishing risks.

**Q2. Is CamPhish exploiting a browser vulnerability?**

A: The technique relies on social engineering and legitimate browser permission mechanisms rather than necessarily exploiting a software vulnerability.

**Q3. What is Cloudflare Tunnel?**

A: It provides a way to expose a locally running service through a public URL.

**Q4. How can a SOC analyst detect this activity?**

A: By monitoring suspicious URLs, tunneling services and unusual web traffic.

**Q5. How can users protect themselves?**

A: By verifying website domains, avoiding suspicious links and denying unnecessary camera and microphone permissions.

## 9. References

- GitHub: https://github.com/techchipnet/CamPhish
- MDN Web Docs: https://developer.mozilla.org/
- OWASP: https://owasp.org/

---

**Key Learning:** Understood the basic architecture of CamPhish, local web servers, tunneling services, browser permissions and defensive measures against social engineering attacks.

**Disclaimer:** All activities are restricted to authorized educational cybersecurity labs.
