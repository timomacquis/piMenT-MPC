# πMenT 0.3.2 — mode d'emploi

πMenT a quatre pages. Chaque potentiomètre a son Q-Link : toucher un potentiomètre amène sa banque, A ou B. Les boutons se règlent à l'écran.

Au lancement, πMenT s'ouvre sur le preset INIT, un son simple pour partir de zéro.

## OSC / MIX

![Page OSC / MIX](images/osc.png)

**OSC 1 et OSC 2**

- WAVE choisit l'onde dans une liste.
- OCTAVE 1 se règle en touchant les cinq voyants, OCTAVE 2 avec son potentiomètre.
- SEMITONE et DETUNE décalent l'oscillateur 2, TUNE accorde l'instrument.
- PULSE WIDTH n'agit que sur deux ondes : il fixe la largeur de PULSE, et dose le mouvement de PWM.

![Liste des ondes](images/wave-menu.png)

**WHEELS, GLIDE et vélocité**

- BEND règle l'étendue de la molette de pitch, MOD la quantité de vibrato de la molette de modulation.
- MODE choisit le type de glide, TIME sa durée. AUTO ne glisse que sur les notes liées, GLISSANDO avance par demi-tons.
- VEL TO AMP et VEL TO FILTER dosent l'effet de la force de frappe.

![Modes de glide](images/glide-menu.png)

**MIX**

- OVERDRIVE pousse le signal dans le filtre.
- UNISON empile les quatre voix sur la même note et les répartit en stéréo. La valeur affichée est l'écart de désaccord. Il marche en MONO, en DUO et avec l'arpège, mais n'a pas d'effet en 4 voix.

## FILTER / ENV

![Page FILTER / ENV](images/filter.png)

**LFO**

- Le bouton du haut choisit la forme (liste page PLAY), SYNC cale RATE sur le tempo.
- TO FILTER et TO PITCH envoient le LFO vers la coupure et la hauteur, dans les deux sens.
- FADE IN fait entrer l'effet progressivement.

**FILTER**

- LP, BP ou HP. CUTOFF règle la coupure, SEPARATION écarte les deux moitiés du filtre.
- ENVELOPE dose l'enveloppe du filtre, dans les deux sens. KEY TRACK fait suivre le clavier.

**ENVELOPES AND TRIGGERING**

- Une rangée pour le volume (AMP), une pour le filtre (FILTER). Les deux se règlent aussi au doigt, en bas de l'écran.
- Quand SUSTAIN du filtre est à zéro, son RELEASE devient DELAY : l'enveloppe démarre après ce délai.
- TRIGGER : SINGLE garde l'enveloppe en cours quand les notes sont liées, MULTI la relance à chaque note.
- VOICES : MONO, DUO (une note par oscillateur) ou quatre voix.
- ARP lance l'arpège.

**LATCH**

- Avec l'arpège, les notes continuent quand on lâche.
- Sans l'arpège, la note reste tenue : idéal pour un drone. Une nouvelle touche la remplace, et couper LATCH la relâche. LATCH tient aussi deux notes en DUO et un accord en quatre voix.

## HARMONICS

![HARMONICS, oscillateur 1](images/harmonics.png)

Choisir OSC 1 ou OSC 2, puis dessiner les 24 harmoniques au doigt. Le résultat s'entend quand WAVE est sur HARMONICS.

- SAW, SQUARE et ORGAN donnent un point de départ. RAND tire au hasard, CLEAR efface, COPY copie vers l'autre oscillateur. Tous, sauf COPY, passent l'oscillateur sur HARMONICS.
- La colonne encadrée est celle que règlent LEVEL et la grosse molette. On la choisit au doigt ou avec HARMONIC.
- En banque A, les Q-Links règlent huit harmoniques à la fois : le groupe de la colonne choisie.

![HARMONICS, oscillateur 2](images/harmonics-osc2.png)

## PLAY

![Page PLAY](images/play.png)

Le LFO en grand, les voix, le glide et l'arpège.

**Formes du LFO**

![Formes du LFO](images/lfo-menu.png)

FILTER ENV reprend l'enveloppe du filtre, KEYBOARD suit la note jouée, RANDOM tire des valeurs au hasard.

**Arpège**

![Modes de l'arpège](images/arp-menu.png)

- RATE : la vitesse, toujours calée sur le tempo.
- OCTAVES : l'étendue.
- GATE : la longueur des notes.
- SWING : le décalage d'un pas sur deux.
