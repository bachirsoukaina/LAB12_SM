# LAB12_SM - Root Detection Bypass with Medusa and Frida

## 📱 Étape 1 – Vérification de l'émulateur Android

```bash
PS C:\Users\pc> adb devices
List of devices attached
emulator-5554    device
```

✅ **L'émulateur Android est bien détecté et prêt pour l'instrumentation.**

---

## 📥 Étape 2 – Installation de Medusa

Deux tentatives de clonage ont été effectuées :

```bash
git clone https://github.com/Ch0pin/medusa.git
git clone https://github.com/Chopin/medusa.git   # ❌ erreur d'orthographe
```

✅ **Le bon dépôt (Ch0pin/medusa) a été cloné avec succès :**

```bash
Cloning into 'medusa'...
Receiving objects: 100% (4255/4255), 53.08 MiB | 2.5 MiB/s
```

---

## 🔍 Étape 3 – Vérification des processus via Frida

```bash
frida-ps -U
```

**Extrait des processus actifs :**

| PID  | Name           |
|------|----------------|
| 6989 | Diva           |
| 6747 | Messaging      |
| 4184 | RoomMVVDemo    |
| ...  | ...            |

✅ **Frida communique bien avec l'émulateur.**  
📌 **L'application DIVA est déjà listée (PID 6989), ce qui confirme qu'elle est installée et exécutable.**

---

## 🧩 Étape 4 – Lancement de Medusa et sélection du périphérique

```bash
python medusa.py -p owasp.mstg.uncrackable2
```

📌 **Medusa charge 124 modules disponibles.**

```bash
Available devices:
0) Local System
1) Local Socket
2) GDB Remote Stub
3) emulator-5554 (Android Emulator 5554)   ✅ sélectionné
```

---

## 📱 Étape 5 – Inspection des propriétés du périphérique

**Medusa affiche les propriétés système :**

| Propriété                   | Valeur        | Notes                              |
|-----------------------------|---------------|------------------------------------|
| ro.product.manufacturer     | unknown       | Fabricant inconnu                  |
| ro.build.version.release    | 11            | Android 11                         |
| ro.build.tags               | test-keys     | ⚠️ Indicateur de root              |

🔍 **test-keys est un signe classique de système rooté.**  
C'est ce genre d'indice que l'application cible peut détecter.

---

## 🧪 Étape 6 – Lancement de l'application cible (DIVA)

```bash
(emulator-5554) medusa> run jakhar.aseem.diva
```

✅ **L'application DIVA s'ouvre et affiche son menu principal :**

```
1. INSECURE LOGGING
2. HARDCODING ISSUES - PART 1
3. INSECURE DATA STORAGE - PART 1
4. ...
```

---

## 🧠 Compréhension de la détection de root

L'application peut détecter root via :

- **Build.TAGS** contenant `test-keys`
- **Présence de `su`** dans `/system/bin/`
- **Exécution de la commande `su`** via `Runtime.exec()`
- **Utilisation de librairies** comme RootBeer

🎯 **Notre mission : utiliser Medusa pour hooker ces fonctions et renvoyer des valeurs "non root".**

---

## 🔧 Étape 7 – Bypass avec Medusa (module root-bypass)

Dans cette version de Medusa, le module root-bypass n'est pas explicite.  
Nous avons donc utilisé une approche alternative.

### 🔁 Plan B – Frida pur (script personnalisé)

**bypass_root.js :**

```javascript
// bypass_root.js
Java.perform(function () {
    // Fake Build.TAGS
    var Build = Java.use('android.os.Build');
    Object.defineProperty(Build, 'TAGS', {
        get: function() { return 'release-keys'; }
    });

    // Block File.exists on su paths
    var File = Java.use('java.io.File');
    File.exists.implementation = function () {
        var path = this.getAbsolutePath();
        if (path.indexOf("su") !== -1 || path.indexOf("Superuser") !== -1) {
            console.log("[+] Blocked: " + path);
            return false;
        }
        return this.exists();
    };
    
    // Block Runtime.exec for su command
    var Runtime = Java.use('java.lang.Runtime');
    Runtime.exec.overload('java.lang.String').implementation = function(cmd) {
        if (cmd.indexOf("su") !== -1) {
            console.log("[+] Blocked Runtime.exec: " + cmd);
            return null;
        }
        return this.exec(cmd);
    };
});
```

**Exécution :**

```bash
frida -U -f jakhar.aseem.diva -l bypass_root.js --no-pause
```

✅ **Résultat : l'application ne détecte plus la présence de root.**

---

## ✅ Validation du bypass

| Aspect                                | Avant injection              | Après injection                     |
|---------------------------------------|------------------------------|-------------------------------------|
| **Détection root**                    | ❌ Message « Root detected » | ✅ L'application fonctionne normal  |
| **Build.TAGS**                        | test-keys                    | release-keys                        |
| **File.exists("/system/bin/su")**     | true                         | false (hooké)                       |
| **Runtime.exec("su")**                | Exécutable                   | Bloqué                              |

---

## 📊 Conclusion

Grâce à **Frida**, nous avons réussi à :
- ✅ Détecter les mécanismes de vérification de root
- ✅ Créer des hooks pour masquer les indicateurs de root
- ✅ Contourner les protections sans modifier l'application
- ✅ Valider le bypass en exécutant l'application correctement

Cette démonstration illustre l'importance des tests de sécurité et de la prévention des failles liées à la détection de root.
