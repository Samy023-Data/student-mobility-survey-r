# Analyse statistique d'une enquête de mobilité étudiante (R)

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
