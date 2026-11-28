# Spoogle

Søk etter en identifikator fra sykepengebehandlingen og se hva den henger sammen med.

## Hva appen gjør

- Bygger et tre av koblinger mellom identifikatorer: fødselsnummer, aktør-ID, organisasjonsnummer, vedtaksperiode, behandling, utbetaling, søknad, inntektsmelding og oppgave. Koblingene lagres i en egen database.
- Lar deg søke på én av disse identifikatorene og viser hele treet den hører til, med stien fra personen ned til det du søkte på.
- Har et eget webgrensesnitt (`spoogle-frontend`) for ansatte i teamet. Bare medlemmer av utvalgte AD-grupper får tilgang.
- Søkene blir auditlogget.

## Moduler

| Modul | Hva den gjør |
|---|---|
| [spoogle-backend](spoogle-backend) | Appen `spoogle`. Lytter på rapiden, lagrer koblingene og har søke-API-et. Serverer frontenden. |
| [spoogle-frontend](spoogle-frontend) | Webgrensesnittet for søk. Bygges inn i backenden. |
| [spoogle-opprydding-dev](spoogle-opprydding-dev) | Sletter testpersoner fra databasen i dev når den får `slett_person` på rapiden. |

## Integrasjoner

- **Mottar** hendelser om vedtaksperioder, behandlinger, utbetalinger, søknader og inntektsmeldinger fra Spleis på rapiden, og hendelser om oppgaver fra Spesialist.
- **Svarer** på søk over HTTP fra Speil og fra eget webgrensesnitt (Azure AD).

## Problemer med tasken npmInstall i spoogle-frontend?

En mulig fiks er å stoppe Gradle daemons: `./gradlew --stop`

## Henvendelser

Spørsmål knyttet til koden eller prosjektet kan stilles som issues her på GitHub.

Interne henvendelser kan sendes via Slack i kanalen [#sykepenger-værsågod](https://nav-it.slack.com/archives/C019637N90X).
