# Muhammad Ahsan
### Lead Software Engineer · LTI 1.3 Specialist · LMS Architect

> *Building the infrastructure that connects learning tools to the platforms that serve millions of students.*

I specialize in **LTI 1.3 / LTI Advantage** — the security and integration layer that makes modern edtech work. I've architected and shipped LTI integrations at university scale, working across Canvas, Moodle, Blackboard, and D2L.

---

## 🎓 LTI 1.3 Open Source Work

Everything I've learned about LTI 1.3 the hard way — documented so you don't have to.

| Repo | What it solves |
|------|---------------|
| [**awesome-lti13**](https://github.com/muhammadahsan-tech/awesome-lti13) | The definitive curated list of LTI 1.3 specs, tools, libraries, and resources across all major LMS platforms |
| [**lti13-canvas-integration-guide**](https://github.com/muhammadahsan-tech/lti13-canvas-integration-guide) | Step-by-step Canvas LTI 1.3 integration — from tool registration to deep linking |
| [**lti13-multilms-tool**](https://github.com/muhammadahsan-tech/lti13-multilms-tool) | A working LTI 1.3 tool that launches correctly in Canvas, Moodle, Blackboard, and D2L |
| [**lti13-jwt-debugger**](https://github.com/muhammadahsan-tech/lti13-jwt-debugger) | Browser-based debugger for LTI 1.3 JWT tokens and OIDC launch flows |

---

## 🔐 What I Work On

```
LTI 1.3 / LTI Advantage    ████████████████████  Expert
OIDC + JWT Security         ████████████████░░░░  Advanced  
Canvas LMS Integration      ████████████████████  Expert
Moodle / Blackboard / D2L   ██████████████░░░░░░  Advanced
Node.js / TypeScript        ████████████████░░░░  Advanced
LMS Architecture            ████████████████████  Expert
```

---

## 🧠 LTI 1.3 Quick Reference

Stuff I look up constantly — maybe you do too.

**The launch flow in one line:**
```
Browser → OIDC Login → Platform JWT → Tool validates → Deep Link / Resource Link
```

**The 3 services that matter:**
- `AGS` — Assignment & Grades Service (push grades back to LMS)
- `NRPS` — Names & Roles Provisioning (get roster)
- `DL` — Deep Linking (let instructors pick content)

**The JWT claims you actually use:**
```json
{
  "https://purl.imsglobal.org/spec/lti/claim/roles": [...],
  "https://purl.imsglobal.org/spec/lti/claim/context": {...},
  "https://purl.imsglobal.org/spec/lti/claim/custom": {...}
}
```

---

## 📍 Background

- 🏛️ Building LMS integrations at **university scale** in Chicago, IL
- 🔧 10+ years shipping production software across edtech, media, and SaaS
- 📚 Contributor to edtech tooling and open source LTI resources
- 🌐 Also building at [foodvlove.com](https://foodvlove.com)

---

## 📬 Working on an LTI integration?

Hit me up — I'm always happy to talk through LTI 1.3 architecture problems.

**dev.muhammadahsan@outlook.com**

---

<sub>*If my LTI repos saved you time, a ⭐ helps others find them.*</sub>
