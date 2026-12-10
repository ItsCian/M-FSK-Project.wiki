# Texte pour l'oral : modem audio M-FSK

**Daniel GUIMARAES · Emilien HENSKENS · Cian JONES**

Durée : environ 5 minutes. Le texte suit les sections du poster. Les repères entre parenthèses indiquent ce qu'il faut montrer sur le poster.

---

## Daniel : introduction et méthodologie

> Bonjour à tous. Notre projet consiste à **envoyer du texte d'un ordinateur à un autre uniquement par le son**. Il n'y a ni câble, ni Wi-Fi, ni Bluetooth. Le haut-parleur d'un PC joue des notes, et le micro de l'autre PC les écoute et retrouve le message.
>
> Pour ça, on utilise une modulation appelée **M-FSK**, pour *Frequency Shift Keying*. On dispose de **M fréquences**, qu'on peut voir comme M notes. À chaque instant, on joue une seule de ces notes pendant 100 millisecondes. Chaque note transporte **log₂ de M bits**. Par exemple, avec 4 notes, chaque note porte 2 bits.
>
> La chaîne est simple *(montrer le schéma en haut)*. On part du texte, par exemple « Bonjour ». On le convertit en bits avec l'UTF-8, ce qui permet aussi d'envoyer les accents. On regroupe ces bits en paquets, et chaque paquet devient une note. Le son traverse l'air. De l'autre côté, une **FFT** repère la note la plus forte dans chaque tranche, et on refait le chemin inverse jusqu'au texte.
>
> Sur la **figure 1**, vous voyez le spectrogramme de « Bonjour » envoyé avec M = 4. Au début, il y a un **chirp**, un son dont la fréquence monte, qui signale le début du message. Ensuite vient un octet qui donne la **longueur** du message, puis les **28 notes** de « Bonjour », qu'on voit en escalier autour de 1000 Hz. À la fin, un chirp descendant indique que le message est terminé.
>
> Nos fréquences valent 1000 Hz plus un multiple de 100 Hz, et l'échantillonnage est à 44,1 kHz. Ce qu'on fait varier, c'est **M, de 2 à 32**. Le débit va donc de **10 à 50 bits par seconde**. Toute la question est là : plus M est grand, plus c'est rapide, mais est-ce que ça reste fiable ?

---

## Emilien : acquisition et traitement des données

> Pour répondre à cette question, on a fait des **tests réels entre deux ordinateurs**, placés entre 1 et 3 mètres l'un de l'autre *(montrer le schéma des deux PC)*.
>
> Au total, on a réalisé **45 essais**, toujours avec le même volume. On a utilisé **5 textes de test** : un message court, des chiffres et des symboles, des accents, une phrase longue et un **pangramme**, c'est-à-dire une phrase qui contient toutes les lettres de l'alphabet. On a fait des essais dans une pièce calme et d'autres avec de la musique de fond. Chaque son capté est enregistré en .wav, ce qui permet de le réanalyser plus tard.
>
> Le traitement côté récepteur se fait en quatre étapes.
>
> **Un**, la **synchronisation**. On cherche le chirp dans le son reçu par **corrélation**. Comme le chirp balaie beaucoup de fréquences, il donne un pic très net, même dans le bruit.
>
> **Deux**, pendant les tests, on s'est rendu compte que **Windows coupait parfois le début du son**, et donc le chirp. On a alors ajouté une synchronisation de secours. On essaie plusieurs points de départ et on garde celui où les notes sont les plus nettes.
>
> **Trois**, le **décodage**. On fait une FFT sur chaque tranche de 100 ms et on garde la fréquence la plus forte.
>
> **Quatre**, un **contrôle**. L'octet de longueur doit annoncer une fin qui correspond bien à la fin réelle du son. Si c'est le cas, on sait qu'on est bien calé.

---

## Cian : résultats, validation et conclusion

> Voici les résultats. La **figure 2** montre le pourcentage de messages reçus **sans aucune erreur** :
>
> - avec **M = 4**, à 20 bits par seconde, on obtient **73 %** de messages exacts, soit 11 sur 15 ;
> - avec M = 8, on tombe à 29 % ;
> - avec M = 16, on obtient 55 % ;
> - avec **M = 32**, à 50 bits par seconde, on n'a **aucun message exact**.
>
> M = 16 fait mieux que M = 8, mais il y a peu d'essais pour chaque valeur, donc cet écart est sûrement dû au hasard. La tendance générale est claire : **plus M augmente, plus il y a d'erreurs**. Il y a plus de notes voisines qu'on peut confondre, et les notes montent plus haut, là où les haut-parleurs et les micros de PC sont moins bons.
>
> La **figure 3** montre le taux d'erreur binaire de chaque essai, et elle nous apprend quelque chose d'important. Quand un message échoue, c'est presque toujours à cause de **quelques notes fausses**, avec moins de 10 % de bits faux. Les cas où le début a été complètement raté sont rares.
>
> La **figure 4** le montre concrètement avec le pangramme. Avec M = 4, il est parfait. Avec M = 16, il y a une seule lettre fausse : « vieuw » au lieu de « vieux ». Avec M = 8, il y en a deux. Avec M = 32, le message est abîmé et tronqué.
>
> Pour **valider la méthode**, on a fait un test numérique, sans haut-parleur, où le signal ne passe pas par l'air. On obtient **25 messages exacts sur 25**. Le code est donc correct, et les erreurs des tests réels viennent bien du passage par l'air. Le récepteur reconnaît aussi automatiquement quel texte a été envoyé grâce à sa longueur. On mesure le TEB, qui compte les bits faux, et le TEC, qui compte les caractères faux. Notre principale limite est le **nombre d'essais**, surtout au-delà d'un mètre.
>
> **En conclusion**, notre modem transmet bien du texte, des chiffres et des symboles par le son. M = 32 est deux fois et demie plus rapide, mais il n'est pas fiable. **M = 4 est le meilleur compromis entre débit et fiabilité.** Comme les échecs viennent surtout de quelques notes fausses, la prochaine amélioration serait d'ajouter un **code correcteur d'erreurs**, par exemple Hamming ou Reed-Solomon, et un **code de Gray**.
>
> Merci pour votre attention, on est prêts pour vos questions.

---

## Conseils

- Montrez la figure ou la partie du poster dont vous parlez.
- Retenez trois chiffres : **73 %** pour M = 4, **0 %** pour M = 32 et **25/25** pour le test numérique.
- Les réponses aux questions probables du jury sont dans la section 8 de `SYNTHESE.md`.