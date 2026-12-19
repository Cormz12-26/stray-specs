# Feasibility Analysis

TITLE: Development of a/an Android-based app that lets you find, visit, and care for City Strays using React Native, Supabase, Google Maps SDK for the general public
TEAM: CritterCare

## Items

```csv
# Conservative tolerance and full-salary default: Year 0 investment PHP 292000; NPV at 10% PHP -7121490; no payback by Year 10.
# Business logic gives no team size or role assignments; assume two founders, Technical Lead and Business Lead, who build the software themselves.
# Target users are pilot-city residents, caretakers, welfare groups, moderators, and guests; assume 500 monthly active residents by launch in Year 1.
# Sole tentative inflow is one direct community sponsor at PHP 10 per monthly active user per month; this is unconfirmed and no sponsor feature is specified.
# Growth-tolerance NPVs at 5%, 8%, 14%, 20% are -7121490, -7093632, -7023326, -6928059 before new hires; Conventional/Accelerated funding NPVs -5523161/-6658780 require unfunded salary portions and are not viable full-pay cases.
# 25% slower adoption, 20% lower sponsor yield, or launch in Year 2 gives NPVs -7233088, -7210768, -7194695; none pays back.
# A one-founder lean case gives NPV -3301274; adding one Android Developer in Year 3 gives -8798950; neither pays back.
# Registration estimate uses DTI city-scope PHP 530; LGU permit fees vary. BIR annual registration fee is waived; modeled losses imply no income tax.
Type,Category,Item,Description,Value per Year,From Year,Thru Year,Stable,Staff
Inflow,Marketplace Inflows,Ad monetization,"One pilot-city sponsor x PHP 10 per monthly active user x 500 users x 12 months",60000,1,10,No,
Outflow,Operating Expenses,Advertising,"Low-cost Facebook, TikTok, and community-group outreach",24000,1,10,No,
Outflow,Operating Expenses,Others,"Hosting and mapping allowance after free-tier use, PHP 12000 base",12000,3,10,No,
Outflow,Equipment and Machinery,ICT equipment,"Replace two founder-owned devices, PHP 40000 each",80000,4,4,Yes,
Outflow,Equipment and Machinery,ICT equipment,"Replace two founder-owned devices, PHP 40000 each",80000,8,8,Yes,
Outflow,Materials and Supplies,Office supplies,"Initial basic paperwork and office supplies",2000,0,0,Yes,
Outflow,Personnel Services,Honoraria,"Two founders x PHP 10000 per month during the first three years",240000,0,2,Yes,
Outflow,Labor and Wages,Labor and wages [salary item: list its Staff; leave Value per Year empty],"Full monthly salaries: Business Lead PHP 66000 and Technical Lead PHP 54000; annual total PHP 1440000",,3,10,Yes,Business Lead; Technical Lead
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","DTI city-scope registration PHP 530 plus PHP 19470 LGU and permit setup allowance",20000,0,0,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Annual pilot-city permit allowance; DTI renewal when due; BIR annual fee waived",10000,1,10,Yes,
Outflow,Professional Services,Legal,"One-time privacy notice and launch legal review",30000,0,0,Yes,
Outflow,Professional Services,Others,"Bookkeeping and filing support, PHP 1500 per month",18000,1,10,Yes,
Outflow,Financial Expenses,Bank charges,"Sponsor invoice and routine transfer-fee allowance",1000,1,10,Yes,
```