# Observability-Lab mit Prometheus, Grafana und Jaeger und Docker Compose: Metriken, eine Alerting-Regel und OpenTelemetry-Traces in einer privaten Kopie

[English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [日本語](README.ja.md) | [Deutsch](README.de.md)

[![check](https://github.com/mitsurutech/lab-observability/actions/workflows/check.yml/badge.svg)](https://github.com/mitsurutech/lab-observability/actions/workflows/check.yml)

Ein fertiges **Lab zu Monitoring und Observability** für den Unterricht, von der [MitsuruTech Learning Platform](https://mitsurutech.co.uk/de/learning), auf der Schulen und Colleges allen Lernenden eigene Datenbanken, Container und ein Terminal im Browser geben. Alle Lernenden erhalten eine eigene Kopie eines kleinen Webservers zum Beobachten, dazu **Prometheus**, das seine Metriken sammelt, und **Grafana**, das sie darstellt, bereits miteinander verbunden. Dann **schreiben sie eine Alerting-Regel** in Prometheus, legen den Server absichtlich lahm und sehen zu, wie der Alarm von pending zu firing wechselt. Das Lab eignet sich für eine erste Einführung in Monitoring, PromQL, Dashboards und Alerting in einer Einheit zu DevOps, Betrieb oder Cloud, ohne Installation und ohne Risiko für den Rechner anderer.

Es besteht aus einer einzigen `docker-compose`-Datei, `compose.yaml`, und läuft auf Ihrem eigenen Rechner genauso wie auf der Plattform, wo alle Lernenden eine private Kopie ohne Weg ins Internet erhalten.

## Was enthalten ist

| Dienst | Image | Speicher | Was er ist |
| --- | --- | --- | --- |
| `app` | [`nginx:1.27-alpine`](https://hub.docker.com/_/nginx) | 64 MB | der zu beobachtende Webserver, ausgeführt unter einem nicht privilegierten Konto (101), mit seiner Statusseite auf einem eigenen Port |
| `exporter` | [`nginx/nginx-prometheus-exporter:1.5.3`](https://hub.docker.com/r/nginx/nginx-prometheus-exporter) | 32 MB | liest die Statusseite und veröffentlicht sie als Prometheus-Metriken, etwa `nginx_up` und `nginx_http_requests_total` |
| `prometheus` | [`prom/prometheus:v3.13.4`](https://hub.docker.com/r/prom/prometheus) | 256 MB | sammelt die Metriken alle fünf Sekunden, beantwortet Fragen in PromQL und liest die Alerting-Regeln |
| `grafana` | [`grafana/grafana:13.2.4`](https://hub.docker.com/r/grafana/grafana) | 512 MB | stellt sie dar, angemeldet als die eine Person, die die Kopie nutzt, und bereits mit Prometheus verbunden |
| `jaeger` | [`jaegertracing/jaeger:2.23.0`](https://hub.docker.com/r/jaegertracing/jaeger) | 256 MB | hält von jeder Anfrage, die der Shop beantwortet, einen Trace im Speicher und stellt sie auf seiner Seite dar |
| `shop` | [`ghcr.io/mitsurutech/opentelemetry-python:1.46.2-python3.12.15@sha256:678d071400755bf8ee73432ec34f318dfe2b0261c8597a4f5ea9bc523c34c1b9`](https://github.com/mitsurutech/opentelemetry-python-image) | 64 MB | ein kleiner Webdienst, der Bestellungen abschließt; seine Spans erzeugt das OpenTelemetry-SDK und schickt sie als OTLP an Jaeger |

Das sind zusammen 1184 MB an Grenzen. Im Leerlauf brauchen die ersten vier Dienste etwa 280 MB, fast alles davon für Grafana, Jaeger und der Shop etwa 50 MB mehr; eine Kopie ist innerhalb von zwanzig Sekunden nach dem Start einsatzbereit. Beim ersten Start werden die Images heruntergeladen, das von Grafana ist das große.

Fünf der Images sind Programme von Drittanbietern, unverändert aus den eigenen öffentlichen Images der Projekte ausgeführt und auf eine Version festgelegt (nie `latest`), damit sich das Lab zwischen zwei Unterrichtsstunden nicht unter einer Klasse verändert. Das sechste, das des Shops, ist unseres: das offizielle Python-Image mit dem OpenTelemetry-SDK, aus PyPI mit geprüften Hashes installiert und öffentlich von [opentelemetry-python-image](https://github.com/mitsurutech/opentelemetry-python-image) gebaut, weil das Lab beim Start nichts installiert. In diesem Repository wird nichts gebaut. Die Konfiguration, die jedes braucht, schreibt sein eigener Entrypoint aus der Compose-Datei, sodass nichts weiter heruntergeladen werden muss.

## Auf der Plattform verwenden

Die [MitsuruTech Learning Platform](https://mitsurutech.co.uk/de/learning) gibt allen Lernenden eine eigene Kopie eines Labs, im Browser, mit einem Terminal daneben.

**Zum Ausprobieren:** Öffnen Sie die [Container-Seite](https://mitsurutech.co.uk/de/container), suchen Sie dieses Lab unter **Beispiel-Labs** und klicken Sie auf „Starten“. Zum Ausprobieren ist kein Konto nötig. Die Seite im Handbuch dazu ist [Observability-Lab](https://mitsurutech.co.uk/de/help/lab-observability), und die Lektion **Observability Basics** arbeitet es Schritt für Schritt durch.

**Um es einer Klasse als Aufgabe zu stellen:**

1. Erstellen Sie in Ihrem Modul eine Aufgabe vom Typ **Lab** und wählen Sie **In einem GitHub-Repository**.
2. Geben Sie `https://github.com/mitsurutech/lab-observability` mit dem Branch `main` an. Die Compose-Datei ist die Standarddatei, `compose.yaml`. Forken Sie das Repository zuerst, wenn Sie die Datei ändern möchten.
3. Veröffentlichen Sie. Jede Kopie der Lernenden startet von dem Commit, den Sie veröffentlicht haben, sodass eine spätere Änderung hier kein bereits gestelltes Lab verändert.
4. Schreiben Sie in die Aufgabe, was abzugeben ist (siehe [Für Lehrkräfte](#für-lehrkräfte)), und weisen Sie sie zu wie jede andere Aufgabe.

Der [Leitfaden zu Container-Labs](https://mitsurutech.co.uk/de/help/labs) im Hilfehandbuch erklärt den Rest: was in einer Compose-Datei stehen darf, wie viel Speicher eine Kopie erhält und wie eine Lehrkraft die Kopie von Lernenden öffnet, beobachtet und bewertet.

Noch kein Konto für Ihr College? [Ihr erstes Jahr ist kostenlos](https://mitsurutech.co.uk/de/pricing) für bis zu 50 Lernende, und für die [Registrierung](https://mitsurutech.co.uk/de/signup) genügt eine E-Mail-Adresse.

## Auf dem eigenen Rechner ausführen

Sie brauchen Docker mit dem Compose-Plugin. Beim ersten Start werden die Images heruntergeladen.

```bash
docker compose -f compose.yaml -f local.yaml up
```

Öffnen Sie <http://localhost:9090> für Prometheus und <http://localhost:3000> für Grafana, das keine Anmeldung braucht. Der Webserver selbst liegt auf <http://localhost:8080>, Jaeger auf <http://localhost:16686> und der Shop auf <http://localhost:8000>.

`local.yaml` veröffentlicht die Ports nur auf `127.0.0.1`, sodass das Lab von Ihrem eigenen Rechner aus erreichbar ist und von nirgendwo sonst. Beenden Sie es mit `Ctrl-C` und entfernen Sie es samt Volumes mit `docker compose -f compose.yaml -f local.yaml down -v`.

## Das Lab durcharbeiten

1. **Stellen Sie Prometheus eine Frage.** Führen Sie in Prometheus `nginx_up` und dann `rate(nginx_http_requests_total[1m])` aus. Aus einem Terminal im Netzwerk des Labs lautet dieselbe Frage `curl 'http://prometheus:9090/api/v1/query?query=nginx_up'`.
2. **Erzeugen Sie etwas Verkehr.** `curl "http://app:8080/?n=[1-300]"` sendet dreihundert Anfragen mit einem einzigen Befehl, und die Rate steigt.
3. **Stellen Sie es dar.** Öffnen Sie in Grafana **Explore** (oder bauen Sie ein Dashboard), wählen Sie die Datenquelle **Prometheus**, die bereits vorhanden ist, und führen Sie dieselbe Abfrage aus.
4. **Schreiben Sie eine Alerting-Regel.** Legen Sie mit `docker exec` (oder `docker compose exec` auf Ihrem eigenen Rechner) eine `.yml`-Datei in `/etc/prometheus/rules/` im Dienst `prometheus` ab, zum Beispiel eine Regel, deren `expr` `nginx_up == 0` und deren `for` `10s` ist. Laden Sie Prometheus dann mit `curl -X POST http://prometheus:9090/-/reload` neu und sehen Sie unter **Alerts** nach.
5. **Lösen Sie den Alarm aus.** `docker stop app` stoppt den Server. Der Alarm ist für die zehn Sekunden, die die Regel verlangt, pending und dann firing. Nach `docker start app` verschwindet er wieder.

Die Prometheus-Konfiguration (`/etc/prometheus/prometheus.yml`), Ihre Regeln und Ihre Grafana-Dashboards liegen auf benannten Volumes und überstehen es, wenn das Lab gestoppt und wieder gestartet wird. Die Messwerte werden nicht gespeichert, ein neu gestartetes Lab beginnt also mit einem leeren Graphen. Die Konfiguration wird nur beim allerersten Start geschrieben: Wenn Sie sie ändern, setzt ein Neustart sie nicht zurück.

## Traces mit Jaeger

Die beiden Dienste `shop` und `jaeger` sind für das Hochschulmodul Tracing with OpenTelemetry da; Observability Basics nutzt sie nicht. Jeder Schritt einer Bestellung ist ein Span, ein Kind des Spans der Anfrage selbst, und geht im eigenen Format von OpenTelemetry, OTLP, an Jaeger.

```bash
curl -s 'http://shop:8000/checkout?order=1001'
docker exec shop python3 last.py
```

Der erste Befehl schließt eine Bestellung ab und gibt die ID ihres Traces aus; der zweite gibt den neuesten Trace als Baum aus, zehn Spans für diese Bestellung, und der Jaeger-Link zeichnet denselben Trace. Der Code des Shops sind zwei kurze Python-Dateien in `/tmp` auf dem Dienst `shop`, aus der Compose-Datei geschrieben. Traces werden im Speicher gehalten, ein neu gestartetes Lab hat also keine. Mehr steht auf der [Handbuchseite zu diesem Lab](https://mitsurutech.co.uk/help/lab-observability).

## Für Lehrkräfte

Nichts in diesem Lab wird automatisch bewertet. Die Lernenden geben Nachweise ab, und Sie bewerten sie, so wie jedes andere Lab.

**Verlangen Sie Nachweise in zwei Teilen.** Erstens den Beleg für die Arbeit: die Regel selbst, einen Screenshot, auf dem sie auf der Alerts-Seite von Prometheus **firing** ist, und ein Grafana-Panel desselben Signals. Zweitens das Verständnis: ein oder zwei Sätze dazu, was die Regel abfragt und warum zehn Sekunden, und was eine Person in Rufbereitschaft täte, wenn der Alarm auslöst. Für eine anspruchsvollere Arbeit verlangen Sie eine zweite Regel zu einem anderen Signal, etwa der Anfragerate, und eine Erklärung, warum ein Alarm bei einem Symptom, das Nutzer bemerken würden, besser ist als ein Alarm bei jeder Zahl.

**Wo es in einen Kurs passt.** Es eignet sich für einen ersten Blick auf Monitoring, Metriken, Dashboards und Alerting in einer Einheit zu DevOps, Betrieb, Cloud oder Systemen, und für die Idee eines Exporters, mit dem Software beobachtet wird, die selbst keine Metriken veröffentlicht. Prüfen Sie den genauen Wortlaut in der Einheit Ihrer eigenen Prüfungsstelle; hier wird keine zitiert.

**Wer was sieht.** Eine Kopie ist privat für die Person, die sie gestartet hat. Ein Mitglied des Personals, das das Modul unterrichtet, kann sie öffnen, um zu sehen, was die Person getan hat, und das Öffnen der Arbeit von Lernenden wird im Zugriffsprotokoll festgehalten, das die Lernenden lesen können.

## Was in einem Lab nicht funktioniert

Das Lab hat keinen Weg ins Internet. Daher kann nichts hineingeladen werden, der Plugin-Katalog und die Update-Prüfungen von Grafana sind abgeschaltet, und ein Alarm lässt sich beobachten, aber nirgendwohin senden: Es gibt keine E-Mail und keinen Chat zur Benachrichtigung. Die Messwerte werden nicht gespeichert, wenn das Lab stoppt. Eine Regel wird mit `docker exec` in den Prometheus-Dienst geschrieben, und das Terminal des Labs auf der Plattform erlaubt das; auf einer Maschine, die den Befehl `docker` des Labs nicht anbieten kann, schreiben Sie die Regel mit Ihrem eigenen Docker.

## Fehlerbehebung

- **Die Grafana-Seite ist direkt nach dem Start leer.** Warten Sie einige Sekunden und klicken Sie erneut auf „Öffnen“: Das Lab meldet sich erst bereit, wenn Prometheus antwortet, und Grafana folgt danach.
- **Der Alarm erscheint nach dem Neuladen nie.** Eine Regeldatei mit einem Fehler lässt das Neuladen scheitern: `curl -s -X POST http://prometheus:9090/-/reload` gibt „failed to reload config“ aus, und Prometheus behält die Regeln, die es vorher hatte. Der Grund steht im Log des Dienstes (`docker logs prometheus`). Regeln werden nur aus `/etc/prometheus/rules/*.yml` gelesen.
- **Auf Ihrem eigenen Rechner ist Port 9090, 3000 oder 8080 schon belegt.** Ändern Sie die linken Zahlen in `local.yaml` und öffnen Sie stattdessen diese Ports.

## Das Lab prüfen

`test/check.sh` startet das Lab so, wie der Runner der Plattform jeden Dienst startet (alle Capabilities entfernt, `no-new-privileges`, eine Prozessgrenze, Speichergrenzen und kein Weg ins Internet), und prüft dann aus seinem Netzwerk heraus, was diese Seite verspricht: Jeder Dienst ist einsatzbereit, Prometheus fragt den Exporter ab, eine PromQL-Abfrage antwortet, Grafana ist angemeldet und seine Datenquelle funktioniert, eine auf das Volume geschriebene Regel wird pending, dann firing und verschwindet wieder, die Konfiguration und die Regel überstehen ein Stoppen und Starten, und die Bestellung 1001 hinterlässt einen Trace aus zehn Spans, den `last.py` ausgibt. Es braucht Docker und läuft bei jedem Push, das ist das Abzeichen oben.

```bash
test/check.sh
```

## Versionen und Lizenzen

[nginx](https://nginx.org) steht unter BSD-2-Clause, der [NGINX Prometheus exporter](https://github.com/nginx/nginx-prometheus-exporter), [Prometheus](https://github.com/prometheus/prometheus) und [Jaeger](https://github.com/jaegertracing/jaeger) unter Apache-2.0 und [Grafana](https://github.com/grafana/grafana) unter AGPL-3.0. Sie werden unverändert aus ihren eigenen Images ausgeführt und hier nicht verteilt. Die Images sind `nginx:1.27-alpine`, `nginx/nginx-prometheus-exporter:1.5.3`, `prom/prometheus:v3.13.4`, `grafana/grafana:13.2.4` und `jaegertracing/jaeger:2.23.0`. Das Image des Shops, `ghcr.io/mitsurutech/opentelemetry-python`, ist das offizielle Python-Image (PSF-Lizenz) mit dem [OpenTelemetry](https://github.com/open-telemetry/opentelemetry-python)-SDK (Apache-2.0); sein Repository listet jedes enthaltene Paket mit seiner Lizenz.

Die Compose-Datei, die Tests und diese Dokumentation stammen von uns und fallen unter die [Lizenz](#lizenz) unten. Die Anwendungen darin behalten die Lizenzen ihrer eigenen Projekte, oben verlinkt.

## Über uns

Erstellt von [Mitsuru Technologies](https://mitsurutech.co.uk/de) für die [MitsuruTech Learning Platform](https://mitsurutech.co.uk/de/learning): Python, Java, Go, Node, SQL und Linux im Browser für Schulen und Colleges, mit Container-Labs, aus GitHub bereitgestellten Web-Apps und Quizzen, die sich selbst bewerten. Probieren Sie Code ohne Konto im [Playground](https://mitsurutech.co.uk/de/playground) aus. Das [Hilfehandbuch](https://mitsurutech.co.uk/de/help/labs) listet alle Labs auf.

Weitere Labs vom selben Ort: [lab-juice-shop](https://github.com/mitsurutech/lab-juice-shop), [lab-dvwa](https://github.com/mitsurutech/lab-dvwa), [lab-webgoat](https://github.com/mitsurutech/lab-webgoat), [lab-mysql-phpmyadmin](https://github.com/mitsurutech/lab-mysql-phpmyadmin), [lab-git-gitea](https://github.com/mitsurutech/lab-git-gitea) und [lab-sample](https://github.com/mitsurutech/lab-sample).

## Lizenz

Dieses Werk steht unter der Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Sie dürfen es zum Lernen und Lehren weitergeben und bearbeiten, wenn Sie Mitsuru Technologies Ltd nennen, es nicht kommerziell nutzen und alles, was Sie daraus machen, unter derselben Lizenz weitergeben. Der vollständige Text steht in der Datei `LICENSE`.
