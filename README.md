# Projet Hole-In-Bin - README général

## Présentation
Le projet **Hole-In-Bin** est une série d'exercices d'exploitation binaire conçus pour acquérir des compétences pratiques en matière de rétro-ingénierie, de corruption de mémoire et de débogage de bas niveau.  
Chaque niveau contient un binaire compilé (`bin`) présentant une vulnérabilité spécifique, et l'objectif est de créer une charge utile d'exploitation pour déclencher un message de réussite.

Ce fichier README fournit un **résumé général** de l'ensemble du parcours, tandis que chaque exercice dispose de son propre fichier README.md contenant les étapes détaillées et le code.

---

## Compétences et outils utilisés
- **Rétro-ingénierie** : `objdump`, `strings`, `file`.
- **Débogage** : `gdb` pour définir des points d'arrêt, inspecter la mémoire et contrôler le flux d'exécution.
- **Développement d'exploits** : lignes de code Python et scripts pour créer des charges utiles.
- **Techniques de corruption de mémoire** :
  - Débordements de tampon (basés sur la pile)
  - Redirection d'exécution de code
  - Vulnérabilités de format de chaîne
  - Exploitation de tas
  - Remplacement GOT
- **Analyse d'assemblage** : compréhension du code désassemblé pour localiser les adresses des fonctions et les variables.

---

## Résumé des exercices

## Exercise Summary

| Exercice | Message de réussite | Vulnérabilité | Techniques |
|----------|---------------------|---------------|------------|
| ex00 | "message de réussite spécifique à l'exercice" | (Détails dans le README ex00) | Exercice d'échauffement initial |
| ex01 | "message de réussite spécifique à l'exercice" | (Détails dans le README ex01) | Analyse binaire d'introduction |
| ex02 | "you have correctly modified the variable" | Débordement de tampon de pile | `struct.pack` avec décalage calculé |
| ex03 | "code flow successfully changed" | Écrasement de l'adresse de retour | Injection de l'adresse de fonction dans la charge utile |
| ex04 | "code flow successfully changed" | Débordement de tampon, décalage différent | Remplissage ajusté pour l'écrasement EIP |
| ex05 | "code flow successfully changed" | Recherche de décalage avec test de motif | Taille de charge utile modifiée |
| ex06 | "that wasn't too bad now, was it?" | Saut direct vers la fonction win dans GDB | Redirection manuelle du flux de code |
| ex07 | "you have modified the target :)" | Écriture de chaîne de format | `%n` avec adresse cible |
| ex08 | "you have modified the target :)" | Chaîne de format avancée | Remplissage calculé pour l'écriture de valeur |
| ex09 | "code execution redirected! you win" | Écriture de demi-mot avec `%hn` | Écrasement GOT/cible |
| ex10 | "level passed" | Écrasement GOT via chaîne de format | Remplissage ajusté pour l'adresse correcte |
| ex11 | "and we have a winner" | Débordement de tas | Écrasement de pointeur vers `winner()` |

---

## Comment exécuter un exercice
1. Accédez au répertoire des exercices :
```bash
   cd /opt/hole-in-bin/ex0X
```
2. Inspectez le fichier binaire :
```bash
   file bin
   strings bin
   objdump -t bin
```
3. Utilisez `gdb` pour analyser :
```bash
   gdb -q ./bin
   break main
   run
   disassemble main
```
4. Créez et exécutez votre charge utile d'exploitation (souvent avec Python) :
```bash
   python -c "print('A'*offset + address_bytes)" | ./bin
```

---

## Références aux descriptions détaillées
Chaque exercice dispose de son propre fichier README contenant les charges utiles exactes, les adresses, les décalages et des instructions étape par étape.

- [ex00 README](/ex00/README_ex00.md)
- [ex01 README](/ex01/README_ex01.md)
- [ex02 README](/ex02/README_ex02.md)
- [ex03 README](/ex03/README_ex03.md)
- [ex04 README](/ex04/README_ex04.md)
- [ex05 README](/ex05/README_ex05.md)
- [ex06 README](/ex06/README_ex06.md)
- [ex07 README](/ex07/README_ex07.md)
- [ex08 README](/ex08/README_ex08.md)
- [ex09 README](/ex09/README_ex09.md)
- [ex10 README](/ex10/README_ex10.md)
- [ex11 README](/ex11/README_ex11.md)

---

## Leçons apprises
- Commencez toujours par une **reconnaissance** : `strings`, `objdump` et `gdb` sont vos meilleurs alliés.
- Comprenez les **conventions d'appel** (x86 dans ce cas) et la disposition de la mémoire.
- De petits changements dans la taille de la charge utile ou l'endianness peuvent faire ou défaire un exploit.
- Les vulnérabilités des chaînes de format peuvent être plus polyvalentes (et délicates) que les débordements de tampon.
- L'exploitation du tas nécessite de comprendre l'allocation dynamique de mémoire et les structures liées.
- Le développement d'exploits est **itératif** : les essais, les erreurs et les ajustements sont normaux.

---

## Avertissement
Ces exercices ont été réalisés dans un **environnement de laboratoire contrôlé** à des fins éducatives uniquement.
N'essayez jamais ces techniques sur des systèmes qui ne vous appartiennent pas ou pour lesquels vous n'avez pas l'autorisation explicite de les tester.
