# Relevé séance 4

Équipe :
Dépôt :
App en ligne :

Remplissez au fur et à mesure. Des chiffres et des observations, pas de paraphrase du TP.

# Bloc 1 · Observer et mesurer

Vérification de la section 1.1 :

```
langfuse 5.3.0 | mode local | Groq True | Pinecone True
Langfuse auth True
```

## §1 · Traces Langfuse (routeur et reranking désactivés)

| Question | `rag_turn` total | étape la plus lente (durée) | requête envoyée au retrieval | tokens d'entrée `llm` |
|---|---|---|---|---|
| acétone / plaque texturée | à relever dans votre trace | à relever | à relever | à relever |
| Et sur une plaque lisse ? | à relever dans votre trace | à relever | à relever | à relever |
| bonjour | à relever dans votre trace | à relever | à relever | à relever |

Ce que la trace de « bonjour » montre : à compléter depuis votre trace Langfuse.

## §2 · Retrieval

`RAG_MODE=local ./.venv/bin/python -m eval.retrieval_eval`

| mode | R@1 | R@5 | MRR | p50 ms |
|---|---|---|---|---|
| dense | 0.48 | 0.63 | 0.56 | 45 |
| bm25 | 0.41 | 0.59 | 0.48 | 42 |
| hybrid | 0.52 | 0.70 | 0.62 | 106 |

| Cas | id | rang dense / bm25 / hybrid | explication |
|---|---|---|---|
| la fusion aide | e02 | absent / absent / 1 | Dense et BM25 ratent la preuve ; la fusion RRF combine leurs rangs et place le passage exact en tête. |
| la fusion dégrade | e03 | 1 / absent / 8 | La fusion fait descendre le passage pertinent, que dense avait classé premier. |
| personne ne trouve | e04 | absent / absent / absent | Aucun mode ne retrouve la preuve dans le top 10 ; des passages voisins sur d'autres issues dominent. |

# Bloc 2 · Corriger le comportement

## §3 · Routeur

Score `router_eval` avec vos exemples : 10 / 11 à la première passe ; `r01` a ensuite été retesté seul et routé correctement après ajustement du prompt. Cas en échec initial : `r01`.

Exemples few-shot ajoutés : suivi d'un problème de sauvegarde de profil, demande de précision sur un bruit, remerciement.

Coût du routeur relevé dans Langfuse (étape `route`) : à relever dans votre trace — ____ tokens d'entrée, ____ tokens de sortie, ____ ms.

« bonjour » avec le routeur : à mesurer dans l'app, ____ s (contre ____ s au §1).

## §4 · Citations et abstention

Capture « acétone » (sources affichées vs passages retrouvés) : à ajouter depuis l'app.

Capture « Bambu Lab X1 » (abstention, aucune source) : à ajouter depuis l'app.

Scores top-1 en mode dense (`eval/results/retrieval_baseline_local.json`) :

| | min | max |
|---|---|---|
| questions trouvées au rang 1 | 0.877 | 0.918 |
| questions hors corpus (`no_answer_top1_scores`) | 0.856 | 0.893 |

Un seuil est-il possible ? Non : les deux plages se chevauchent (0.877–0.893), donc un seuil unique classerait mal certaines questions.

# Bloc 3 · Améliorer et juger les réponses

## §5 · Reranking

Dans l'app (Dense + Reranking) : `retrieve` ____ ms, `rerank` ____ ms (à relever dans Langfuse).

À partir de `resultats_reference/retrieval_rerank_local.json` :

| Cas | id | rang avant → après | pourquoi |
|---|---|---|---|
| amélioré | e05 | dense 6 → dense+rerank 1 | Le reranker replace en tête le passage qui contient la preuve. |
| dégradé | e02 | hybrid 1 → hybrid+rerank 2 | Le passage de synthèse passe devant le passage qui contient la version exacte. |
| non réparé | e04 | dense absent → dense+rerank absent | La preuve n'est pas parmi les candidats transmis au reranker ; il ne peut pas la récupérer. |

Le reranking ajoute environ 600 ms au p50 de référence (dense 19 → 615 ms ; hybrid 58 → 614 ms) et consomme un quota mensuel. Il peut valoir ce coût pour des questions où le classement précis est important ; pas pour les salutations, les questions simples ou un usage où la latence prime.

## §6 · Réponses

Sortie de `python -m eval.compare ...` (copier telle quelle) :

```
35 questions communes (38 avant, 35 après)

  route_ok         changements : a01 ✓, a02 ✓, a03 ✓, c01 ✓, c02 ✓, c03 ✓, c04 ✓
  abstain_ok       changements : e06 ✓, e08 ✗, e10 ✗
  evidence_cited   changements : e02 ✗, f02 ✗, t06 ✓

  juge LLM sur 28 questions communes (indicatif, pas une vérité)
  correct       0.66 → 0.71   en baisse : e05
  faithful      0.89 → 0.89   en baisse : f05, t07
  citations_ok  0.93 → 0.93   en baisse : e03, t05
```

Trois verdicts du juge relus :

| id | verdict du juge (correct / fidèle / citations) | votre avis | d'accord ? |
|---|---|---|---|
| t07 | 1 / 0 / 1 | Réponse correcte avec une recommandation supplémentaire non étayée. | Oui |
| f05 | 0 / 0 / 1 | La réponse contredit le fait attendu sur le Pi Zero W ; les citations existent mais ne soutiennent pas cette conclusion. | Oui |
| e05 | 0.5 / 1 / 1 | Réponse partielle : elle identifie M105 comme symptôme, mais omet G1 comme cause. | Oui |

`t07` et `e08` reposées dans l'app : à tester ; les réponses LLM peuvent varier d'un appel à l'autre.

# Livraison

- PR : lien
- CI : verte / rouge (durée)
- Trace Langfuse venant de l'app déployée : oui / non

## Conclusion

Trois lignes maximum : ce que la V2 améliore, ce qu'elle coûte, ce qu'elle casse.
