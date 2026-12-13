# OpenBand Apps

[Open the gallery](https://gericke98.github.io/openband-apps/#apps) to try wearable rules in a browser. No account or wearable is required. Simulation assumes the displayed permissions. It never installs firmware, accesses live sensors or vibrates a device.

## Join the first 20 developer testers

[Try the run-only alert](https://gericke98.github.io/openband-apps/#pilot). Find a cadence threshold that gives you one alert while running and none while walking. Download the app and import it into the gallery to customize it further.

[Share feedback](https://github.com/gericke98/openband-apps/issues/new?template=developer-pilot.yml) even if you could not finish. What would you build, and what got in your way? Submissions are public and require a GitHub account. Please keep personal data and private recordings out of the report.

## Build your first app

On the [OpenBand home page](https://gericke98.github.io/openband-apps/), move the cadence slider and choose **Build an app**. Your selected threshold carries over to a new fork. Select **Simulate** and download the app JSON to keep it.

Interested in a developer kit? [Join the hardware waitlist](https://github.com/gericke98/openband-apps/issues/1) by adding a public 👍 to the opening post. A GitHub account is required for the waitlist. Subscribe separately for notifications. The kit is in development and there is no payment or reservation.

## Try an app

1. Choose **Running cadence → Fork & edit**. Simulate the default rule.
2. Change the threshold from 160 to 180 steps per minute. Run the simulation again. The original fires once and the edited version stays quiet.
3. Choose **Download app** to keep the title, rule and parent ID. **Save to gallery** lasts only until the page reloads. **Download rule** exports just the rule.

The synthetic circuit includes 46 minutes at rest, a seven-minute walk, six minutes of running and another seven-minute walk. A five-minute cooldown can block a repeated request. Results are software tests only.

## Contribute an app

Fork this repository. Add the complete downloaded app object to the entries array in [apps.json](apps.json) and open a pull request changing only that file. Use your own nonpersonal title. A new app needs its own stable program ID. Preserve it for revisions. Keep parentAppId for forks. Never include sensor recordings, personal information or credentials. Only contribute work you have permission to share.

Run `node validate.mjs` with Node 22.12+ or 24 to validate the catalog and simulate every app. No dependency installation is required. Serve the directory locally with `python3 -m http.server 8000 --bind 127.0.0.1` and visit http://127.0.0.1:8000/ to review the browser experience.

Maintainers should review changes, check permissions and simulate each new rule before merging. The site serves the default branch. Changes to apps.json require no site rebuild. Imported metadata and attribution are unverified.

## Load a specific version

Open a public gallery app or catalog JSON file on GitHub and press **Y** to get a permalink to the commit. Paste the full link into **Load from GitHub**. Use simple file names with letters, digits, dots, hyphens and underscores. Branch and tag URLs are rejected. The commit identifies the version of the data. The currently loaded simulator evaluates it.

This site contains static browser assets and a bundled validation command. The same OpenBand sandbox handles simulation in both. The Zod dependency notice is in THIRD_PARTY.txt. No public registry account, automatic updates from third-party repositories or cloud storage is required.
