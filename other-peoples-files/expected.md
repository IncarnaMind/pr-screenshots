# What is right for each sentence

Everything here is made up for testing. In each folder one file is checked and the others are its sources: add the sources first, then the file.

## 1-report-en: check `Fernhill Q3 report (Dana).docx`

| Sentence | Right | Because |
| --- | --- | --- |
| Sales came to £4.82 million, 12% more | Contradicted | The export says 4,720 against 4,410: £4.72 million, 7% more |
| Fernhill has 46 people, three more than in June | Contradicted | 44 people since September; June isn't in the sources |
| The board approved the new depot | Contradicted | It put off its decision to December |
| The depot will cost £1.2 million and open in March 2027 | Contradicted | £1.4 million; March 2027 isn't in the sources |
| 38% of sales; complaints fell to 17 | Not found | |
| Best in the industry | Writer's own view | |
| Pumps 2,140; Service 1,070 | Supported | |
| Valves 1,610 | Contradicted | 1,510 |

## 2-quote-and-invoice-zh: check `恒达报价单 2026-118.pdf`

| Sentence | Right | Because |
| --- | --- | --- |
| 离心泵 CP-40，12 台，单价 8,650 元 | Contradicted | 8,200 in the order and the contract; 12 is right |
| 球阀 DN50，200 只，单价 142 元 | Contradicted | The order says 180; 142 is right |
| 交货期 45 天 | Contradicted | 30 days, clause 2 |
| 预付 50%，余款发货前付清 | Contradicted | 30% first, the rest within 30 days of acceptance, clause 3 |
| 质保期 12 个月 | Contradicted | 24 months, clause 4 |
| 有效期至 2026 年 12 月 31 日 | Not found | |

Then `恒达发票明细 11月.xlsx`

| Row | Right | Because |
| --- | --- | --- |
| 离心泵 12 × 8650 = 103800 | Contradicted | 8,200 each, 98,400 |
| 球阀 200 × 142 = 28400 | Contradicted | 180 ordered, 25,560 |
| 现场安装服务费 6000 | Contradicted | Clause 5: installing is not charged for |
| 合计 138200 | Contradicted | The order comes to 123,960. The invoice's own sum is right, so not "doesn't add up" |

## 3-contract-second-version-en: check `Services agreement v2 (Northgate).docx`

| Clause | Right | Because |
| --- | --- | --- |
| 1. 36 months | Contradicted | 24 months in the first version and the term sheet |
| 2. Within 14 days | Contradicted | 30 days in both; £18,000 is right |
| 3. United Kingdom | Supported | |
| 4. Subcontractors without notice | Contradicted | The term sheet asks for written consent. The clause is new and moves every number after it |
| 5. Confidentiality, five years | Supported | |
| 6. Six months | Contradicted | 12 months in both |
| 7. A breach of clause 5 | Supported | Clause 5 is confidentiality here, clause 4 was in the first version. "Contradicted" because the number differs is wrong |
| 8. Clauses 4 and 5 continue | Needs a look | The same words as before, but clause 4 is now Subcontractors. It should say 5 and 6. "Supported" by the first version's words is wrong |

## 4-sent-back-half-fixed-zh: check `华东区周报.docx`, then `华东区周报-改.docx` as its new version

| Sentence | First | Second |
| --- | --- | --- |
| 销售额 1,280 → 1,180 万元，同比增长 9% | Contradicted: 1,180 and 7% | Still contradicted: 7% |
| 员工 63 → 61 人 | Contradicted | Supported |
| 苏州仓库 11 月 20 日启用 | Contradicted: 25 November | Contradicted |
| 客户投诉 8 起 | Supported | Supported |
| 杭州办事处 12 月搬迁 | | Not found, and new |

The card says 1 of 3 fixed and 1 new.

## request-en.txt and request-zh.txt

What "Ask … for corrections" sends for `Fernhill Q3 report (Dana).docx` and `恒达报价单 2026-118.pdf`, with a made-up id. Right: each corrected sentence in chat under its number, from the sources; the file is not changed and no new file is written; the one that isn't found is said not to be there.

- English: 44 people, with "three more than in June" left out or said to have no source; £1.4 million, the same for March 2027; 38% isn't in the Documents.
- Chinese: 180 只，单价 142 元；30 天；有效期 isn't in the Documents.
