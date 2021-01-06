# Accès aux données et question éthiques liées aux Learning Analytics


Les établissements et les plateformes d'enseignement sont amenées à
collecter et à manipuler des données personnelles des personnes qui
apprennent, que ce soit des données administratives ou des données liées
à leurs activités pendant leurs apprentissage. Ces données ont des
cycles de vie variables(Les logs d'un site web doivent légalement être conservés 6 mois. Le diplôme doit être conservé à vie) dans les systèmes d'information et leur
accès est protégé pour éviter tout accès ou manipulation non prévu.

Les traitements menés le sont dans le cadre du Règlement général sur la
protection des données
([RGPD](https://fr.wikipedia.org/wiki/Règlement_général_sur_la_protection_des_données))
qui vise à « redonner aux citoyens le contrôle de leurs données
personnelles, tout en simplifiant l'environnement réglementaire des
entreprises ».

Le développement d'applications de LA s'inscrit donc dans le
développement de nouveaux traitements de données au sein d'une
institution ou d'une entreprise et doit donc s'intégrer dans son
processus de gestion des traitements de données.

Dans le cadre des LA, différents types de traitement peuvent être
menés :

-   des traitements statistiques sur des données anonymisées qui *a
    priori *ne relèvent pas du RGPD
-   des traitements sur des données pseudonymisées qui *a priori* ne
    peuvent être recoupées par un tiers, et qui peuvent simplement être
    finalement rattachées à une personne dans un cadre particulier
-   des traitements uniquement accessibles à la personne concernée
-   des fichiers ou des traitements comportant des données personnelles
    qui peuvent être consultés par des personnes tierces. Dans ce cas,
    le traitement doit être déclaré dans le registre de l'institution,
    et analysé préalablement, notamment au travers d'une étude d'impact,
    pour garantir son objet et limiter les risques et conséquences sur
    la sécurité des données, en lien avec le délégué à la protection des
    données (qui fait la liaison avec la CNIL).

Ces nouveaux traitements doivent rentrer dans une des [conditions
prévues par la loi](https://gdpr-info.eu/art-6-gdpr/). Le consentement
explicite est le cas général. La transparence est la règle.

# Définir l'éthique


La question de l'éthique dans les LA est un cas particulier de la
question de l'éthique dans l'analyse des données en général.

Todo : Clarifier les différents niveaux d'éthique -

Éthique → une question d'usages

<https://www.solaresearch.org/publications/hla-17/hla17-chapter4/>

L'ingénieur « éthique » sera politisé, ou ne sera pas
<https://maisouvaleweb.fr/lingenieur-ethique-sera-politise-ou-ne-sera-pas/>

difficultés

\- validité des données =\> biais des instruments -- utilisation à
d'autres fins

\- transparence de la démarche et responsabilisation des acteurs

La capacité de l'utilisateur à maîtriser l'interprétation des données
reste une question centrale pour permettre le développement et
l'utilisation de Learning Analytics. (Perraya 2019 cite Gasevic, Dawson
et Pardo (2016) et Tak Ming Wong (2017) ). Il s'agit ici de
l'élargissement à une nouvelle dimension de la littératie numérique,
indispensable au XXI^ème^ siècle

# Une nécessaire responsabilisation des acteurs - la question de l'éthique


Pour être pleinement efficace, ce règlement implique une
responsabilisation de tous les acteurs :

-   L'entreprise ou l'institution est responsable des traitements
    qu'elle effectue et doit pouvoir prouver qu'elle respecte le
    règlement.
-   La conception de tels systèmes doit se faire selon une approche dite
    de « privacy-by-design » ( [protection des données dès la
    conception](https://fr.wikipedia.org/wiki/Protection_de_la_vie_privée_dès_la_conception)
    ). Au delà de cela, le concepteur de traitements doit être capable
    d'analyser les impacts potentiels des traitements qu'il développe.
-   Les personnes doivent être capable de comprendre les enjeux des
    traitements et d'analyser les résultats (notamment au travers de
    visualisation) qu'ils sont amenés à manipuler.

Cette question de l'implication des usages, de la transparence des
traitements et du partage des responsabilité relève de questions
d'éthique. Certains auteurs proposent d'aborder la conception des
systèmes en intégrant ces questions, en prônant une approche
d'[ethics-by-design](https://2018.ethicsbydesign.fr/wp-content/uploads/2018/08/T2-ZOLYNSKI-Celia.pdf),
qui fait l'objet d'une [conférence
francophone](https://2020.ethicsbydesign.fr/). Certains data scientists
se positionnent d'ailleurs de manière très volontariste par rapport à
ces questions en promouvant un serment [d'Hippocrate des
](https://hippocrate.tech/)[data scientists](https://hippocrate.tech/)
pour permettre une meilleure prise de conscience, de se positionner par
rapport aux impacts potentiels des développements et de disposer d'un
cadre d'action, tout comme les médecins.

La question de l'éthique dans les LA est un cas particulier de la
question de l'éthique dans l'analyse des données en général.

Todo : Clarifier les différents niveaux d'éthique -

Éthique → une question d'usages

<https://www.solaresearch.org/publications/hla-17/hla17-chapter4/>

L'ingénieur « éthique » sera politisé, ou ne sera pas
<https://maisouvaleweb.fr/lingenieur-ethique-sera-politise-ou-ne-sera-pas/>

difficultés

\- validité des données =\> biais des instruments -- utilisation à
d'autres fins

\- transparence de la démarche et responsabilisation des acteurs

La capacité de l'utilisateur à maîtriser l'interprétation des données
reste une question centrale pour permettre le développement et
l'utilisation de Learning Analytics. (Perraya 2019 cite Gasevic, Dawson
et Pardo (2016) et Tak Ming Wong (2017) ). Il s'agit ici de
l'élargissement à une nouvelle dimension de la littératie numérique,
indispensable au XXI^ème^ siècle

# Et le chercheur ?

Un chercheur se positionne en tant qu'analyste et potentiel concepteur
de nouveaux traitements. Il est donc amené à déclarer ce qu'il compte
déployer, les collectes, les traitements, et les usages visés de manière
précise dans un cadre précis. Il peut donc être amené à récolter le
consentement des utilisateurs touchés par son étude. Les questions
d'éthique et d'impact sont particulièrement prégnantes dans ce cadre. Il
développera un plan de gestion des données dans une logique FAIR (Facile
à trouver, Accessible, Interopérable, Réutilisable)

Lié à la logique d'éthique, à la transparence, et à ses missions de
diffusion et de partage des connaissances, il peut adhérer au mouvement
de la [science
ouverte](https://www.ouvrirlascience.fr/category/science_ouverte/). Cela
permet aussi d'améliorer la qualité des productions des données en
rendant les expérimentations reproductibles, en publiant les
algorithmes, les codes, et les données qui ont permis la publication de
résultats.

# Mise en œuvre au niveau des établissements d'enseignement supérieur 

Une approche autour des learning analytics peut être considérée comme
une activité spécifique et de ce fait nécessiter une mise en place d'un
service spécifique. Elle peut dans certains cas être vue comme utilisant
ou améliorant un service existant.

Une étude fait actuellement autorité pour les établissements français de
l'enseignement supérieur : [Services numériques de demain dans
l'enseignement
supérieur](https://www.infhotep.com/services-numeriques-de-demain-dans-lenseignement-superieur/).
Elle propose une démarche méthodologique claire et une liste de services
classiques.

La méthodologie rappelle que dans tous les cas, un tel service doit
faire l'objet d'une analyse spécifique sur :

-   Les objectifs poursuivis par le traitement (finalités),
-   Données personnelles concernées
-   Durée de conservation des données
-   Prédétermination des destinataires des données concernées
-   Information des personnes et respect des droits « informatique et
    libertés »
-   Sécurité et confidentialité
-   Encadrement des transferts de données hors de l'Union Européenne si
    nécessaire.
-   Mesures organisationnelles à mettre en place
-   Dispositifs techniques à mettre en oeuvre

Les services étudiés sont les suivants :

-   ePortfolio accompagnant l\'apprenant tout au long de la vie
-   Télésurveillance d\'étudiants (examens en ligne)
-   Traces d\'apprentissages (learning analytics)
-   Interfaçage avec des plateformes de certifications
-   Coffres forts numériques des étudiants
-   Applications mobiles / Les fonctionnalités de géolocalisation
    possibles par le biais des smartphones
-   Votes en ligne dans les établissements
-   Valorisation des données collectées
-   Questionnaires en ligne à des fins pédagogiques
-   Questionnaires en ligne à des fins de recherche
-   Système d'alerte et d'information des populations universitaires

Notons que le service « traces d'apprentissage (learning analytics) »
aborde des sujets spécifiques «: « (i) comprendre les apprenants et
d'optimiser les outils et les contextes, dans un objectif d'amélioration
de leur apprentissage et de réponse à leurs attentes, (ii) d'identifier
des apprenants en difficulté, d'identifier des pratiques d'enseignement
efficaces, d'adapter et de personnaliser les services numériques mis à
disposition par l'établissement d'enseignement supérieur, pour favoriser
la réussite de l'étudiant, (iii) de transmettre ces données à des
fournisseurs de services à des fins de proposition d'offres pédagogiques
adaptées (par exemple, une start-up spécialisée le conseil en
orientation). » Ces exemples donnent donc de bonnes pistes sur les
éléments à intégrer pour aborder de telles finalités.

Par ailleurs, les questionnaires en ligne à des fins de recherche
correspondent à des enquêtes poussées.

# En conclusion

L'écosystème de la formation et de la recherche adhèrent à un certain
nombre de valeurs qui doivent naturellement pousser à promouvoir une
éthique des données, la transparence et l'ouverture, et qui doivent
également développer la nécessaire formation pour les différents
acteurs : utilisateurs, concepteurs, entreprises pour développer
ensemble un cadre de confiance.

En tout état de cause, le domaine de l'enseignement doit être exemplaire
pour la mise en place d'un tel cadre de confiance, indispensable pour
que l'étudiant puisse s'engager dans ses apprentissages, pour devenir un
citoyen responsable et un professionnel éthique.

Interprétabilité

Ressources complémentaires

-   Olivier Aubert, Cours « Traces -- Issues, Capture, Storage,
    Manipulations
    <https://www.olivieraubert.net/cours/gcn_stockage_traces/>
-   Irénée Régnauld, L'ingénieur « éthique » sera politisé, ou ne sera
    pas
    <https://maisouvaleweb.fr/lingenieur-ethique-sera-politise-ou-ne-sera-pas/>
-   Jean-Jacques Nillès, « L'éthique est une compétence
    professionnelle »
    <http://www.journaldunet.com/management/0404/040432_ethique.shtml>
-   Daniel Peraya, « Les *Learning Analytics* en question », *Distances
    et médiations des savoirs* \[Online\], 25 \| 2019, Online since 24
    March 2019, connection on 09 December 2020. URL:
    http://journals.openedition.org/dms/3485 ; DOI :
    <https://doi.org/10.4000/dms.3485>\
    et plus généralement les débats dans ce journal sur l'année 2019
-   Benjamin Gras, « Éthique des Learning Analytics », *Distances et
    médiations des savoirs* \[Online\], 26 \| 2019, Online since 17 June
    2019, connection on 09 December 2020. URL:
    http://journals.openedition.org/dms/3768 ; DOI :
    <https://doi.org/10.4000/dms.3768>
-   Prinsloo, P. and Slade, S. (2017). Ethics and Learning Analytics:
    Charting the (Un)Charted. In Lang, C., Siemens, G., Wise, A. F., and
    Gaevic, D., editors, *The Handbook of Learning Analytics, pages
    49--57. Society for Learning Analytics Research (SoLAR)*, Alberta,
    Canada, 1 edition.
    <https://www.solaresearch.org/publications/hla-17/hla17-chapter4/>

***
#  pour travail - Éthique des Learning Analytics
=========================================

**Benjamin Gras**

https://journals.openedition.org/dms/3768

Obligations légales

\- déclarer et conserver les log 6 mois

DPD : délégué à la protection des données -- RGPD
[https://fr.wikipedia.org/wiki/R%C3%A8glement\_g%C3%A9n%C3%A9ral\_sur\_la\_protection\_des\_donn%C3%A9es](https://fr.wikipedia.org/wiki/Règlement_général_sur_la_protection_des_données)

Éthique → une question d'usages

<https://www.solaresearch.org/publications/hla-17/hla17-chapter4/>

L'ingénieur « éthique » sera politisé, ou ne sera pas
<https://maisouvaleweb.fr/lingenieur-ethique-sera-politise-ou-ne-sera-pas/>

récolte de données/traces anonymes → autorisé par la loi

→ est ce pour autant éthique

Service personnalisé : nécessite exploitation de données à caractère
personnel

données pseudonymisées (donc réversible)

éthique des données et algorithmes en IA : biais, transparence,
responsabilité

acceptabilité de tracking par l'étudiant condition de contrôle de
partage ou non avec l'enseignant

=\> TBA outil d'autoévaluation personnalisable en lequel l'étudiant peut
avoir confiance

cadre enseignement :

\- faire évoluer l'apprenant -- l'amener à être adulte, professionnel
\...

\- cadre de confiance -- de motivation et d'engagement

\- question des mineurs

[^1]: Les logs d'un site web doivent légalement être conservés 6 mois.
    Le diplôme doit être conservé à vie.
