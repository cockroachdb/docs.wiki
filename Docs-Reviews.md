## Before you start reviews

Before you open a pull request and ask for reviews, make sure you have completed commonly forgotten tasks:

- Add any relevant **See also** links at the bottom of each doc.
- For new SQL statement pages, add the new statement to the [SQL Statements](https://www.cockroachlabs.com/docs/dev/sql-statements.html) doc.
- Check the output locally using `make cockroachdb` or `make cockroachcloud`
- Build the docs and run the lint checker (and other tests) using `make test`.
- [Squash commits](https://github.com/cockroachdb/docs/wiki/Common-Docs-Tasks#squash-commits).

## Sequence

Once you have a PR ready for review, the standard sequence is:

Step | Reviewer | Focus
-----|----------|------
1 | Engineer | Technical accuracy and completion.
2 | [Docs review partner](#docs-review-partners) | Language and usability. Reviewer should test the docs as well.
3 | Jesse | Final review. Optionally, you can assign the PM to review, especially for new features.

## Docs review partners

For 21.1 release cycle:

Writer | Reviewer
-------|---------
Lauren | Rich
Gemma | Lauren
Eric | Ian
Ian | Eric
Rich | Lauren
Ryan | Mike (Lauren until Mike starts)
Mike | Ryan

For 20.2 release cycle:

Writer | Reviewer
-------|---------
Amruta | Rich
Eric | Lauren
Lauren | Ryan
Rich | Eric
Ryan | Amruta

For 20.1 release:

Writer | Reviewer
-------|---------
Rich (KV/AppDev) | Lauren
Ryan (Ops/Observability) | Rich
Eric (SQL/AppDev) | Amruta
Amruta (Cloud/IAM&Security) | Ryan
Lauren (IO) | Eric

19.2 release:

Writer | Reviewer
-------|---------
Amruta  | Lauren
Lauren | Amruta
Rich | Eric
Eric | Rich
Jesse | Ad-hoc

For 19.1 release:

Writer | Reviewer
-------|---------
Amruta (UI/CLI, Security) | Sean
Lauren (Ops & Tools, Managed)| Amruta
Rich (SQL) | Lauren
Sean (Core) | Rich
Jesse (Channel) | Ad-hoc 

For 2.1 release:

Writer | Reviewer
-------|---------
Lauren | Rich
Amruta | Lauren
Rich | Amruta
Jesse | Ad-hoc
