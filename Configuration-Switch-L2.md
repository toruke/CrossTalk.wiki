# troubleshoot, détection de port

Pour pouvoir avoir accès au switch il faut installer un pilote [ATEN](https://oemdrivers.com/usb-aten-uc232a)

Grace à ca on peut avoir accès au port COM qu'on utilisera dans PuTTY pour pouvoir accéder au switch

<img width="313" height="112" alt="image" src="https://github.com/user-attachments/assets/a3a2a087-6ac6-4d58-943d-052a545ee3e6" />

# PuTTY

Une fois le port COM visible, dans PuTTY on sélectionne Serial --> COM5 (nom du port) on laisse la vitesse tels quel et on click sur `open`

<img width="717" height="569" alt="image" src="https://github.com/user-attachments/assets/86ad34cb-8ae9-4c25-a214-23ca6d532d23" />

Lorsqu'on appuie sur open on à accès au switch

<img width="708" height="475" alt="image" src="https://github.com/user-attachments/assets/1f2d5fe8-e156-41f5-b61f-73729cc0070f" />

# Configuration du Switch L2-01

en
conf t
hostname L2-01
