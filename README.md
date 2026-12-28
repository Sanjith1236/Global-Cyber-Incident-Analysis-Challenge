# Global Cyber Incident Analysis Challenge

I started this as a challenge to analyse one random cyber incident a day. I've since kept it going as a longer project, so I can look into more incidents beyond the original challenge.

For each one, I try to work out what happened, which weaknesses may have been involved, how the organisation responded, and how a SOC team might detect and investigate something similar.

## Incident reports

| No. | Incident | Focus | Report |
|---|---|---|---|
| 01 | Camden Council, United Kingdom | Online account security incident and possible personal data exposure | [Read](incidents/Day-01-Camden-Council.md) |
| 02 | Electrolux Australia | Malicious third-party script and possible payment data exposure | [Read](incidents/Day-02-Electrolux-Australia.md) |

The full list is in the [incident reports index](incidents/README.md).

## What each report covers

- What happened and who was affected
- A timeline of public updates
- The systems and technologies involved
- Security controls and any publicly documented weaknesses
- How it was detected and handled
- What is confirmed, what is only claimed and what is unknown
- How a SOC might investigate it, including logs and detection ideas
- What could be improved
- Sources

## Ground rules

I rely on official statements, reputable news and credible technical research, and I cite them.

A suspected attack method stays "suspected" until it's confirmed. Exposed data isn't assumed to be stolen. If something isn't public, I mark it as unknown. Any simulated logs or SOC scenarios are clearly labelled, and I update reports when new evidence appears.

## Repository structure

```text
Global-Cyber-Incident-Analysis-Challenge/
├── README.md
├── incidents/
│   ├── README.md
│   ├── Day-01-Camden-Council.md
│   └── Day-02-Electrolux-Australia.md
└── resources/
    └── References.md
```

## Disclaimer

This is a learning project based only on public information. It is not a forensic investigation, I have no access to any organisation's internal systems or logs, and the interpretations and recommendations are my own.
