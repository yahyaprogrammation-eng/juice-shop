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



À compléter : Scan du pipeline du 13/12 : 37 vulnérabilités (6 critical, 10 high, 19 moderate, 2 low). Le total varie car il n'y a pas de package-lock.json.Le tableau ci-dessous détaille les 16 paquets critical et high. 

| Paquet | Sév. | Utilisé ? | Correctif | Verdict | Explication |

|---|---|---|---|---|---|

| marsdb | critical | Oui (`data/mongodb.ts`) | aucun | Volontaire (probable) | Base NoSQL des défis d'injection |

| jsonwebtoken | critical | Oui (`routes/verify.ts`, `lib/insecuritsy.ts`) | v9 (majeur) | Volontaire (probable) | Thème JWT de Juice Shop |

| express-jwt | high | Oui (`lib/insecurity.ts`) | v8 (majeur) | Volontaire (probable) | Même famille JWT |

| jws, moment | high | Indirect (via jsonwebtoken) | via jsonwebtoken | Volontaire (probable) | Suivent jsonwebtoken |

| sanitize-html | high | Oui (`lib/insecurity.ts`) | v2.18.2 (majeur) | Volontaire (probable) | Défis XSS |

| lodash | critical | Indirect | via sanitize-html | Volontaire (probable) | Suit sanitize-html |

| pdfkit | critical | Oui (`routes/order.ts`) | v0.21.0 (majeur) | À corriger (à discuter) | Facture PDF, correctif majeur |

| crypto-js | critical | Indirect (via pdfkit) | via pdfkit | À corriger (à discuter) | Suit pdfkit |

| ethers | high | Oui (`checkKeys.ts`, `nftMint.ts`) | v5.8.0 (majeur) | Volontaire (probable) | Défis Web3 |

| ws | high | Indirect (via ethers) | via ethers | Volontaire (probable) | Suit ethers |

| sqlite3 | high | Oui (`models/`) | v6 (majeur) | À corriger (à discuter) | Base de l'appli, correctif majeur à tester |

| cacache, node-gyp, tar | high / high / critical | Indirect (via sqlite3) | via sqlite3 | À corriger (à discuter) | Dépendances de sqlite3 |

| @cyclonedx/cyclonedx-npm | high | Non (devDependency) | v2.0.0 | Bruit | Outil de génération de SBOM |



Réserves : les verdicts « probable » sont à confirmer sur pwning.owasp-juice.shop. Presque tous les correctifs sont des changements de version majeure, donc `npm audit fix --force` est exclu.



