---
type: Query
commonplace.Query.id: <commonplace/Query/commonplace-kit-subjects-by-mentions>
commonplace.Query.title: "Subjects, by how much the reading mentions them"
commonplace.Query.description: "Every Subject with its kind and the number of bookmarks linked to it."
commonplace.Query.cue:
  - "Looking at which subjects the reading circles most"
commonplace.Query.service: "git-lex"
commonplace.Query.kitManaged: true
---

# Subjects, by how much the reading mentions them

> **Delivered by the commonplace kit.** `git lex kit-update` replaces this file, so do not edit it.
> To change it, copy it to a new name of your own.

Every Subject with its kind and the number of bookmarks linked to it. Run it as `git lex query '<commonplace/Query/commonplace-kit-subjects-by-mentions>'`.

```sparql
SELECT ?subject ?kind (COUNT(DISTINCT ?bookmark) AS ?bookmarks)
WHERE {
  ?subject a <https://repolex.ai/ontology/commonplace/Subject> .
  OPTIONAL { ?subject <https://repolex.ai/ontology/commonplace/subjectKind> ?kind }
  OPTIONAL { ?bookmark a <https://repolex.ai/ontology/commonplace/Bookmark> ; <https://repolex.ai/ontology/git-lex/relatedToId> ?subject }
}
GROUP BY ?subject ?kind
ORDER BY DESC(?bookmarks)
```
