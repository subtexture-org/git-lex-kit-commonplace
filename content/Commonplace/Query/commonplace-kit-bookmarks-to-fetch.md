---
type: Query
commonplace.Query.id: <commonplace/Query/commonplace-kit-bookmarks-to-fetch>
commonplace.Query.title: "Bookmarks with no page fetched yet"
commonplace.Query.description: "What `commonplace fetch` will pick up next."
commonplace.Query.cue:
  - "Looking for what `commonplace fetch` will pick up next"
commonplace.Query.service: "git-lex"
commonplace.Query.kitManaged: true
---

# Bookmarks with no page fetched yet

> **Delivered by the commonplace kit.** `git lex kit-update` replaces this file, so do not edit it.
> To change it, copy it to a new name of your own.

What `commonplace fetch` will pick up next. Run it as `git lex query '<commonplace/Query/commonplace-kit-bookmarks-to-fetch>'`.

```sparql
SELECT ?bookmark ?url
WHERE {
  ?bookmark a <https://subtexture.org/ontology/commonplace/Bookmark> ;
            <https://subtexture.org/ontology/commonplace/url> ?url .
  FILTER NOT EXISTS {
    ?page a <https://subtexture.org/ontology/commonplace/PageSource> ;
          <https://subtexture.org/ontology/git-lex/relatedToId> ?bookmark .
  }
}
ORDER BY ?bookmark
```
