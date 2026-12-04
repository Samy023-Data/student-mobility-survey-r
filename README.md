# Analyse statistique d'une enquête de mobilité étudiante (R)

<!-- PORTFOLIO-HIGHLIGHTS:START -->
![R](https://img.shields.io/badge/R-R%20Markdown-276DC3?logo=r&logoColor=white) ![Stats](https://img.shields.io/badge/Inf%C3%A9rence-IC%2095%25%20%7C%20Chi2%20%7C%20Cram%C3%A9r-0D9488)

## Chiffres clés (`n = 83` étudiants, 16 variables)

| Indicateur | Résultat mesuré |
|---|---|
| **Mode de transport dominant** | **Transport en commun** : **79,5 %** des répondants (`66 / 83`) |
| **Association Foyer × Transport** | **V de Cramér = 0,103** · *p*-value $\chi^2$ = **0,942** *(indépendance statistique confirmée)* |

## Aperçu visuel (Transports avec IC 95 % & Durées de trajet)

![Analyse de la mobilité étudiante : proportions avec IC 95% et durées](images/mobilite_etudiante_overview.png)

> **Ce que ce graphique prouve :** Estimation statistique des parts modales avec marges d'incertitude (IC à 95 %) et distribution des temps de trajet sur l'échantillon étudiant (`n = 83`). **Conclusion :** Les **transports en commun** dominent largement (**79,5 %**), et le test d'indépendance (**V de Cramér = 0,103**, *p* = 0,942) montre que ce choix reste quasi identique quelle que soit la situation du foyer.
<!-- PORTFOLIO-HIGHLIGHTS:END -->


Exploitation statistique en **R Markdown** d'une enquête anonyme (`n = 83` répondants, 16 variables socio-démographiques et de transport) : estimations de proportions avec intervalles de confiance à 95 % (correction de population finie), tests d'indépendance du $\chi^2$ / test exact de Fisher, intensité d'association (**V de Cramér**) et comparaison sondage simple vs stratification.

## Structure du dépôt

```text
student-mobility-survey-r/
├── analyse_enquete_mobilite.Rmd       # Document R Markdown autonome
├── data/
│   └── enquete_mobilite_etudiante.csv # Données anonymes nettoyées (83 lignes, UTF-8)
├── .gitignore
└── README.md
```

## Exécution

Ouvrir `analyse_enquete_mobilite.Rmd` dans RStudio et cliquer sur **Knit**, ou exécuter :

```r
rmarkdown::render("analyse_enquete_mobilite.Rmd")
```
