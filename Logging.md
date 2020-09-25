When analysing logs, it is important to make sure that the entries refer only to a single url.
If you look e.g. on a production server which harvests lots of parallel entries, you will not be able to understand which entry belongs to which url.

Here's an example:
```
Sep 25 09:56:35 nu conmon[1927320]: (3)(+1101556): HTTP GET https://journals.sagepub.com/doi/full/10.1177/1541204017689492
Sep 25 09:56:35 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (3)(+0002159): Translators: Looking for translators for https://journals.sagepub.com/doi/full/10.1177/1541204017689492
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (4)(+0000001): Translate: Binding sandbox to https://journals.sagepub.com/doi/full/10.1177/1541204017689492
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (4)(+0000000): Translate: Parsing code for SAGE Journals (908c1ca2-59b6-4ad8-b026-709b7b927bda, 2020-09-03 15:15:00)
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (4)(+0000001): Translate: Parsing code for Atypon Journals (5af42734-7cd5-4c69-97fc-bc406999bdba, 2020-05-26 16:59:28)
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (4)(+0000014): Translate: Parsing code for unAPI (e7e01cac-1e37-4da6-b078-a0e8343b0e98, 2019-06-10 23:11:21)
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (4)(+0000004): Translate: Parsing code for COinS (05d07af9-105a-4572-99f6-a8e231c0daef, 2015-06-04 03:25:10)
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (4)(+0000026): Translate: Parsing code for Embedded Metadata (951c027d-74ac-47d4-a107-9c3069ab7b48, 2018-11-01 19:46:46)
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (3)(+0000006): Translate: Embedded Metadata: found 41 meta tags.
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (3)(+0000001): Translate: Creating translate instance of type import in sandbox
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (4)(+0000000): Translate: Binding sandbox to https://journals.sagepub.com/doi/full/10.1177/1541204017689492
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (4)(+0000000): Translate: Parsing code for RDF (5e3ad958-ac79-463d-812b-a86a9235c28f, 2019-11-30 20:49:31)
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (3)(+0000002): Translate: Initializing RDF data store
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (4)(+0000002): Translate: Parsing code for DOI (c159dcfe-8a53-4301-a499-30f6549c340d, 2019-01-27 14:06:07)
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (3)(+0000013): Translate: All translator detect calls and RPC calls complete:
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (3)(+0000000): #011SAGE Journals: 100
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (3)(+0000000): #011Embedded Metadata: 320
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (3)(+0000000): #011DOI: 400
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (5)(+0000000): Translate: Running handler 0 for translators
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (5)(+0000001): Translate: Running handler 1 for translators
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (4)(+0000000): Translate: Parsing code for SAGE Journals (908c1ca2-59b6-4ad8-b026-709b7b927bda, 2020-09-03 15:15:00)
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (3)(+0000000): Translate: Beginning translation with SAGE Journals
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (3)(+0000010): Translate: resolving URL //journals.sagepub.com/action/downloadCitation
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (3)(+0000000): Translate: resolved to https://journals.sagepub.com/action/downloadCitation
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (3)(+0000000): Zotero.HTTP.doPost is deprecated. Use Zotero.HTTP.request
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:37 nu conmon[1927320]: (3)(+0000000): HTTP POST https://journals.sagepub.com/action/downloadCitation
Sep 25 09:56:37 nu conmon[1927320]: 
Sep 25 09:56:38 nu conmon[1927320]: (3)(+0000243): Translate: Creating translate instance of type import in sandbox
Sep 25 09:56:38 nu conmon[1927320]: 
Sep 25 09:56:38 nu conmon[1927320]: (4)(+0000000): Translate: Binding sandbox to https://journals.sagepub.com/doi/full/10.1177/1541204017689492
Sep 25 09:56:38 nu conmon[1927320]: 
Sep 25 09:56:38 nu conmon[1927320]: (4)(+0000000): Translate: Parsing code for RIS (32d59d2d-b65a-4da4-b0a3-bdd3cfb979e7, 2019-10-19 17:04:49)
Sep 25 09:56:38 nu conmon[1927320]: 
Sep 25 09:56:38 nu conmon[1927320]: (3)(+0000006): Translate: Beginning translation with RIS
Sep 25 09:56:38 nu conmon[1927320]: 
Sep 25 09:56:38 nu conmon[1927320]: (3)(+0000003): Translate: Saving item
Sep 25 09:56:38 nu conmon[1927320]: 
Sep 25 09:56:38 nu conmon[1927320]: (5)(+0000000): Translate: Running handler 0 for itemDone
Sep 25 09:56:38 nu conmon[1927320]: 
Sep 25 09:56:38 nu conmon[1927320]: (3)(+0000086): Translate: resolving URL //journals.sagepub.com/doi/pdf/10.1177/1541204017689492
Sep 25 09:56:38 nu conmon[1927320]: 
Sep 25 09:56:38 nu conmon[1927320]: (3)(+0000000): Translate: resolved to https://journals.sagepub.com/doi/pdf/10.1177/1541204017689492
Sep 25 09:56:38 nu conmon[1927320]: 
Sep 25 09:56:38 nu conmon[1927320]: (3)(+0000000): Translate: Saving item
Sep 25 09:56:38 nu conmon[1927320]: 
Sep 25 09:56:38 nu conmon[1927320]: (3)(+0000000): Translate: Translation successful
Sep 25 09:56:38 nu conmon[1927320]: 
Sep 25 09:56:38 nu conmon[1927320]: (5)(+0000000): Translate: Running handler 0 for done
Sep 25 09:56:38 nu conmon[1927320]: 
Sep 25 09:56:38 nu conmon[1927320]: (5)(+0000000): Translate: Running handler 1 for done
Sep 25 09:56:38 nu conmon[1927320]: 
Sep 25 09:56:38 nu conmon[1927320]: (3)(+0000000): Translate: Translation successful
Sep 25 09:56:38 nu conmon[1927320]: 
Sep 25 09:56:38 nu conmon[1927320]: (5)(+0000000): Translate: Running handler 0 for done
Sep 25 09:56:38 nu conmon[1927320]: 
Sep 25 09:56:38 nu conmon[1927320]: (3)(+0000001): itemToAPIJSON: Discarded field publisher: field not valid for type journalArticle
Sep 25 09:56:38 nu conmon[1927320]: 
```

Here you can see the translators that would have matched for this url:
```
Sep 25 09:56:37 nu conmon[1927320]: (3)(+0000013): Translate: All translator detect calls and RPC calls complete:
Sep 25 09:56:37 nu conmon[1927320]: (3)(+0000000): #011SAGE Journals: 100
Sep 25 09:56:37 nu conmon[1927320]: (3)(+0000000): #011Embedded Metadata: 320
Sep 25 09:56:37 nu conmon[1927320]: (3)(+0000000): #011DOI: 400
```

The number behind the translator is equal to the "priority" in the translator header. Since SAGE Journals has the lowest value, it will be selected. See also:
https://www.zotero.org/support/dev/translators/priority

"Beginning translation with" is logged if a translator is executed:
https://github.com/zotero/zotero/blob/20c8cede4d72e5011bffc2d93a2952613af56c67/chrome/content/zotero/xpcom/translation/translate.js#L1347

However, a translator may also execute another translator.

In this example, the first log entry is:
`Sep 25 09:56:37 nu conmon[1927320]: (3)(+0000000): Translate: Beginning translation with SAGE Journals`

But since the SAGE Journals translator is implemented in a way where he calls another translator (RIS), there is also the following entry:
`Sep 25 09:56:38 nu conmon[1927320]: (3)(+0000006): Translate: Beginning translation with RIS`

So the chosen translator by Zotero is SAGE Journals, which calls RIS only as a subprocess.