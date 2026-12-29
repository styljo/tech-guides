# Practical Guide to Software Licenses

**Last Reviewed:** 2026-12-29

A plain-English reference to what software licenses actually do, how the major ones compare, and how to pick the right one for your GitHub repositories.

> [!NOTE]
> This is a practical guide for developers, not formal legal advice. For high-stakes commercial or enterprise situations, consult an IP attorney.

---

## 1. What a License Actually Does (and Doesn't Do)

- **Not about security or privacy:** A license does **not** protect a repository from unauthorized access or attacks — GitHub's **Private** visibility, branch rules, and token scopes handle security.
- **About copyright permissions:** By default, the moment you write code, copyright law gives you **exclusive rights** to it. Without a license, nobody else is legally allowed to copy, modify, or distribute your code — _even if the repository is public on GitHub_.
- **A license is your rulebook:** Adding a `LICENSE` file tells other people exactly what they are allowed to do with your code and what conditions they must follow in return.

---

## 2. The License Spectrum

Software licenses sit on a spectrum from **most restrictive** (fewest rights given to others) to **most permissive** (fewest strings attached):

```mermaid
flowchart LR
    A["No License<br/>(All Rights Reserved)"] --> B["Strong Copyleft<br/>(AGPLv3, GPLv3)"]
    B --> C["Weak Copyleft<br/>(MPL 2.0, LGPL)"]
    C --> D["Permissive<br/>(Apache 2.0, BSD, MIT)"]
    D --> E["Public Domain<br/>(Unlicense, CC0)"]
```

---

## 3. Side-by-Side Comparison

| License             | Category         | Commercial Use |   Can Be Closed-Source?   |   Must Share Changes?    | Explicit Patent Clause? | Typical Use Case                                    |
| :------------------ | :--------------- | :------------: | :-----------------------: | :----------------------: | :---------------------: | :-------------------------------------------------- |
| **No License**      | Proprietary      |       No       |            N/A            |           N/A            |           No            | Private apps, internal tools, commercial code       |
| **MIT**             | Permissive       |      Yes       |            Yes            |            No            |           No            | Personal projects, libraries, CLI tools, sandboxes  |
| **BSD 3-Clause**    | Permissive       |      Yes       |            Yes            |            No            |           No            | Like MIT, plus bars using your name for endorsement |
| **Apache 2.0**      | Permissive       |      Yes       |            Yes            |  No _(must note edits)_  |         **Yes**         | Production libraries, enterprise OSS, team projects |
| **MPL 2.0**         | Weak Copyleft    |      Yes       |    Yes _(other files)_    | Modified MPL files only  |         **Yes**         | Libraries where edits to the library stay open      |
| **GNU GPLv3**       | Strong Copyleft  |      Yes       | **No** _(if distributed)_ |   Entire combined app    |         **Yes**         | End-user apps/tools that must stay open-source      |
| **GNU AGPLv3**      | Network Copyleft |      Yes       |  **No** _(even as SaaS)_  | Entire app incl. servers |         **Yes**         | Open-source web apps, databases, SaaS tools         |
| **Unlicense / CC0** | Public Domain    |      Yes       |            Yes            |            No            |           No            | Snippets, templates, data, zero-attribution tools   |

---

## 4. Deep Dive into Each License

### No License (All Rights Reserved)

- **What it means:** You keep 100% of copyright. Others can view public code on GitHub (per GitHub's Terms of Service), but they cannot legally copy, modify, or use it in their own projects.
- **Best for:** Private repositories, closed-source commercial software, or repos you aren't ready to let others reuse yet.

### MIT License

- **What it means:** Short (~170 words) and ultra-permissive. Anyone can use, copy, modify, merge, publish, distribute, sublicense, or sell copies of your code — including inside closed-source commercial products.
- **Only conditions:** Keep your copyright notice and the MIT license text in copies; your code is provided "as is" with no warranty or liability.
- **Best for:** Almost any personal project, library, script, or sandbox where you want maximum simplicity and adoption.

### BSD 2-Clause & 3-Clause

- **What it means:** Very similar to MIT.
- **Extra rule in BSD 3-Clause:** Adds a **non-endorsement clause** — others cannot use your name or organization's name to endorse or promote products derived from your code without permission.
- **Best for:** Academic, systems, or developer tools where you want MIT-style simplicity plus name protection.

### Apache License 2.0

- **What it means:** Permissive like MIT (companies can still embed it in closed-source products), but written with much more thorough legal language.
- **Key extras over MIT:**
  - **Explicit Patent Grant:** Contributors automatically grant users a license to any patents covering the code they contributed.
  - **Patent Retaliation:** If someone sues over patents in the project, their patent license to use the project automatically terminates.
  - **State Changes & Notice:** Anyone redistributing modified files must note that they changed them and preserve any `NOTICE` file.
  - **No Trademark Rights:** Explicitly clarifies that the license doesn't grant rights to your brand/trademarks.
- **Best for:** Serious open-source libraries, frameworks, and projects accepting outside or corporate contributions (e.g., Kubernetes, Android, TensorFlow).

### Weak Copyleft (MPL 2.0 / LGPLv3)

- **What it means:** A middle ground between permissive and strong copyleft.
- **How it works:** Companies can include your library inside a proprietary closed-source app **without** open-sourcing their whole app — **but** if they modify _your_ library's files, they must share the changes to those files back under the same license.
- **Best for:** Shared libraries and SDKs where you want broad adoption (including by commercial apps) while ensuring improvements to the library itself stay open.

### GNU GPLv3 (Strong Copyleft)

- **What it means:** Often called "share-alike" or "viral." Anyone can use, study, modify, and even sell software containing GPLv3 code — **provided** that whenever they distribute it to users, they also provide the complete source code of the combined program under GPLv3.
- **Includes patent protection:** Like Apache 2.0, GPLv3 has an explicit patent grant and anti-tivoization provisions (users must be able to run modified versions).
- **Best for:** Standalone applications, Linux tools, or projects where you want to guarantee that nobody can take your work, add features, and lock it up as proprietary software.

### GNU AGPLv3 (Network Copyleft)

- **What it means:** Identical to GPLv3, except it closes the **"SaaS loophole."** Under standard GPLv3, a cloud company can modify your code and run it on their own servers as a web service without ever "distributing" binaries to users — so they don't have to share their changes. Under **AGPLv3**, offering the modified software over a network counts as distribution, so they must publish their source code too.
- **Best for:** Server software, web apps, and databases where you want to prevent cloud vendors from wrapping your project into a closed hosted service.

### The Unlicense / CC0 (Public Domain)

- **What it means:** You waive your copyright to the fullest extent allowed by law. Anyone can do anything with the code without even crediting you.
- **Note:** Because some jurisdictions (especially in parts of Europe) don't fully allow waiving copyright, **MIT** is often safer and clearer than pure public-domain dedications.

---

## 5. Key Concepts in Plain English

- **Permissive vs. Copyleft:**
  - _Permissive_ (MIT, Apache, BSD) = maximizes **adoption** (companies love it because it's easy to integrate).
  - _Copyleft_ (GPL, AGPL) = maximizes **user freedom / reciprocity** (anyone who builds on your work and shares it must share under the same open terms).
- **Patent Grant vs. Patent Retaliation:**
  - _Grant:_ Contributors promise not to bait-and-switch users with software patents hidden inside their contributions.
  - _Retaliation:_ If a user initiates a patent lawsuit claiming the project infringes their patent, they immediately lose their patent license to use the project.
- **"As-Is" / No Warranty:**
  - Nearly all open-source licenses state that the software comes with **no warranty** and that you aren't legally liable if it crashes someone's server or deletes their files.
- **Can you change your license later?**
  - **If you are the sole author:** Yes — you own 100% of the copyright, so you can re-license future versions anytime (e.g., going from No License → MIT, or MIT → Apache 2.0). _Note:_ You cannot retroactively revoke an open-source license on older commits people already downloaded under that license.
  - **If outside contributors submitted code:** You'd need permission from every copyright-holding contributor (unless you used a Contributor License Agreement / CLA).

---

## 6. Quick Decision Flowchart

```mermaid
flowchart TD
    Start["Choosing a License"] --> Q1{"Do you want others to be<br/>allowed to reuse the code?"}
    Q1 -- "No (keep it private/proprietary)" --> NoLic["No License<br/>(All Rights Reserved)"]
    Q1 -- "Yes (open source)" --> Q2{"Must derivative works<br/>stay open source too?"}
    Q2 -- "Yes, even if run as a cloud/SaaS service" --> AGPL["GNU AGPLv3"]
    Q2 -- "Yes, when distributed" --> Q3{"Whole app, or only<br/>modified library files?"}
    Q3 -- "Whole app" --> GPL["GNU GPLv3"]
    Q3 -- "Only modified files" --> MPL["MPL 2.0"]
    Q2 -- "No (closed-source reuse is fine)" --> Q4{"Want explicit patent<br/>protection & formal rules?"}
    Q4 -- "Yes" --> Apache["Apache 2.0"]
    Q4 -- "Keep it short & simple" --> MIT["MIT License"]
```

### Rule of Thumb

- **Personal projects, prototypes, sandboxes, small libs:** **MIT**
- **Larger public libraries or team/enterprise tools:** **Apache 2.0**
- **Apps you want to guarantee stay open-source:** **GPLv3** _(or **AGPLv3** for web/server apps)_
- **Private/proprietary code you don't want reused:** **No License**

### Interactive License Picker

- **[Choose a License](https://choosealicense.com/)** *(maintained by GitHub)* — Interactive license selector with plain-English permissions/conditions/limitations breakdowns and ready-to-copy `LICENSE` templates.
