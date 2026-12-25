# Older changes
## 1.10.0 (2026-05-29)

- More translations added

## 1.9.3 (2026-05-29)

- Translation issues resolved

## 1.9.2 (2026-05-26)

- Fix: Prevent crash on network errors by safely handling axios exceptions…
- Issues E0036 & E5050 resolved

## 1.9.1 (2026-05-22)

- Fix: Prevent crash on network errors by safely handling axios exceptions & Remove unused main1.js backup file

## 1.9.0 (2026-05-03)
- (copilot) Adapter requires node.js >= 22 now

## 1.8.1 (2026-04-06)

- "Reference month for annual consumption (1–12)" edited

[Older changelogs can be found there](CHANGELOG_OLD.md)## License

MIT License

Copyright (c) 2025-2026 Daniel Luginbühl <webmaster@ltspiceusers.ch>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 1.8.0 (2026-04-05)

- Yearly Oil usage by reference month added

## 1.7.0 (2026-01-28)

- Better Admin menu

[Older changelogs can be found there](CHANGELOG_OLD.md)## License
MIT License

Copyright (c) 2025-2026 Daniel Luginbühl <webmaster@ltspiceusers.ch>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 1.6.0 (2026-01-07)

- LowBattery flag added

## 1.5.0 (2025-09-25)

- added "save jsonData.json" & set string to "---" if "false" received
- json filenames in lowerCamelCase format
- new translations
- removed duplicate "save oilUsage.json"

## 1.4.7 (2025-09-19)

- More explicit function names
- If received boolean instead number, set it to 0

## 1.4.6 (2025-09-14)

- Axios dependency updated

## 1.4.5 (2025-08-29)

- Depends updated

## 1.4.4 (2025-06-21)

- README.md & README-de.md corrected

## 1.4.3 (2025-06-21)

- io-package.json > admin set to >=7.4.10

## 1.4.2 (2025-06-17)

- Bug fix jsonConfig.json : xs,sm, md, ...

## 1.4.1 (2025-06-17)

- Bug fix jsonConfig.json : size removed

## 1.4.0 (2025-06-17)

- OilUsage (Oil consumption per month) added

## 1.3.5 (2024-08-08)

js-controller dependency updated

## 1.3.3 (2024-06-04)

Fix: no error if CalculatedRemaining is empty and mqtt is active

## 1.3.2 (2024-06-04)

Error intercepted for:
- RemainsUntilCombined no data found
- CalculatedRemaining is empty

## 1.3.1 (2024-03-24)

- CalculatedRemaining json data point for eCharts added

## 1.3.0 (2024-03-24)

- New README.md
- CalculatedRemaining data points removed

## 1.2.0 (2024-03-16)

- CalculatedRemaining data points renamed to "Today+XXXX Days"
- Limited to 52 data points
- Option for save CalculatedRemaining json

## 1.1.0 (2024-03-09)

- Superfluous logging function removed

## 1.0.1-alpha.0 (2024-03-08)

- Repo new triggering

## 1.0.0 (2024-03-08)

- Initial release for tests
