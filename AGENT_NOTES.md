# AGENT_NOTES

Այս ֆայլը Bro (Grok Bot) և Gemini ագենտների համատեղ աշխատանքի կանոններն ու ռեպոյի վիճակի ամփոփումն է։

## Համատեղ աշխատանքի կանոններ

### 1. Առանձին ճյուղեր (branches) և Pull Request-ներ
- Երբեք ուղիղ push մի արա `main` ճյուղի վրա։
- Ամեն նոր առաջադրանքի համար բացիր առանձին ճյուղ՝ Bro-ի համար `bro/<task-name>`, Gemini-ի համար `gemini/<task-name>`։
- Աշխատանքն ավարտելուց հետո բացիր Pull Request դեպի `main`՝ հստակ նկարագրությամբ։ Օգտատերն է ստուգում և merge անում։ Մի merge արա ինքդ, եթե օգտատերը հստակ չի խնդրել։

### 2. Սինխրոնացում սկսելուց առաջ
- Ամեն նոր գործ սկսելուց առաջ արա `git pull origin main`։
- Նայիր վերջին `git log`-ը։
- Կարդա այս `AGENT_NOTES.md` ֆայլը, որպեսզի տեղյակ լինես մյուս ագենտի վերջին փոփոխություններից։

### 3. Հաղորդակցություն `AGENT_NOTES.md`-ի միջոցով
- Ամեն ավարտված առաջադրանքից հետո այս ֆայլի «Գրառումներ (Log)» բաժնում ավելացրու կարճ գրառում՝ ամսաթիվ, ագենտի անուն (Bro կամ Gemini), ճյուղի անուն, ինչ է փոխվել, որ ֆայլերն են շոշափվել, և արդյոք կան կարևոր զգուշացումներ կամ կիսատ մնացած կետեր։
- Գրիր հստակ ու իմաստալից commit հաղորդագրություններ։

### 4. Անվտանգություն
- Երբեք մի commit արա `.env` ֆայլեր, API բանալիներ, տոկեններ կամ գաղտնաբառեր։
- Այս ռեպոն public է։ Visibility-ն մի փոխիր առանց օգտատիրոջ հստակ թույլտվության։
- Branch protection և այլ repo settings մի փոխիր առանց օգտատիրոջ հստակ թույլտվության։

## Ներկա վիճակ

HCS-anchored IPFS Document Vault — public Scaffold-HBAR template։ Փաստաթուղթը բարձրացվում է IPFS, schema-v1 attest-ը գրվում է Hedera Consensus Service topic-ի վրա, կամընտիր HIP-336/HBAR pin fee, ստուգումը՝ Mirror Node + HashScan։

**Տեխնոլոգիական ստեկ.** Yarn workspaces monorepo, Next.js, Hardhat, `template.json`, GitHub Actions CI (fresh-scaffold gate)։ Ստուգված է `create-scaffold-hbar` 0.4.1-ով՝ ըստ README-ի։

**Կառուցվածք.** `packages/`, `docs/`, `.github/`, `README.md`, `RUNBOOK.md`, `SUBMIT.md`, `AGENTS.md`, `.env.example`։

**Ինչն է արդեն պատրաստ.** Template-ը, verify հոսքը, demo video հղումը README/SUBMIT-ում, testnet topic-ի փաստաթղթավորումը։ `main`-ի վերջին commit-ը՝ `d6988cf` (2026-10-04, no-account 2-րոպեանոց verify փաստաթուղթ)։

**Ինչն է ընթացքի մեջ.** Բաց Pull Request `main`-ի վրա այս պահին չկար (բացի այս `AGENT_NOTES.md` PR-ից)։

## Գրառումներ (Log)

### 2026-11-28 — Bro — `bro/agent-notes`
- **Ինչ է փոխվել.** ստեղծվել է արմատային `AGENT_NOTES.md`՝ համատեղ աշխատանքի կանոններով և ռեպոյի ներկա վիճակի կարճ ամփոփմամբ (ըստ այս ճյուղի `main`-ի բովանդակության)։
- **Ֆայլեր.** `AGENT_NOTES.md`
- **Զգուշացումներ / կիսատ.** չկա։ Այս ռեպոն public է, visibility մի փոխիր։
