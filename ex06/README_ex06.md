# ex06 — Forcer le chemin vers la réussite avec GDB

## Objectif
Ce niveau est terminé lorsque le programme affiche :
```
Ce n'était pas si difficile, n'est-ce pas ?
```
Nous y sommes parvenus en **forçant l'exécution** vers le site d'impression de réussite dans `main` à l'aide de GDB.

> Il s'agit d'une solution assistée par débogueur (également appelée « patch de flux de contrôle »). Elle démontre le contrôle de l'exécution même sans connaître les entrées exactes prévues.

---

## Résumé rapide (ce que nous avons fait)
1. Nous avons désassemblé `main` et localisé le bloc de base qui **charge la chaîne de réussite**, puis appelle `puts@plt`.
2. Nous avons défini un point d'arrêt à l'adresse d'appel `puts`.
3. Nous avons exécuté le programme avec des arguments de remplacement afin qu'il atteigne `main` proprement.
4. Nous avons **sauter** à l'instruction *avant* l'appel `puts` afin que l'argument de chaîne soit correctement configuré, puis nous avons laissé `puts` afficher le message de réussite.

Vous verrez souvent une **erreur de segmentation après** — c'est normal, car nous avons contourné le flux de contrôle normal et l'état de la pile.

---

## Étapes de reproduction

### 1) Lancer GDB
```bash
gdb -q ./bin
(gdb) set disassembly-flavor intel
```

### 2) Interrompre au niveau du site d'appel `puts`
À partir du désassemblage, nous avons vu un `movl $<success_str_addr>, (%esp)` suivi d'un `call puts@plt`.  
Dans ce binaire, l'appel se trouvait à l'emplacement suivant :
```
0x08048935: call 0x08048790 <puts@plt>
```
Nous nous arrêtons donc à cet endroit :
```gdb
(gdb) break *0x08048935
```

### 3) Exécuter avec des arguments courts
Le programme alloue/copie trois chaînes argv, donc donnez-lui trois chaînes courtes :
```gdb
(gdb) run a a a
```

### 4) Passez à l'instruction qui prépare l'argument puts
Juste avant `call puts@plt`, il y a un `movl $<success_str_addr>, (%esp)` qui place la chaîne de réussite dans la pile comme premier argument de `puts`.  
Passez à cette instruction afin que l'argument soit correctement défini. Dans notre exécution, il s'agissait de :

```
0x08048864:  movl  $0x0804ac27,(%esp)   # adresse de « ce n'était pas si mal, n'est-ce pas ? »
```
Exécutez :

```gdb
(gdb) jump *0x08048864
```

### 5) Observez le message de réussite.
L'exécution se poursuit dans `puts` et affiche :
```
that wasn't too bad now, was it?
```
Un **SIGSEGV** subséquent est normal ici, car nous avons ignoré le flux de contrôle prévu et corrompu l'état attendu.

---

## Pourquoi cela fonctionne
- `puts` prend son premier argument à `[esp]` sur i386.  
- L'instruction `movl $SUCCESS_STR,(%esp)` charge le pointeur de chaîne C correct sur la pile.  
- Le saut vers cette instruction garantit que **le bon paramètre** est en place lorsque `puts@plt` est exécuté ensuite.

---

## Remarques et alternatives
- **Saut plus propre :** vous pouvez également utiliser `b *<movl_addr>`, `run`, puis `ni` (étape) dans l'appel `call` suivant pour imprimer sans saut immédiat.
- **Appel direct :** `call puts((char*)0x0804ac27)` fonctionne également à partir de GDB, mais le saut à travers les instructions réelles imite mieux le chemin du programme.
- **Chemin prévu :** vous pouvez toujours inverser les vérifications d'entrée (par exemple, via des points d'arrêt `strcmp`) pour découvrir les valeurs argv appropriées et résoudre le problème « naturellement ».

---

## Récapitulatif des commandes
```gdb
gdb -q ./bin
(gdb) set disassembly-flavor intel
(gdb) break *0x08048935
(gdb) run a a a
(gdb) jump *0x08048864
# Sortie : that wasn't too bad now, was it?
# (Un SIGSEGV est attendu après cette méthode.)
```

**Statut :** ✅ Message de réussite affiché via un flux contrôlé dans GDB.
