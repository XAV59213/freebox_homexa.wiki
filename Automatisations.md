# Automatisations

Idées prêtes à adapter dans Home Assistant :
- Sirène ou bip d’alarme sur le Freebox Player (`freebox_homexa://sound/alarme_sirene`)
- Sonnerie courte sur le port FXS ou les combinés DECT
- Notification mobile sur appel manqué (`freebox_homexa_missed_call`) ou nouveau message vocal
- Coupure programmée du Wi-Fi
- Enregistrement TV via `freebox_homexa.record`

*Conseil :* ajoutez `not_from: [unavailable, unknown]` sur vos déclencheurs `state` pour éviter un déclenchement lors d’un redémarrage de la box.

- 📄 **Exemples YAML complets :** [`docs/Automatisations.md`](https://github.com/XAV59213/freebox_homexa/blob/main/docs/Automatisations.md)
- 📖 **Guide sur la vitrine :** [Guide utilisateur Freebox Homexa](https://xav59213.github.io/forumdomotique/sujets/4008-guide-utilisateur-freebox-homexa-de-linstallation-a-lutilisation-v28824/messages.html)
