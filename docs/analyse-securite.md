\# Analyse des résultats de sécurité



Date des scans : 13/12/2026. Les chiffres peuvent changer, la base de vulnérabilités évolue.



\## Semgrep (analyse du code)



Verdicts :

\- \*\*Volontaire\*\* : faille mise exprès par Juice Shop pour un défi.

\- \*\*Bruit\*\* : détecté, mais ce code n'est pas exécuté chez nous.

\- \*\*À corriger\*\* : notre propre code.



| Finding | Fichiers | Sévérité | Verdict | Explication |

|---|---|---|---|---|

| Injection SQL Sequelize | routes/login.ts, routes/search.ts | ERROR | Volontaire | Défis d'injection SQL de Juice Shop |

| eval() | routes/userProfile.ts, routes/captcha.ts | ERROR / WARNING | Volontaire | Défis d'injection de code |

| Clé JWT et HMAC en dur | lib/insecurity.ts | WARNING | Volontaire | Défis sur les JWT faibles |

| Redirection ouverte | routes/redirect.ts | WARNING | Volontaire | Défi de redirection non validée |

| Injection SQL dans les codefixes | data/static/codefixes/ | ERROR | Bruit | Exemples de code pour les défis, non exécutés |

| Terraform AWS | terraform/, infrastructure/ | WARNING | Bruit | Nous ne déployons pas sur AWS |

| Actions GitHub non épinglées | security.yml, ci.yml | WARNING | À corriger | Épingler par SHA complet |

| Variable github dans un run: | ci.yml (ligne 47) | ERROR | À corriger | Risque d'injection, passer par une variable env: |

| allowPrivilegeEscalation absent | k8s/juice.yaml | WARNING | À corriger | À traiter par P4 |



\## npm audit (analyse des dépendances)



À compléter :« Scan du pipeline du 13/12 : 37 vulnérabilités (6 critical, 10 high, 19 moderate, 2 low). Le total varie car il n'y a pas de package-lock.json. »

