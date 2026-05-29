# LAB 15 : Analyse Dynamique Android — Inspection TLS/HTTPS et Gestion du SSL Pinning

## 1. Objectif du lab

Ce laboratoire a pour objectif de mettre en place une analyse dynamique du trafic réseau d’applications Android afin de comprendre :

* la configuration d’un proxy d’interception avec Burp Suite ;
* l’installation d’un certificat CA utilisateur sur Android ;
* l’inspection de trafic HTTP et HTTPS ;
* la différence entre une simple interception HTTPS et un vrai cas de SSL Pinning ;
* l’utilisation de Frida pour contourner certaines protections de validation TLS ;
* les limites d’un script universel face aux protections avancées comme Certificate Transparency, WebView ou le pinning natif.

Le travail a été réalisé dans un environnement de laboratoire autorisé, avec un émulateur Android et des applications de test vulnérables ou prévues pour l’apprentissage.

---

## 2. Environnement utilisé

| Élément                          | Valeur observée                                               |
| -------------------------------- | ------------------------------------------------------------- |
| Système hôte                     | Windows + PowerShell                                          |
| Appareil Android                 | Android Emulator 5556                                         |
| Architecture émulateur           | x86                                                           |
| Proxy                            | Burp Suite                                                    |
| Port proxy                       | 8080                                                          |
| Adresse proxy depuis l’émulateur | `10.0.2.2:8080`                                               |
| Instrumentation                  | Frida 17.9.1                                                  |
| Applications testées             | `com.android.insecurebankv2`, `tech.httptoolkit.pinning_demo` |

---

## 3. Configuration du proxy Burp Suite

La première étape consiste à rediriger le trafic de l’émulateur Android vers Burp Suite.

Commandes utilisées :

```powershell
cd "$env:LOCALAPPDATA\Android\Sdk\platform-tools"
.\adb.exe devices
.\adb.exe shell settings put global http_proxy 10.0.2.2:8080
```

La commande `adb devices` confirme que l’émulateur est bien connecté. Ensuite, le proxy global Android est configuré vers `10.0.2.2:8080`, qui représente l’adresse de la machine hôte vue depuis l’émulateur Android.

<img width="945" height="89" alt="image" src="https://github.com/user-attachments/assets/1849158f-df63-4a91-9f00-583e48d4173a" />


---

## 4. Installation du certificat CA de Burp

Pour intercepter du trafic HTTPS, il ne suffit pas de configurer le proxy. Il faut aussi installer le certificat CA de Burp dans l’émulateur Android.

Le certificat a été téléchargé depuis le navigateur Android via :

```text
http://burp
```

Le fichier apparaît ensuite dans le dossier `Downloads`.

<img width="452" height="947" alt="image" src="https://github.com/user-attachments/assets/fda499d4-3627-48d2-b00b-62769951942a" />


Lors de l’installation, Android demande un nom pour le certificat. Le certificat est installé pour l’usage :

```text
VPN and apps
```
<img width="455" height="952" alt="image" src="https://github.com/user-attachments/assets/377ae04c-9843-4470-b42c-86343f477144" />


Après installation, le certificat apparaît dans les identifiants utilisateur Android.

<img width="442" height="952" alt="image" src="https://github.com/user-attachments/assets/97ac3241-c27a-422c-b2cb-f720a9c09bca" />


Cette étape valide que l’émulateur accepte maintenant le certificat CA utilisateur de Burp pour le trafic HTTPS compatible.

---

## 5. Premier test : interception HTTP avec InsecureBankv2

L’application `InsecureBankv2` a d’abord été utilisée pour vérifier que Burp intercepte bien le trafic applicatif.

Package utilisé :

```text
com.android.insecurebankv2
```

Commande Frida utilisée :

```powershell
frida -U -f com.android.insecurebankv2 -l .\sslpin_bypass_universal.js
```

<img width="945" height="210" alt="image" src="https://github.com/user-attachments/assets/e371d665-0b29-4a98-81c2-0b446c4ae126" />


La console Frida montre :

```text
[+] SSL Pinning bypass script loaded
[-] OkHttp3 CertificatePinner not found
```

Ce résultat signifie que le script a bien été injecté, mais que l’application ne charge pas la classe `okhttp3.CertificatePinner`. Ce n’est pas une erreur bloquante : cela indique simplement que cette application n’utilise pas OkHttp3 pour ce test.

Dans Burp Suite, une requête de login a été interceptée :

<img width="945" height="653" alt="image" src="https://github.com/user-attachments/assets/8aa00f93-bd18-48df-98e0-4cd4dcb46122" />


Une autre requête montre clairement l’envoi de paramètres `username` et `password` dans le corps de la requête :

<img width="945" height="656" alt="image" src="https://github.com/user-attachments/assets/81618efc-fda6-4e0d-82e0-4ab5b974d79b" />


Analyse :

```text
POST /login HTTP/1.1
Host: 8.8.8.8:8888
Content-Type: application/x-www-form-urlencoded
```

Cette preuve montre que le proxy fonctionne. Cependant, l’URL est en `http://` et non en `https://`. Donc ce cas ne démontre pas un SSL Pinning : il montre plutôt une faiblesse de sécurité, car les identifiants transitent en clair.

Recommandation : une application réelle ne doit jamais transmettre des identifiants en HTTP. Les échanges sensibles doivent utiliser HTTPS avec une validation TLS correcte.

---

## 6. Validation de l’interception HTTPS avec Chrome

Pour confirmer que le certificat CA Burp est bien accepté, un test HTTPS a été réalisé avec Chrome depuis l’émulateur vers :

```text
https://example.com
```

Burp affiche bien la requête HTTPS déchiffrée :

<img width="945" height="47" alt="image" src="https://github.com/user-attachments/assets/ebb5220e-0474-4377-a7a6-55e347315f2c" />


Ce test confirme :

* que le proxy Android est bien configuré ;
* que le certificat CA de Burp est installé ;
* que Burp peut inspecter le trafic HTTPS lorsque l’application accepte les CA utilisateur.

---

## 7. Application dédiée au SSL Pinning : HTTP Toolkit Pinning Demo

Pour tester réellement le SSL Pinning, l’application `HTTP Toolkit SSL Pinning Demo` a été utilisée.

Package :

```text
tech.httptoolkit.pinning_demo
```

Une version ancienne compatible avec l’émulateur x86 a été utilisée, car les versions récentes contiennent des bibliothèques natives Flutter ARM incompatibles avec l’émulateur x86.

### 7.1 État initial avant bypass

Avant l’injection Frida, les tests de l’application échouent majoritairement. L’application affiche plusieurs boutons rouges.

<img width="447" height="952" alt="image" src="https://github.com/user-attachments/assets/db8527f7-6fa6-4189-b618-105464626b81" />


Le message observé est :

```text
java.lang.Error: Unrecognized cert hash.
```

Cela signifie que l’application détecte que le certificat présenté n’est pas celui attendu. C’est le comportement normal d’une application qui applique du SSL Pinning ou une validation stricte du certificat.

---

## 8. Injection du script universel Frida

Commande utilisée :

```powershell
frida -U -f tech.httptoolkit.pinning_demo -l .\sslpin_bypass_universal.js
```

Après injection, plusieurs tests deviennent verts.

<img width="444" height="949" alt="image" src="https://github.com/user-attachments/assets/7e7bcf04-2d53-4508-a1f6-a4b89b406c51" />


La console Frida confirme le chargement du script et l’exécution des hooks :

<img width="945" height="408" alt="image" src="https://github.com/user-attachments/assets/f43f78b8-fcc6-46d1-9f08-f8700ae6269e" />


Traces importantes :

```text
[+] SSL Pinning bypass script loaded
[+] Conscrypt checkTrustedRecursive bypassed for: null
[+] SSLContext.init bypassed
```

### Explication du script `sslpin_bypass_universal.js`

Le script universel sert à contourner plusieurs mécanismes Java courants de validation TLS.

Il cible principalement :

| Élément hooké                                                      | Rôle                                                          |
| ------------------------------------------------------------------ | ------------------------------------------------------------- |
| `javax.net.ssl.SSLContext.init`                                    | Remplace les TrustManagers utilisés par l’application         |
| `javax.net.ssl.X509TrustManager`                                   | Crée un TrustManager personnalisé qui accepte les certificats |
| `com.android.org.conscrypt.TrustManagerImpl.checkTrustedRecursive` | Contourne la validation Conscrypt moderne                     |
| `com.android.org.conscrypt.TrustManagerImpl.verifyChain`           | Retourne une chaîne de certificats acceptée                   |
| `okhttp3.CertificatePinner.check`                                  | Tente de neutraliser le pinning OkHttp                        |
| `android.webkit.WebViewClient.onReceivedSslError`                  | Tente d’autoriser les erreurs SSL dans une WebView            |

Résultat : les tests basés sur `SSLContext`, Conscrypt, Network Security Config, Volley et TrustKit sont passés avec succès.

---

## 9. Observation du trafic HTTPS dans Burp

Après l’injection Frida, Burp Suite affiche plusieurs requêtes HTTPS liées aux tests de l’application.

Exemples de domaines observés :

```text
https://sha256.badssl.com
https://ecc384.badssl.com
https://amisusing.httptoolkit...
```

<img width="945" height="117" alt="image" src="https://github.com/user-attachments/assets/2bd55a47-919c-463e-8306-1f4deb159b4f" />


Une réponse HTTPS vers `ecc384.badssl.com` est visible dans Burp avec un code HTTP 200.

<img width="945" height="659" alt="image" src="https://github.com/user-attachments/assets/51020906-02e7-4740-bac2-0aca31961cb4" />


Ce résultat confirme que l’inspection TLS/HTTPS est fonctionnelle et que certaines protections de pinning ont été neutralisées.

---

## 10. Variante OkHttp / Retrofit

Certains tests restaient rouges après le script universel, notamment :

```text
OKHTTP PINNED REQUEST
```

Un script complémentaire a donc été ajouté pour renforcer le bypass OkHttp.

Commande combinée utilisée :

```powershell
frida -U -f tech.httptoolkit.pinning_demo -l .\sslpin_bypass_universal.js -l .\sslpin_extra_okhttp.js
```

<img width="945" height="157" alt="image" src="https://github.com/user-attachments/assets/c208d406-078a-4cfe-a632-b11e19a301fe" />



La console affiche ensuite les hooks OkHttp :


<img width="945" height="442" alt="image" src="https://github.com/user-attachments/assets/9eadf694-a1be-42bb-9233-37c79bcb67e9" />


Traces importantes :

```text
[+] OkHttp hooks installed
[+] OkHttp HostnameVerifier hooks installed
[+] OkHttp HostnameVerifier.verify bypassed
[+] OkHttp4 check$okhttp bypassed
```

### Explication du script `sslpin_extra_okhttp.js`

Ce script complète le script universel. Il cible plus précisément OkHttp et certaines variantes utilisées par OkHttp 4.

Il hooke notamment :

| Élément hooké                                    | Rôle                                            |
| ------------------------------------------------ | ----------------------------------------------- |
| `okhttp3.CertificatePinner.check`                | Désactive la vérification du certificat épinglé |
| `okhttp3.CertificatePinner.check$okhttp`         | Couvre certaines variantes internes d’OkHttp 4  |
| `okhttp3.internal.tls.OkHostnameVerifier.verify` | Force la validation du nom d’hôte               |

Le script utilise aussi une boucle de réessai, car certaines classes OkHttp ne sont chargées qu’après le clic sur le bouton de test.

Après l’ajout de ce script, le bouton `OKHTTP PINNED REQUEST` devient vert.


<img width="455" height="919" alt="image" src="https://github.com/user-attachments/assets/cc6994cb-eaa7-4c89-8641-ad84158af35b" />


---

## 11. Résultats finaux des tests SSL Pinning Demo

| Test dans l’application       | Résultat observé | Interprétation                                                |
| ----------------------------- | ---------------- | ------------------------------------------------------------- |
| `UNPINNED REQUEST`            | Vert             | Requête non pinnée interceptée avec succès                    |
| `UNPINNED WEBVIEW REQUEST`    | Rouge            | Cas WebView non couvert totalement                            |
| `CONFIG-PINNED REQUEST`       | Vert             | Bypass réussi via configuration réseau / TrustManager         |
| `CONTEXT-PINNED REQUEST`      | Vert             | Bypass réussi via `SSLContext`                                |
| `OKHTTP PINNED REQUEST`       | Vert             | Bypass réussi après ajout du hook OkHttp                      |
| `VOLLEY PINNED REQUEST`       | Vert             | Bypass réussi                                                 |
| `TRUSTKIT PINNED REQUEST`     | Vert             | Bypass réussi                                                 |
| `APPMATTUS CT REQUEST`        | Rouge            | Protection Certificate Transparency non totalement contournée |
| `APPMATTUS+OKHTTP CT REQUEST` | Rouge            | CT + OkHttp nécessite un hook plus spécifique                 |
| `APPMATTUS+RAW TLS CT`        | Vert             | Bypass réussi pour ce cas Raw TLS CT                          |
| `APPMATTUS+WEBVIEW CT`        | Rouge            | CT + WebView non couvert totalement                           |
| `RAW CUSTOM-PINNED REQUEST`   | Rouge            | Pinning custom nécessitant une analyse plus ciblée            |

Ces résultats montrent qu’un script universel ne couvre pas tous les cas. Chaque technologie peut nécessiter une approche différente.

---

## 12. Cas avancé : pinning natif BoringSSL / OpenSSL

Pour analyser les cas où la validation TLS est faite dans une bibliothèque native, une étape de traçage a été réalisée avec `frida-trace`.

Commande utilisée :

```powershell
frida-trace -U -f tech.httptoolkit.pinning_demo -i "SSL_*" -i "X509_*"
```


<img width="945" height="111" alt="image" src="https://github.com/user-attachments/assets/7522934e-a626-4a8e-8786-8cdf17216f4c" />


Frida génère automatiquement des handlers pour plusieurs fonctions TLS, par exemple :

```text
SSL_CTX_set_default_verify_paths
SSL_CTX_set_timeout
SSL_CTX_set_msg_callback_arg
```

Pendant l’exécution, plusieurs fonctions natives liées à SSL/X509 apparaissent.


<img width="945" height="1015" alt="image" src="https://github.com/user-attachments/assets/a074a688-f3b7-4d0a-b656-22170153ff7e" />


Exemples observés :

```text
SSL_in_init()
SSL_get_cipher_by_value()
SSL_CIPHER_get_max_version()
SSL_get_peer_certificates()
X509_NAME_ENTRY_free()
X509_NAME_oneline()
```

### Explication du script `sslpin_bypass_native.js`

Le script `sslpin_bypass_native.js` a pour objectif de traiter les cas où l’application ne fait pas la validation TLS uniquement dans le code Java, mais dans une bibliothèque native comme BoringSSL ou OpenSSL.

Principe du script :

| Fonction native ciblée      | Valeur forcée         | Objectif                                                          |
| --------------------------- | --------------------- | ----------------------------------------------------------------- |
| `SSL_get_verify_result`     | `0`                   | Retourner `X509_V_OK`, c’est-à-dire certificat valide             |
| `X509_verify_cert`          | `1`                   | Forcer le succès de la vérification X509                          |
| `SSL_set_custom_verify`     | callback personnalisé | Remplacer un callback de vérification par un callback qui accepte |
| `SSL_CTX_set_custom_verify` | callback personnalisé | Même objectif au niveau du contexte SSL                           |

Une première version du script a généré une erreur de compatibilité avec Frida 17 :

```text
TypeError: not a function
```

Cette erreur provient de l’usage d’une fonction d’API Frida non disponible dans cette version. La correction consiste à rechercher les symboles avec une méthode compatible, par exemple via `Process.findModuleByName`, `enumerateExports` ou `Module.findGlobalExportByName`.

Dans ce lab, l’étape native est surtout utilisée comme démonstration avancée. Les tests encore rouges correspondent principalement à des cas Certificate Transparency, WebView ou pinning custom qui demandent des hooks plus ciblés.

---

## 13. Explication des scripts utilisés

### 13.1 `sslpin_bypass_universal.js`

Rôle : bypass général des validations TLS Java.

Ce script est utilisé pour neutraliser les contrôles classiques effectués par les API Android standards. Il est efficace contre une grande partie des applications qui utilisent `TrustManager`, `SSLContext`, Conscrypt, Volley ou TrustKit.

Résultat observé : plusieurs boutons deviennent verts et Burp affiche des requêtes HTTPS.

### 13.2 `sslpin_extra_okhttp.js`

Rôle : bypass spécifique OkHttp / Retrofit.

Ce script est nécessaire lorsque l’application utilise `okhttp3.CertificatePinner`. Le script force les méthodes de vérification d’OkHttp à retourner un résultat accepté.

Résultat observé : le bouton `OKHTTP PINNED REQUEST` devient vert après l’ajout de ce script.

### 13.3 `webview_bypass_all.js`

Rôle : tentative de bypass pour les applications basées sur WebView.

Ce script cible :

```text
android.webkit.WebViewClient.onReceivedSslError
android.webkit.SslErrorHandler.cancel
```

L’objectif est d’appeler `handler.proceed()` au lieu de bloquer la navigation lors d’une erreur TLS.

Dans ce lab, certains cas WebView restent rouges, ce qui montre que la WebView peut être combinée avec d’autres mécanismes comme Certificate Transparency.

### 13.4 `sslpin_bypass_native.js`

Rôle : tentative avancée de bypass natif.

Ce script cible les fonctions exportées par les bibliothèques natives SSL/TLS. Il est utile lorsque le pinning n’est pas réalisé dans le code Java, mais directement dans une librairie `.so`.

Dans ce lab, cette partie sert surtout à montrer la méthode d’analyse avancée avec `frida-trace`.

---

## 14. Difficultés rencontrées

### 14.1 InsecureBankv2 utilise HTTP

L’application `InsecureBankv2` a bien permis de vérifier l’interception réseau, mais elle utilise une requête :

```text
http://8.8.8.8:8888/login
```

Elle n’est donc pas suffisante pour démontrer un SSL Pinning, car il n’y a pas de TLS dans cette requête.

### 14.2 Incompatibilité d’architecture APK / émulateur

Les versions récentes de `HTTP Toolkit Pinning Demo` contiennent des bibliothèques Flutter ARM. L’émulateur utilisé étant x86, l’application peut crasher avec une erreur de type :

```text
libflutter.so has unexpected e_machine: 40 (EM_ARM)
```

Solution appliquée : utiliser une version plus ancienne de l’APK compatible avec l’émulateur x86.

### 14.3 Tous les tests ne deviennent pas verts

Certains tests restent rouges malgré les hooks Frida. Cela est attendu, car ils utilisent des protections plus avancées :

* Certificate Transparency ;
* WebView combinée à une validation personnalisée ;
* pinning custom ;
* validation native.

---

## 15. Nettoyage après le lab

Après les tests, il est recommandé de supprimer la configuration proxy afin d’éviter des problèmes de connexion sur l’émulateur.

```powershell
cd "$env:LOCALAPPDATA\Android\Sdk\platform-tools"
.\adb.exe shell settings put global http_proxy :0
.\adb.exe reverse --remove-all
```

Vérification :

```powershell
.\adb.exe shell settings get global http_proxy
```

---

## 16. Conclusion

Ce lab a permis de mettre en place une chaîne complète d’analyse dynamique Android :

1. configuration du proxy Burp Suite ;
2. installation du certificat CA utilisateur ;
3. validation de l’interception HTTP ;
4. validation de l’interception HTTPS ;
5. injection Frida dans une application cible ;
6. bypass de plusieurs mécanismes de SSL Pinning ;
7. comparaison entre pinning Java, OkHttp, Conscrypt, WebView, Certificate Transparency et pinning natif.

Les résultats montrent que :

* Burp intercepte correctement le trafic HTTP/HTTPS ;
* Frida permet de contourner plusieurs protections TLS Java ;
* le hook OkHttp est nécessaire pour les applications utilisant `CertificatePinner` ;
* certains mécanismes avancés nécessitent des hooks spécialisés ;
* les tests restés rouges ne sont pas un échec du lab, mais une preuve que toutes les protections ne se contournent pas avec un seul script universel.

Ce travail démontre l’importance d’une défense en profondeur côté Android : HTTPS seul ne suffit pas, et le SSL Pinning doit être correctement implémenté, idéalement avec une logique robuste et difficile à contourner dynamiquement.
