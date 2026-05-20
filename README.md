# LAB12_SM - Root Detection Bypass with Medusa and Frida

## 📱 Étape 1 – Vérification de l'émulateur Android

<img width="380" height="99" alt="1" src="https://github.com/user-attachments/assets/c34b6579-e75e-499d-99d1-5a3d8bfb3b50" />
<img width="866" height="174" alt="2" src="https://github.com/user-attachments/assets/b37884f9-cef6-496f-9fbb-8d420aa7ffaa" />

```bash
PS C:\Users\pc> adb devices
List of devices attached
emulator-5554    device
```

✅ **L'émulateur Android est bien détecté et prêt pour l'instrumentation.**

---

## 📥 Étape 2 – Installation de Medusa

Deux tentatives de clonage ont été effectuées :

<img width="866" height="174" alt="2" src="https://github.com/user-attachments/assets/c11893ed-8752-4e12-9731-93f60aa3031f" />

```bash
git clone https://github.com/Ch0pin/medusa.git
<img width="443" height="283" alt="4" src="https://github.com/user-attachments/assets/c9200169-6e91-4367-9858-68f9894cfc8f" />


✅ **Le bon dépôt (Ch0pin/medusa) a été cloné avec succès :**

```bash
Cloning into 'medusa'...
Receiving objects: 100% (4255/4255), 53.08 MiB | 2.5 MiB/s
```

---

## 🔍 Étape 3 – Vérification des processus via Frida

<img width="443" height="283" alt="4" src="https://github.com/user-attachments/assets/df21ecd6-a6d2-42f8-86c5-6c22af0e738a" />
<img width="722" height="207" alt="3" src="https://github.com/user-attachments/assets/0f1a087f-eb7f-4e7b-adc3-01cb97c86d8b" />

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

<img width="515" height="350" alt="5" src="https://github.com/user-attachments/assets/c85705ba-5eb3-4492-af11-4ab2017d0f2d" />
<img width="430" height="377" alt="6" src="https://github.com/user-attachments/assets/e436de48-6fb3-4743-af3f-5c43437e11ff" />

```bash
python medusa.py -p owasp.mstg.uncrackable2
```
<img width="380" height="99" alt="1" src="https://github.com/user-attachments/assets/b0d5eb9f-a882-4c2f-b058-e40f5b796e23" />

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

<img width="430" height="377" alt="6" src="https://github.com/user-attachments/assets/cc701ae7-ab8f-4e36-a96f-e1db3bd55050" />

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
<img width="463" height="23" alt="7" src="https://github.com/user-attachments/assets/304342df-83ef-4233-ac24-386f2d303149" />


```bash
(emulator-5554) medusa> run jakhar.aseem.diva
```

✅ **L'application DIVA s'ouvre et affiche son menu principal :**

<img width="194" height="361" alt="8" src="https://github.com/user-attachments/assets/21511cc4-5ba8-4a6e-9d41-fea09c4b565b" />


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
