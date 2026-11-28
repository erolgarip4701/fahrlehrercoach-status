# FahrlehrerCoach – externe Ausfallüberwachung

Dieser getrennte Upptime-Monitor prüft ausschließlich die öffentlichen technischen Zustandsadressen. Anwendungscode, Kunden- und Zugangsdaten gehören nicht in dieses Repository.

| Prüfung               | Adresse                                      |
| --------------------- | -------------------------------------------- |
| Webdienst             | https://fahrlehrercoach.de/health/live       |
| Datenbankbereitschaft | https://fahrlehrercoach.de/health/ready      |
| Hintergrunddienste    | https://fahrlehrercoach.de/health/operations |

Der Workflow **FahrlehrerCoach Monitoring** läuft nach Änderungen der Konfiguration, manuell und ungefähr alle fünf Minuten auf einem Standard-GitHub-Linux-Runner. Ein Lauf prüft HTTP 200 und den Antwortstatus `ok`; Resultate stehen in der Messhistorie und Störungen in Issues. GitHub-Zeitpläne sind Best Effort, keine garantierte Fünf-Minuten-Alarmzeit.

Der Monitor verwendet zwei fest an Commit-SHAs gebundene Aktionen und den kurzlebigen `GITHUB_TOKEN` mit Schreibrechten nur für Messdaten und Issues dieses Repositories. Keine dauerhaften Tokens, keine App-/VPS-Schlüssel und keine Selbständerung von Workflow-Dateien.

Die acht mitgelieferten Upptime-Vorlagenworkflows bleiben als optionale manuelle Aufgaben erhalten. Ihre automatischen Auslöser sind deaktiviert, damit weder doppelte Überwachung noch ungeprüfte automatische Workflow-Updates laufen. Vorlagen-/Versionsupdates werden bewusst über eine berechtigte Verbindung geprüft und übernommen. Die fehlgeschlagenen ersten Vorlagenläufe bleiben als Historie erhalten.

## Benachrichtigungen

Für dieses Repository **Watch → All activity** und E-Mail-Benachrichtigungen im eigenen GitHub-Konto einschalten. Störungsmeldungen werden `erolgarip4701` zugeordnet. Die tatsächliche Alarmzustellung muss mit einer als Test markierten Ausfall-/Entwarnungsprobe bestätigt werden. Eine grüne Workflow-Ausführung allein ist kein Nachweis für den E-Mail-Empfang.

Eine zusätzliche öffentliche Statuswebsite ist für die Überwachung nicht erforderlich und wird hier nicht aktiviert. Geplante Wartung über Upptime-Wartungsregeln berücksichtigen; die öffentliche App-Startseite wird wegen ihres Wartungsmodus nicht als Health-Signal verwendet.
