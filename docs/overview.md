# Project Overview (plain-language guide)

This project is a small **to-do list service** used to practise how real companies build, check,
and run software safely. This page explains what exists so far, without technical background.

## The big picture

```mermaid
flowchart TD
    subgraph P["1. The product: a to-do list service"]
        U["User or app<br/>'add a task', 'show my tasks'"] --> A["Task Manager<br/>(our Java program)"]
        A --> D[("Database<br/>the notebook that remembers tasks<br/>MySQL = real, H2 = practice")]
        A --> H["Health check<br/>'am I alive?'"]
    end

    subgraph G["2. GitHub: the shared filing cabinet"]
        M["main = the official, approved version"]
    end

    subgraph R["3. The rules for changing things"]
        B["Make a copy<br/>(a branch)"] --> E["Make your change<br/>on the copy"]
        E --> PR["Ask for a review<br/>(pull request)"]
        PR --> OK{"Reviewed and<br/>all checks green?"}
        OK -- "No" --> E
        OK -- "Yes" --> MG["Merge into the official version<br/>(one tidy history entry)"]
    end

    subgraph C["4. The automatic inspection line (CI)"]
        C1["Build and test<br/>'does it still work?'"]
        C2["Code safety scan (CodeQL)<br/>'did we write anything risky?'"]
        C3["Ingredients check<br/>'are new libraries safe?'"]
        C4["Trivy scan<br/>'known flaws or leaked passwords?'"]
    end

    subgraph S["5. Keeping secrets safe"]
        S1["Passwords are never written in the files.<br/>They are handed over separately<br/>when the program starts."]
    end

    P -- "files are stored in" --> G
    G -- "changes only arrive through" --> R
    PR -- "automatically starts" --> C
    C -- "results decide" --> OK
    S -. "protects" .-> P
    MG --> M
```

## What each part means

| Part | Everyday meaning | Why a company cares |
|---|---|---|
| To-do service | A small program to add, view, change and delete tasks | It is the product we practise on |
| Database | The notebook that keeps tasks after a restart | Without it, everything is forgotten |
| GitHub | A shared filing cabinet with a full history | Anyone can see what changed, and mistakes can be undone |
| Branch and review | Draft changes on a copy and have them checked first | One person's mistake cannot reach customers |
| Branch protection | A lock on the official version | The rules cannot be skipped, even in a hurry |
| Automatic checks (CI) | A robot that tests and inspects every change | Problems are found in minutes, not by customers |
| Secret handling | Passwords kept in a safe, not written in the files | A leaked password can lead to a breach |

## The automatic checks in detail

| Check | Question it answers | What happens on failure |
|---|---|---|
| Build and test | Does the program still build and do its 5 tests pass? | The change cannot be merged |
| CodeQL | Did we write code with a known security weakness? | The change cannot be merged |
| Dependency review | Does a new library we added have a serious known flaw? | The change cannot be merged |
| Trivy | Do the files contain serious known flaws or leaked secrets? | The change cannot be merged |

## Where we are

```mermaid
flowchart LR
    A["App built"] --> B["GitHub rules"] --> C["Automatic checks"]
    C --> D["Package it<br/>(Docker)"] --> E["Run it at scale<br/>(Kubernetes)"] --> F["Build the servers<br/>(AWS, Terraform)"] --> G["Watch it<br/>(Prometheus, Grafana, Loki)"]

    classDef done fill:#d4edda,stroke:#28a745,color:#000;
    classDef todo fill:#f1f1f1,stroke:#999,color:#000;
    class A,B,C done;
    class D,E,F,G todo;
```

Green = done. Grey = coming next.

## Notes
- The automatic checks are written, but are only confirmed working once they have run green on GitHub.
- Packaging (Docker) and everything after it does not exist yet.
