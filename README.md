# cybersecurity-website-analysis

# Phishing Email Investigation

## PART 1

**Claimed sender:** `Alerta_-_Vivo_Fatura_Pendente <sacvivo30317@live.com>`

**Organization impersonated:** Vivo

**Suspicious characteristics:**
- I don't have any Vivo account and don't use any of its services.

**Difference between the sender's display name and their actual email address:**

They look alike, but the email address looks suspicious.

---

## PART 3

**Sender's IP:** `172.234.81.68`

**Does identifying the hosting provider reveal the attacker's identity?**

Actually, no. The attacker might have hidden their identity through a VPN service.

---

## Incident Report

This short incident report aims to analyze a very likely email phishing attempt. The email supposedly comes from Vivo, a Brazilian company that offers network services.

All the information about the email was analyzed: the sender's IP address and email address, the message's design, evidence of phishing, and URL analysis.

An attempt to discover the original location of the sender's IP address was made, but nothing was found. This was the message displayed:

> "We could not scan this website!
>
> This can happen for multiple reasons:
>
> - The site could not be contacted (DNS or generic network issues).
> - The site uses insecure TLS (weak ciphers, for example).
> - The site requires HTTP authentication."

In order to effectively secure their email account, the user must strengthen their password and enable two-factor authentication.

They should also be aware of the websites they have visited and logged into using their email address. An ill-intentioned organization might sell their data to a phishing company.

The full analysis has some limitations related to the tools used and the author's limited knowledge.

Because of that, it's important to understand what a phishing attack is.

<img width="1231" height="841" alt="image" src="https://github.com/user-attachments/assets/4f4b18e3-4ad0-4144-aeda-72480ada0af4" />

