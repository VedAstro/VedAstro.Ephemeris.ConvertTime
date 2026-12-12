# VedAstro Ephemeris · Julian Day & Time Scale Conversion

Convert a civil date, a Julian day, or local solar time into the time scales used by ephemerides. Each example uses an official VedAstro SDK and runs on the public API free tier.

[Open the API builder](https://vedastro.org/Swiss-Ephemeris-Julian-Day-Time-Converter-Free-API-Builder.html) · [Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS)

## Pick a scenario

| Scenario | What it answers | What to read |
| --- | --- | --- |
| `timestamp-to-julian-day` | What Julian day should I store for this UTC observation? | Read julianDayTt or julianDayUt1 according to the time scale your application needs. |
| `julian-day-to-calendar` | What civil date corresponds to a stored Julian day? | Read the UTC calendar fields. The example uses the UT1 scale for the input. |
| `local-solar-clock` | How far apart are apparent and mean solar time in New York? | Read equationOfTimeSeconds and the two local solar time values. |

For the first scenario, the SDK calls `EphemerisConvertTime` with the following parameters. Edit [scenarios.json](scenarios.json) to try your own inputs. Times with a trailing `Z` are in UTC.

```json
{
  "time": "2000-01-01T12:00:00Z",
  "longitude": 0,
  "calendar": "Gregorian"
}
```

## Run it with an SDK

Run the commands from this repository. Replace `timestamp-to-julian-day` with any scenario name from the table. The scripts print the relevant fields from the response.

### Python

Use Python 3.10 or later. Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py timestamp-to-julian-day
```

### Node.js

Use Node.js 22 or later.

```sh
npm ci
node run.cjs timestamp-to-julian-day
```

### Java

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java timestamp-to-julian-day
```

### Go

Use Go 1.26 or later.

```sh
go mod download
go run . timestamp-to-julian-day
```

### Dart

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart timestamp-to-julian-day
```

### PHP

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php timestamp-to-julian-day
```

When running many scenarios on the free tier, pause if the API reports HTTP 429.
