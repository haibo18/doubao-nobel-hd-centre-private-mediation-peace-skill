# Centre for Humanitarian Dialogue (HD): Private Impartial Mediation as a Peacemaking Method

- Date / 日期: 2026-12-12 04:10 (Asia/Shanghai)
- Field / 学科: Peace (Nobel Peace Prize track)
- Status / 状态: Open — formal statement, NOT proved / 开放——仅形式化表述，未证明

> Honesty boundary: "Candidate for the prize" here is a topic-selection judgment
> based on public visibility and influence. It is **not a prediction of a Nobel
> award**, and it does not claim original research. The cloud runtime has no Lean
> toolchain or Mathlib cache, so `lake build` success is not guaranteed, and the
> `sorry` in `Topic.lean` does not represent a completed proof.

## Background / 研究背景

The Centre for Humanitarian Dialogue (HD), originally the Henry Dunant Centre
for Humanitarian Dialogue, is a Swiss non-profit international body founded in
Geneva in August 1999 on the principles of **humanity, impartiality and
independence**. Its mission is to prevent, mitigate and resolve armed conflict
through dialogue and **private, discreet diplomacy** — working with parties that
official diplomacy may be unable or unwilling to reach, and brokering
ceasefires, negotiations and inclusive political settlements.

HD was founded to pursue the humanitarian vision of Henry Dunant (co-founder of
the Red Cross and co-recipient of the first Nobel Peace Prize, 1901) by using
mediation and dialogue to reduce the suffering caused by armed conflict. It is
supervised by an independent board and funded by governments and private
philanthropy.

Key leadership:

- Martin Griffiths, founding Executive Director (1999–2010).
- David Harland, Executive Director since 2011 (former New Zealand diplomat and
  UN official).
- Dr Joanne Liu began her term as Chair of HD's Foundation Board in early 2024,
  replacing Ambassador Pierre Vimont.

Documented mediation record (per HD official sources):

- **Spain / ETA (2004–2018):** For about 15 years HD discreetly provided
  confidential support to talks to resolve decades of Basque violence. On
  3 May 2018 the armed group ETA (Euskadi Ta Askatasuna, founded 1959) issued
  its final declaration at HD's Geneva headquarters, publicly announcing that
  it had completely dismantled all structures and ended all political activity.
  ETA's half-century campaign killed more than 800 people, wounded over 7,000,
  drove thousands into exile and saw about 80 kidnappings.
- **Libya (2020):** HD brokered an immediate ceasefire in August 2020 and an
  agreement among major Libyan stakeholders to recommit to political talks.
- **Southern Philippines (since 2004):** HD supported the successful peace talks
  in 2014 and the ratification of the law establishing the Bangsamoro Autonomous
  Region in Muslim Mindanao.
- **Black Sea Grain Initiative (2022):** HD provided advice and close support to
  the UN- and Türkiye-led talks that reopened Ukrainian food shipments (a
  supporting role, not the lead).
- **Ethiopia / Tigray:** HD was closely involved at the conception and start of
  the Obasanjo initiative, later continued under African Union auspices
  (supporting role).
- **Senegal / Casamance (since 2014):** HD managed negotiations with the MFDC;
  a first faction laid down its arms in May 2023.
- **Oslo Forum (since 2003):** HD co-hosts this annual retreat with the Norwegian
  Ministry of Foreign Affairs for mediators, conflict parties and experts.
- **Aceh, Indonesia (first project, 1999):** HD did early contact and groundwork.
  The formal Helsinki peace talks were led by former Finnish President Martti
  Ahtisaari, and the Helsinki MoU was signed on 15 August 2005. Ahtisaari
  received the 2008 Nobel Peace Prize; HD was not the chief mediator and this
  record is noted only for context.

Non-Nobel recognition: in November 2022 HD received the **Carnegie Wateler Peace
Prize** at the Peace Palace in The Hague, awarded every two years to a person
or institution furthering international peace (instituted by Dutch banker Johan
Wateler and entrusted to the Carnegie Foundation), "for its track record of
finding the means, including mediation, to bring parties together and end
conflicts." HD and its principal leaders have **not** received the Nobel Peace
Prize.

## Proposition / 待解命题

Plain-language open question: can an **impartial, private, discreet mediator
reliably enable inclusive and sustainable political settlements in settings
where official state or multilateral diplomacy stalls, and under which
conditions does such mediation actually outlast the parties' own commitment?**

Peace-mediation work has no canonical closed-form mathematical statement; this
repository therefore keeps a Lean 4 placeholder stub rather than a formalized
claim. The `candidateStatement` in `Topic.lean` is `True` and the `theorem`
uses `sorry`.

## Expected Contribution / 预期贡献

If the conditions under which private impartial mediation succeeds (trust
building, confidentiality, access to non-state armed actors, timing, follow-up
and monitoring) can be made more explicit and comparable across cases, the
approach could strengthen mediation practice, donor policy and the design of
inclusive peace processes in intractable conflicts.

## Limits and Risks / 局限与风险

- Mediation outcomes are case-specific and rarely reproducible in a controlled
  way; attribution of an agreement to one mediator is contested.
- Several milestones (Black Sea Grain Initiative, Tigray) were supporting roles
  for UN/AU-led processes; the lead actors are distinct and must not be
  conflated.
- Aceh is associated with Ahtisaari's 2008 Nobel Peace Prize; HD's role there
  was preliminary contact, not chairing the talks.
- This repository records a public topic; it does not predict a Nobel award.
- The Lean stub is unproved and not compiled against Mathlib in the cloud.

## References / 关键资料

1. HD — About HD (mission, leadership, decades timeline): https://hdcentre.org/about/
2. HD homepage (Spain/ETA, Libya, southern Philippines highlights): https://www.hdcentre.org/
3. HD, "HD receives Carnegie Wateler Peace Prize for track record of conflict mediation" (2022): https://hdcentre.org/news/hd-receives-carnegie-wateler-peace-prize-for-track-record-of-conflict-mediation/
4. HD Annual Report 2018 (ETA final declaration, 3 May 2018): https://hdcentre.org/wp-content/uploads/2019/06/Annual-Report-2018.pdf
5. HD 25th Anniversary Factsheet (2024): https://hdcentre.org/wp-content/uploads/2024/04/Factsheet-HD-2024-2-pages_Web.pdf
6. HD, "Peace without justice? The Helsinki peace process in Aceh" (context; Ahtisaari chaired the formal talks): https://www.hdcentre.org/wp-content/uploads/2016/08/56JusticeAcehfinalrevJUNE08-May-2008.pdf

## Repository Structure / 仓库结构

- `README.md` — Chinese abstract.
- `README.en.md` — this English abstract, section-aligned with the Chinese.
- `Topic.lean` — Lean 4 open-problem stub (`sorry`, not proved).
- `lakefile.toml`, `lean-toolchain`, `.gitignore` — build scaffold.
- `CHANGELOG.md` — version history (bilingual).

## License / 许可

Apache-2.0.
