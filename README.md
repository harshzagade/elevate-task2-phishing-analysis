# Task 2: Analyze a Phishing Email Sample

**Intern:** Harsh Zagade
**Internship:** Cyber Security Intern, Elevate Labs

## Objective

Take a real phishing email sample, check the sender and headers, and list
all phishing indicators found in it.

## Tools Used

- Gmail (Show original option for raw headers)
- MxToolbox Email Header Analyzer (free online tool)

## The Sample

I picked a real email from my Gmail spam folder.

- Subject: "Tool01, I noticed your profile"
- From: "info-whatschat.com" <service@crm.info-whatschat.com>
- Received: 11 Dec 2026
- Gmail had already put it in spam.

The email says a person named "Ise14" saw my profile on "WhatsChat" and
wants to message me. It has a profile picture link and a "Reply now"
button. I did not click any link.

![Phishing email sample](screenshots/phishing-email.png)

## Phishing Indicators Found

| Indicator | What I Found | Why It Is Suspicious |
|-----------|--------------|----------------------|
| Look-alike brand | Sender domain is info-whatschat.com, brand name "WhatsChat" | It copies WhatsApp name to gain trust. Real WhatsApp mail comes from whatsapp.com / Meta, not this domain. |
| Generic greeting | "Hey Tool01" | Not my name. Mass-sent mail uses username or generic greeting. |
| Social engineering lure | Romantic message, "Kisses, Ise14", profile picture link | Made to make me curious and click fast without thinking. |
| Bait link | "Profile picture of Ise14" and "Reply now" go to email.info-whatschat.com with tracking code | Link does not go to any real WhatsApp site. Tracking code shows my click will be recorded. |
| Reply-To mismatch | From is service@, Reply-To is no-reply-140kmvzh@, Return-Path is bounce-mail-140kmvzh@ | Three different addresses. No real person to reply to. Classic bulk mail setup. |
| Bulk mail signs | List-Unsubscribe, Feedback-ID, tracking pixel, hidden preheader text | Sent by a CRM bulk mail tool to many people, not a personal message. |
| Sending server | springfield.ga.cq-mail.net, IP 156.67.37.90 | A bulk mail service server. MxToolbox also shows this IP with a blacklist mark. |
| Footer identity | Imprint says Intercon Media GmbH, Vienna, Austria | A chat/dating site company. Nothing to do with Meta or WhatsApp. |
| Already flagged | Gmail put it in spam | Similar messages were identified as spam before. |

## Header Analysis

I copied the full headers from Gmail "Show original" and analyzed them on
MxToolbox Email Header Analyzer. Full headers are in
[email-headers.txt](email-headers.txt) (my email masked).

![MxToolbox summary](screenshots/mxtoolbox-summary.png)

![MxToolbox hops and records](screenshots/mxtoolbox-hops.png)

Results:

- **SPF: pass.** IP 156.67.37.90 is allowed to send for
  crm.info-whatschat.com.
- **DKIM: pass.** Mail is signed by crm.info-whatschat.com.
- **DMARC: pass.** Policy is quarantine, and it is aligned.

This was the most important learning for me. All three checks pass, but
that only proves the mail really came from info-whatschat.com. It does
not prove it is WhatsApp. The sender registered a look-alike domain and
set up correct SPF, DKIM and DMARC on it. So authentication passes while
the brand is fake. This is brand impersonation, not header spoofing. The
headers are consistent, the domain itself is the fraud.

## Conclusion

This email is phishing/spam by brand impersonation. "WhatsChat" copies
WhatsApp's name, the greeting is generic, the message is a romantic lure,
all links go to the fake domain with tracking, and the real sender is a
bulk mail server of an Austrian chat site company. Correct action: do not
click, do not reply, report as phishing and delete.

## Interview Questions

1. **What is phishing?**
   Phishing is a fake email which looks like it came from a trusted
   company. Actually attacker sends it. Goal is to make you click a link
   or give your password, OTP or money.

2. **How to identify a phishing email?**
   Check sender address properly, letter by letter. Many times domain is
   look-alike, like in my sample WhatsChat instead of WhatsApp. Generic
   greeting like "Hey Tool01" instead of my name. Urgent language,
   spelling mistakes, link going to different site. If email asks password
   or OTP, it is phishing for sure.

3. **What is email spoofing?**
   Email spoofing means faking the sender address. Mail looks like it came
   from bank but actually attacker sent it. From name and address can be
   forged easily. SPF, DKIM, DMARC checks help to catch this because they
   verify the real sending server.

4. **Why are phishing emails dangerous?**
   One click is enough. Credentials can be stolen, malware can install,
   money fraud can happen. Most big company attacks start with phishing
   only, because it attacks the person, not the computer. Technical
   security cannot stop it if user trusts the mail.

5. **How can you verify the sender's authenticity?**
   Open full headers and check From, Reply-To and Return-Path, all should
   belong to real company domain. Check SPF, DKIM, DMARC result. Check
   sending server IP. If still doubt, contact company from official
   website or app, never from link given in email.

6. **What tools can analyze email headers?**
   MxToolbox Email Header Analyzer and Google Admin Toolbox
   Messageheader. Both are free. They show hops, delay, sending IP and
   SPF DKIM DMARC result in simple format. I used MxToolbox in this task.
   Raw headers I took from Gmail Show original option.

7. **What actions should be taken on suspected phishing emails?**
   Don't click link, don't open attachment, don't reply. Report as
   phishing in Gmail. Then delete it. If by mistake clicked and gave
   details, change password immediately and turn on 2FA.

8. **How do attackers use social engineering in phishing?**
   Social engineering means hacking the person, not the system. Attackers
   use urgency, fear, greed like fake prize, or romance lure. In my
   sample, fake profile message was used so that I click the link. They
   make you act fast without thinking.
