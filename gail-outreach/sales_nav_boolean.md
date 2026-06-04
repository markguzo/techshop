# Sales Navigator Boolean Strings — Gail (Early-Stage Collections, LatAm)

Always combine these in the **keyword/title box** with these Sales Nav filters:
- **Geography:** Mexico, Colombia, Chile, Peru, Argentina (+ Brazil for telco/fintech)
- **Industry:** Financial Services, Banking, Telecommunications, Insurance, Outsourcing/Offshoring
- **Current company:** paste the 30 accounts from `target_accounts.csv`
- **Seniority:** Director, VP, CXO, Owner, Partner

---

## String 1 — Debt Collection / Recovery leaders (legal/juridical filtered out)
```
("Jefe de Cobranza" OR "Gerente de Cobranza" OR "Gerente de Cobros" OR "Director de Recuperacion" OR "Recuperacion de Cartera" OR "Head of Collections" OR "Collections Manager" OR "Cobranza Temprana") AND ("pre-mora" OR "mora temprana" OR "early stage" OR banca OR telco OR seguros OR BPO) NOT ("juridico" OR "judicial" OR "legal" OR "abogado" OR "law firm" OR "castigada" OR "recuperacion judicial")
```

## String 2 — Digital Transformation / Commercial decision-makers (FS + BPO)
```
("Head of Digital Transformation" OR "Director de Transformacion Digital" OR "Gerente Comercial" OR "Commercial Manager" OR "Director Comercial" OR "VP Operations") AND ("call center" OR "contact center" OR BPO OR "servicios financieros" OR banco OR telecomunicaciones OR seguros) NOT ("estudio juridico" OR "law" OR "legal collections" OR judicial)
```

## String 3 — BPO Owners / General Managers (third-party collections agencies)
```
("General Manager" OR "Gerente General" OR "Owner" OR "Founder" OR "CEO" OR "Director General") AND ("BPO" OR "contact center" OR "call center" OR "tercerizacion" OR "outsourcing" OR "cobranza tercerizada" OR "collections outsourcing") NOT ("cobranza judicial" OR "juridico" OR "abogados" OR "law firm" OR "recovery litigation")
```
