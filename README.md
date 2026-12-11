# Sweden law: published court decisions

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Sweden's case law, which global-law reads at `sweden/national/caselaw/`.

Decisions published by the Swedish courts in Domstolsverket's open register of published judgments (rattspraxis.etjanst.domstol.se): Högsta domstolen (NJA), Högsta förvaltningsdomstolen (HFD, RÅ), the hovrätter (RH), Arbetsdomstolen (AD), Mark- och miljööverdomstolen, Patent- och marknadsöverdomstolen, Migrationsöverdomstolen, the kammarrätter and the other courts in the register: referat, notiser, and decisions published in full. One file per publication and one commit per publication, dated the day the decision was given. The text is the court's own published text (the referat text in the register, or the text layer of the published PDF). Protected cases (minors, family, sexual offences, health, asylum and migration, and social services) are left out. Private persons appear as the courts publish them, under initials.

Layout: `<court>/<year>/<reference>.md`, each with YAML front matter (court, date, number, url, source, case numbers, keywords, statutes).

Currently: 13,929 publications from 1981-01-13 to 2026-12-11 (78.9% of the 17,661 publications in the register); 3,744 held back as protected.
