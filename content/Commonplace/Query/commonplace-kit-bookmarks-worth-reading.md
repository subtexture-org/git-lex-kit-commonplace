---
type: Query
commonplace.Query.id: <commonplace/Query/commonplace-kit-bookmarks-worth-reading>
commonplace.Query.title: "Worth reading"
commonplace.Query.description: "Bookmarks assessed as worth reading in full, best first."
commonplace.Query.cue:
  - "Looking for bookmarks worth reading in full"
commonplace.Query.service: "git-lex"
commonplace.Query.kitManaged: true
---

# Worth reading

> **Delivered by the commonplace kit.** `git lex kit-update` replaces this file, so do not edit it.
> To change it, copy it to a new name of your own.

Bookmarks assessed as worth reading in full, best first. Run it as `git lex query '<commonplace/Query/commonplace-kit-bookmarks-worth-reading>'`.

```sparql
SELECT ?bookmark ?worth ?status
WHERE {
  ?bookmark a <https://subtexture.org/ontology/commonplace/Bookmark> ;
            <https://subtexture.org/ontology/commonplace/worth> ?worth ;
            <https://subtexture.org/ontology/commonplace/bookmarkStatus> ?status .
  FILTER (?worth != "low")
}
ORDER BY ?worth ?bookmark
```
