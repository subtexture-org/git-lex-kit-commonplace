---
type: Query
commonplace.Query.id: <commonplace/Query/commonplace-kit-bookmarks-to-assess>
commonplace.Query.title: "Bookmarks waiting for an assessment"
commonplace.Query.description: "The work queue for the `commonplace-base-assess` skill: status new, or no status at all."
commonplace.Query.cue:
  - "Looking for bookmarks to assess"
commonplace.Query.service: "git-lex"
commonplace.Query.kitManaged: true
---

# Bookmarks waiting for an assessment

> **Delivered by the commonplace kit.** `git lex kit-update` replaces this file, so do not edit it.
> To change it, copy it to a new name of your own.

The work queue for the `commonplace-base-assess` skill: status new, or no status at all. Run it as `git lex query '<commonplace/Query/commonplace-kit-bookmarks-to-assess>'`.

```sparql
SELECT ?bookmark ?url
WHERE {
  ?bookmark a <https://subtexture.org/ontology/commonplace/Bookmark> ;
            <https://subtexture.org/ontology/commonplace/url> ?url .
  OPTIONAL { ?bookmark <https://subtexture.org/ontology/commonplace/bookmarkStatus> ?status }
  FILTER (!BOUND(?status) || ?status = "new")
}
ORDER BY ?bookmark
```
