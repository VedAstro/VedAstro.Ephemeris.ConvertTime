# ⏱️ Astronomical Time Converter · VedAstro Ephemeris

Convert between UTC, Julian day, TT, UT1, and local solar time. Includes runnable VedAstro SDK examples for timestamps and calendar conversions.

[**Try the live API builder ↗**](https://vedastro.org/Swiss-Ephemeris-Julian-Day-Time-Converter-Free-API-Builder.html) · [Explore the sky ↗](https://vedastro.org/Swiss-Ephemeris-Sky-Explorer.html) · [Run an SDK example](#-run-an-example)

[![The same instant shown as TT and UT1 Julian days, plus their difference in seconds](./docs/example.png)](https://vedastro.org/Swiss-Ephemeris-Julian-Day-Time-Converter-Free-API-Builder.html)

## Worked example

**What Julian day should I store for this UTC observation?**

Open the live builder, paste this into **Request JSON**, and run the request. You can try it without an API key.

```json
{
  "time": "2000-01-01T12:00:00Z",
  "longitude": 0,
  "calendar": "Gregorian"
}
```

The same instant is **JD 2451545.000743 TT** and **JD 2451545.000004 UT1**, with **ΔT ≈ 63.83 seconds**.

<details>
<summary>See the API response excerpt</summary>

Values are rounded for readability.

```json
{
  "julianDayTt": 2451545.00074287,
  "julianDayUt1": 2451545.00000411,
  "deltaTSeconds": 63.82891494
}
```

</details>

## Why does one instant have several Julian dates?

A Julian date is a continuous count of days with a fractional part. Its time scale matters. UT1 follows Earth’s rotation, while Terrestrial Time (TT) provides a uniform scale for ephemeris calculations. Delta T expresses TT minus UT1 in seconds. [Swiss Ephemeris calendar and time-scale conversions](https://www.astro.com/swisseph/swephprg.htm#date-and-time-conversion-functions).

### Matching two observation logs

Give the converter a UTC timestamp and keep the scale label beside each returned Julian date. When importing a catalog that already supplies a Julian date, select its published scale first. This lets an observatory compare records of the same event without mistaking a time-scale offset for an error in the prediction.

## 🚀 Run an example

Clone this repo, then run either set of commands from its root. The examples use the official SDKs and work on the public free tier. Pick any scenario name from the list below.

**Python 3.10+** · Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py timestamp-to-julian-day
```

**Node.js 22+**

```sh
npm ci
node run.cjs timestamp-to-julian-day
```

The same scenarios also run in [Java, Go, Dart, and PHP](#-more-sdks).

## 🎯 Pick a scenario

1. **What Julian day should I store for this UTC observation?**
   Run `timestamp-to-julian-day`. Read julianDayTt or julianDayUt1 according to the time scale your application needs.

2. **What civil date corresponds to a stored Julian day?**
   Run `julian-day-to-calendar`. Read the UTC calendar fields. The example uses the UT1 scale for the input.

3. **How far apart are apparent and mean solar time in New York?**
   Run `local-solar-clock`. Read equationOfTimeSeconds and the two local solar time values.

4. **What calendar fields does the same instant have in the Julian calendar?**
   Run `gregorian-instant-in-julian-calendar`. Compare utc with the Gregorian example. The Julian day stays tied to the same instant.

5. **What are the local mean and apparent solar times in Tokyo?**
   Run `solar-clock-in-tokyo`. Compare the local values with New York at the same UTC time.

Edit the inputs and output fields in [scenarios.json](./scenarios.json) to make a scenario your own. A trailing `Z` in a timestamp means UTC.

## 🧰 More SDKs

<details>
<summary>Java</summary>

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java timestamp-to-julian-day
```

</details>

<details>
<summary>Go</summary>

Use Go 1.26 or later.

```sh
go mod download
go run . timestamp-to-julian-day
```

</details>

<details>
<summary>Dart</summary>

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart timestamp-to-julian-day
```

</details>

<details>
<summary>PHP</summary>

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php timestamp-to-julian-day
```

</details>

If you hit the free-tier limit while trying several examples, wait a minute and run the next one.

[Browse all Ephemeris repos from the Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS) · [MIT license](./LICENSE)

Free API requests are rate limited. For projects that need unlimited calls, VedAstro offers an optional **$1/month plan**. [Developer API pricing](https://vedastro.org/Developer-API-Pricing.html)
