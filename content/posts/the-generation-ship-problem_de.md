---
title: "Das Generationenschiff-Problem"
slug: the-generation-ship-problem
lang: de
created: 2026-12-05
modified: 2026-12-05
version: 2026-12-05
authors:
  - id: david-a-renelt
    role: human
  - id: kimi-k31-pro
    role: ai
  - id: gemini-4-neon
    role: translator
  - id: dana-renelt
    role: editor
tags:
  - ki
  - softwareentwicklung
  - arbeitsablaeufe
  - zukunft
series: null
status: final
summary: "Wenn sich Modelle und Arbeitsabläufe schneller verändern, als Projekte fertig werden, schützt auch ein früher Start nicht davor, überholt zu werden. Die Arbeit muss so organisiert sein, dass sie sich während der Fahrt umbauen lässt."
---

# Das Generationenschiff-Problem

*by David A. Renelt (Human) and Kimi K3.1 Pro (AI)*

<!-- mb:block preset=player kind=audio -->
[Diesen Artikel anhören](tts/the-generation-ship-problem_de_2026-12-05.mp3)
<!-- mb:/block -->

<!-- mb:block preset=image:hero kind=image -->
![Ein graues Schiff wird während der Fahrt umgebaut, während ein elegantes bernsteinfarbenes Schiff es überholt](images/the-generation-ship-problem_hero.webp)
<!-- mb:/block -->

Ich baue gerade an einem System, das menschliche Arbeit mit KI in naher Zukunft neu ordnen soll. Wenn ich alles umsetze, was mir vorschwebt, dauert es vermutlich noch einmal sechs Monate. Bis dahin werden die Modelle besser sein als heute. Vielleicht hat sich bis dahin sogar verändert, wie Menschen einer Maschine mitteilen, was sie wollen – und woran sie merken, dass sie verstanden wurden. Worum es bei dem Werkzeug im Einzelnen geht, spielt hier keine Rolle. Interessanter ist die seltsame Zeitfalle, in der man beim Bauen plötzlich steckt.

In der Science-Fiction gibt es dafür ein altes Bild: das Generationenschiff. Ein Raumschiff, das so lange zu einem fernen Stern unterwegs ist, dass nicht seine ursprüngliche Besatzung ankommt, sondern erst deren Enkel. Es schleppt nicht bloß Technik durch das All, sondern eine komplette Vermutung darüber, wie man in ein paar Jahrhunderten leben und arbeiten wird. Noch unangenehmer ist die bekannte Pointe des Motivs: Während das erste Schiff tapfer durchs Dunkel kriecht, baut man zu Hause einen besseren Antrieb, schickt ein zweites Schiff hinterher – und die Spätstarter sind längst am Ziel und haben ausgepackt, bevor die Pioniere überhaupt in den Orbit einschwenken.

Software kannte dieses Problem schon immer, nur im Taschenformat. Anforderungen wanderten, Bibliotheken veralteten, Plattformen kippten weg. Neu ist, dass die Zeitskala zusammengebrochen ist. Heute reichen sechs Monate, damit das wichtigste Werkzeug und die stillen Annahmen über den Arbeitsalltag eines Projekts museal wirken. Wer später anfängt, bekommt nicht nur stärkere Modelle und frischere Vorbilder, sondern auch unsere Umwege gratis mitgeliefert. Einfach abzuwarten löst das Dilemma allerdings nicht, denn ein noch besserer Antrieb ist immer schon in Sicht. Wer auf das endgültige Schiff wartet, verlässt nie den Hafen.

## Vom Code zum Wunsch

Wie schnell der Boden wandert, merke ich an meiner eigenen Arbeit. Mehr als dreißig Jahre lang habe ich selbst programmiert. Das Bauen war dabei selten bloße Ausführung, sondern meistens der Ort, an dem ich überhaupt erst herausfand, was ich eigentlich wollte. Code hat eine trockene Art, unscharfe Ideen so lange zu quälen, bis sie ihre versteckten Entscheidungen und Widersprüche zugeben.

Seit ungefähr einem halben Jahr habe ich keine einzige Zeile Code mehr geschrieben – und auch keine mehr gelesen. Ich formuliere Ziele. Ein Modell macht daraus eine Spezifikation, mehrere andere zerpflücken und schärfen sie. Danach bauen ein oder zwei Modelle das System, manchmal mit einem weiteren Modell, das die Arbeit koordiniert. Worüber ich mit den Maschinen tatsächlich noch rede, ist fast immer dieselbe Frage: Woran erkennen wir, ob das Ergebnis wirklich erfüllt, wofür wir es gebaut haben?

Auf den Kern reduziert, besteht mein Beitrag inzwischen aus einem Wunsch. Das klingt bescheidener, als es ist. Zum Wunsch gehört nicht nur der erste Satz, sondern vor allem das Urteil, woran man echte Erfüllung von einer überzeugenden Attrappe unterscheidet. Modelle schlagen bereitwillig Tests vor; ich beurteile, ob bestandene Tests auch etwas bedeuten.

Das ist nicht bloß schnelleres Programmieren, sondern ein anderes Handwerk. Mein Anteil ähnelt nun Softwareentwicklung im ordnenden Sinn: Ziele setzen, Grenzen ziehen, Spezifikationen prüfen, Nachweise verlangen. Die eigentliche Programmierarbeit passiert irgendwo in der Maschine, innerhalb dieses Rahmens.

Und genau hier liegt eine leise Falle. Die übliche Warnung lautet, Programmierer würden überflüssig. Mindestens so riskant ist es, diese neue, ordnende Rolle für sicheres Festland zu halten. Es gibt keinen Grund anzunehmen, dass Modelle höflich vor Spezifikationen, Testentwürfen oder der Klärung von Zielen stehen bleiben. Auch die Softwareentwicklung könnte am Ende nur eine Zwischenstation sein.

## Motoren lassen sich tauschen

Zumindest ein Teil des Generationenschiff-Problems ist harmloser, als er wirkt: die Implementierung selbst. Wenn morgen ein besseres Modell erscheint, lässt sich der Code neu erzeugen. Wer ihn ohnehin weder schreibt noch liest, entwickelt erstaunlich wenig Hang, ihn wie Familiensilber zu hüten. Mit ordentlichen Tests und einer sauberen Beschreibung dessen, was das System leisten soll, ist ein Neuaufbau oft billiger als die liebevolle Pflege jeder alten Entscheidung im Maschinenraum.

Kostenlos ist das natürlich nicht. Laufende Systeme sammeln mit der Zeit Verhalten, unangenehme Randfälle, Integrationen und schwer erkauftes Wissen, das selten vollständig in irgendeiner Beschreibung landet. Sichtbaren Code neu zu gießen ist nicht dasselbe, wie all die blauen Flecken mitzunehmen, aus denen er entstanden ist. Trotzdem bleibt technische Veralterung ein fassbares Problem: alten Motor raus, neuen rein, Schiff prüfen. Unangenehmer ist die Möglichkeit, dass sich unterwegs nicht der Motor überholt hat, sondern das Ziel.

## Die Organisation steckt in der Software

Software erledigt nicht bloß Aufgaben. Sie friert Vorstellungen davon ein, wie Arbeit organisiert sein soll. Eine Anfrage wandert von Schreibtisch zu Schreibtisch; jemand verfasst ein Dokument, jemand anders tippt die Angaben in ein System, eine dritte Person genehmigt, eine vierte erhält eine Nachricht, und am Ende verdichtet ein Bericht den ganzen Vorgang für eine Besprechung.

Im Augenblick wird KI an fast jede Station dieser Kette geschraubt. Sie schreibt Dokumente, liest Dokumente, fasst Besprechungen zusammen, bereitet Genehmigungen vor und erzeugt gleich das nächste Dokument über den Ablauf. Manches davon hilft tatsächlich. Manches ist einfach eine beeindruckend aufwendige Methode, den alten Lärm in höherer Auflösung zu konservieren.

Ich muss dafür nicht auf andere zeigen. Ich habe selbst einen Dokumenteneditor gebaut und dazu MD-Blocks, eine Markdown-Erweiterung, mit der Menschen das Layout im Griff behalten und Maschinen den Inhalt sauber lesen können. Ich halte das weiterhin für eine gute Lösung dieser Aufgabe. Genau deshalb ist die nächste Frage so unbequem: Wofür brauchen wir das Dokument überhaupt?

Meistens ist ein Dokument eine Verdichtung dessen, was jemand weiß, damit ein anderer genug davon wieder zusammensetzen kann, um zu handeln. Verdichtung ist an sich nichts Schlechtes, im Gegenteil. Den eigenen Kopf ungefiltert auf dem Tisch des Kollegen auszuleeren wäre weder möglich noch zumutbar. Schief geht es erst, wenn dieselbe Sache immer wieder verdichtet, zusammengefasst, umformatiert und neu ausgelegt wird. Bei jedem Durchgang bröckelt etwas weg, und bald entstehen ganze Arbeitsabläufe nur noch dafür, die entstandenen Schäden zu suchen und zu kitten.

Inzwischen erzeugen Maschinen diese Verdichtungen, und andere Maschinen schälen den Inhalt am anderen Ende mühsam wieder heraus. Irgendwann wird es weniger interessant, den Briefumschlag zu perfektionieren, als sich zu fragen, warum man sich überhaupt noch Briefe schreibt.

Vielleicht sollten Absicht, Fakten, Entscheidungen und Nachweise den beständigen Kern bilden. Dokumente entstehen daraus nur noch als Ansichten, sobald ein Mensch etwas lesen, unterschreiben, ablegen oder anfechten muss. Das Dokument wäre dann nicht mehr der Behälter der Arbeit, sondern eine Projektion ihres Zustands.

Natürlich verschwindet damit nicht jedes Dokument und nicht jede Genehmigung. Manche Verfahren tragen rechtliche Pflichten oder halten fest, wer wofür geradesteht. Und manchmal ist das Verdichten selbst erst der Moment, in dem ein Gedanke klar wird. Aber ein Ablauf hat nicht schon deshalb Bestandsschutz, weil irgendeine Software ihn einmal sauber abgebildet hat.

## Umbau während der Fahrt

Lösen sich die Annahmen über gute Arbeit auf, während man noch baut, hilft ein klügeres Modell vor allem dabei, das falsche System schneller fertigzustellen. Wenn überhaupt etwas trägt, dann die Trennung zwischen Kern und Oberfläche. Chatfenster, Dokumente, Spezifikationen, Übersichten und erzeugte Oberflächen dürfen nicht unlösbar mit dem Kern verschweißt sein. Absicht, Einigung, Ausführung und Nachweis müssen bestehen bleiben, auch wenn die Ein- und Ausgabeflächen rundherum ausgetauscht werden. Das Schiff muss sich während der Fahrt umbauen lassen.

Eine Versicherung gegen die Zukunft ist das nicht. Diese Haltung verrät weder, welche Oberfläche wir in einem Jahr bevorzugen werden, noch hält sie jemanden davon ab, später mit einem schlüssigeren Entwurf vorbeizuziehen. Sie schützt nicht einmal die eigene Architektur vor der Einsicht, die sie überflüssig macht.

Trotzdem hat der frühe Start einen Vorteil, der im Gedankenspiel gern übersehen wird: Die Fahrt selbst erzeugt Wissen, das man im Trockendock nicht bekommt. Viele Abkürzungen der späteren, eleganteren Schiffe wurden von denen bezahlt, die zuerst ins Ungewisse gestartet sind. Und manchmal ist das schnellere Schiff, das einen am Ende überholt, schlicht das eigene nächste.

Wenn jeder Ausgangspunkt nur vorläufig ist, gewinnt nicht mehr allein, wer als Erster ablegt, sondern wer umbauen kann, ohne anzuhalten. Gegen die Zukunft lässt sich dieses Projekt nicht abdichten. Aber wir müssen den heutigen Arbeitsablauf nicht wie unantastbare Fracht behandeln, die unversehrt am Ziel ankommen muss.

Den Wunsch behalten. Den Nachweis behalten. Und Platz im Rumpf lassen.
