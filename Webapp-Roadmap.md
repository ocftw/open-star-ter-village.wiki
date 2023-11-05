# Webapp

**Assistance Needed - Heroku billed for the server, which is not suitable for the open-source project. We are searching for an alternative platform to host the webapp.**

## First Release

<details>
<summary>

### Host Open Star Ter Village

</summary>

- [x] Serve the client build
- [x] Refactor the build folder under webapp/build
  - [x] Copy the client build
  - [x] Copy the server build and host both client pages and API requests
- [x] Deploy to Heroku
- [x] Users can see the "click-to-deploy" button on the readme file when they land on the project
  - [x] Users can see the "click-to-deploy" button on the readme file with comprehensive information about the webapp project
  - [x] As a developer, I would like to understand how Heroku works with the Open Star Ter Village webapp project

#### Implementation

- [x] Heroku single application deployment

#### End A Game

- [ ] Assume the first player is Game Master who can end the current game _[In Progress]_
- [x] Replace Local game with Server game

</details>

<details>
<summary>

### Basic Game Logics

</summary>

- [x] Victory points
- [x] Action points
- [x] Actions can be executed only once (mirrored actions can bypass it)
- [ ] Players who closed projects may score extra victory points
- [ ] Migrate the settle phase into the action stage. Projects are immediately closed when they reach the requirements. Then Remove Settle phase.
- [ ] Activate and deactivate Event cards
- [ ] End the game

#### Action Stage

- [x] Play Project cards
  - [x] Basic play function
  - [x] Fill in jobs
  - [x] Play Job cards with Project cards (validate, check eligibility included)
  - [x] Reduce player action points (validate, check eligibility included)
  - [x] Reduce player worker tokens (validate, check eligibility included)
  - [ ] Players who play project cards may score victory points
- [x] Play Job cards
  - [x] Basic play function
  - [x] Play Job cards on an Active project (includes validation and eligibility check)
  - [x] Deduct player action points (includes validation and eligibility check)
  - [x] Deduct player worker tokens (includes validation and eligibility check)
  - [ ] Recruit two people at once (in the basic rule)
- [x] Contribute owned projects
  - [x] Basic play function
  - [ ] Contribute Owned projects value adjustment
- [x] Contribute joined projects
  - [x] Basic play function
  - [ ] Contribute Joined projects value adjustment
- [x] Remove and refill job cards
- [ ] Mirror

Move interfaces:

```ts
function createProject(
  G: G,
  ctx: ctx,
  projectCardIndex: number,
  jobCardIndex: number,
): void;

function recruit(
  G: G,
  ctx: ctx,
  jobCardIndex: number,
  activeProjectIndex: number,
): void;

function contributeOwnedProjects(
  G: G,
  ctx: ctx,
  contributions: {
    activeProjectIndex: number;
    jobName: JobName;
    value: number;
  }[],
): void;

function contributeOtherProjects(
  G: G,
  ctx: ctx,
  contributions: {
    activeProjectIndex: number;
    jobName: JobName;
    value: number;
  }[],
): void;

function refillJobremoveAndRefillJobs(
  G: G,
  ctx: ctx,
  jobCardIndices: number[],
): void;

function mirror(G: G, ctx: ctx, actionName: string, ...params: any[]): void;
```

#### Settle Stage

> TODO: migrate into action stage. Projects closed immediately when fulfilled the requirements

- [x] Close projects

#### Discard Stage

- [ ] Discard project cards

Move interfaces:

```ts
function discardProjectCards(G: G, ctx: ctx, projectIndices: number[]): void;
```

#### Refill Stage

- [x] Refill and End
  - [x] Refill project cards
  - [x] Refill action points

Move interface:

```ts
// inner function
function refillProject(): void {}

// exposed function
function refillAndEnd(G: G, ctx: ctx): void;
```

#### Unit Tests

- [ ] Find proper game flows and integration tests between different game states _[In Progress]_
  - [ ] Survey boardgame.io unit tests use cases
  - [ ] Find solutions and proposals

#### User Interface / User Experience

![Wireframe](./wireframe.png)

- [x] Design UI flow from scratch
  - References as follows
  - [Stone Age](https://boardgamearena.com/gamepanel?game=stoneage)
  - [Pandemic](https://boardgamearena.com/gamepanel?game=pandemic)
  - [Agricola](https://boardgamearena.com/gamepanel?game=agricola)
- [x] Decide Styling tools

  Note: The principle component guideline is to fully decouple the styling component from layout components.
  e.g., ProjectCard (layout logic) depends on Card (Component with styles)

  - Tailwind: We would love to try new things (Fancier :rocket:)
  - Styled component: We would love to try new things (Classic :tada:)
  - SASS: Old school
  - ~~Material UI~~
  - ~~Boostrap~~

  Highly customized is our two project directions, so Material UI and Bootstrap are not fit in our roadmap

- [x] Design client folder structure

  1. Feature + Style

  - src/
    - features/
      - ResourceCard/
        - ?styled.jsx
      - ProjectCard
      - EventCard
    - styled/
      - CardVertical
      - CardHorizontal
      - ?ResourceCard.styled.jsx

  2. Feature

  - src/
    - features/
      - ResourceCard/
        - ResourceCard.jsx
        - ResourceCard.styled.jsx
      - ProjectCard/
        - ProjectCard.jsx
        - ProjectCard.styled.jsx
      - EventCard/

  Folders should be structured by features (scenario 2), but it is viable to have common styled components such as Button, Tab, or Input collected in the common folder (styled folder in scenario 1).

- [x] Header
- [x] Table
  - [x] Table Layout
  - [x] Project Card (read)
- [ ] Play Project cards _[In Progress]_
- [ ] Play Job cards
- [ ] Contribute to the projects

</details>

<details>
<summary>

### Apply New Rules

</summary>

- [x] Decouple Job and Force cards in Player Hand
- [x] Split Job and Force cards deck

```ts
// inner function
function refillProject(): void {}
function refillJob(): void {}


function refillForce(): void {}
```

#### Move Job cards from Player Hand to Table

- [ ] Refactor project cards
- [ ] Add victory points
- [ ] Refactor worker tokens on project cards
- [ ] Remove goal cards
- [ ] Remove force cards from the main game

</details>

<details>
<summary>

### Advanced Game Logics

</summary>

- [ ] Apply Basic Rule and Advanced Rule
- [ ] Build Open Star Tree

#### Action Stage

- [ ] Growth Open Star Tree

</details>

<details>
<summary>

### Expansions

</summary>

#### Core Logic

- [ ] Build Force cards

#### Action Stage

- [ ] Play Force cards

#### Discard Stage

- [ ] Discard force cards

#### Refill Stage

- [x] Refill force cards

```ts
function discardForceCards(G: G, ctx: ctx, forceIndices: number[]): void;
// inner function
function refillForce(): void {}
```

</details>

## Tech Improvement

### Dependency Upgrade

1. Upgrade React 18 + Chakra UI 2

### Merge Homepage Branch to Main Branch

Unify the tech stack