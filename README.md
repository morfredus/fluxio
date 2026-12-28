# Fluxio

**Status: beta** · Windows 64-bit · French and English

Fluxio is a standalone Windows application for small shops such as a bar, tobacconist, lottery and betting counter or hotel. Drop in the PDFs you already have: cash-register Z reports, supplier invoices, bank statements and lottery (FDJ) statements. Fluxio reads them, shows what it understood next to the original PDF, and lets you correct anything before you validate.

Once documents are validated it reconciles them: invoices against bank debits, daily card takings against the card batches credited by the bank, cash deposits against bank deposits, and the weekly lottery settlement against the Wednesday debit. It also builds statistics: sales by family and month (with year-on-year comparison), lottery results by game, supplier spending, bank movements, VAT and profitability. It tracks commitments (loans with deferral and insurance, equipment rentals, rents), projects your cash week by week and prepares the export for your accountant.

Everything stays on your computer in a local SQLite database: no account, no cloud required.

## Download

Get the latest release from the [Releases](../../releases) page: either **`Fluxio-<version>-win64-setup.exe`** (installer, per user, no administrator rights needed) or **`Fluxio-<version>-win64-portable.zip`** (unzip anywhere and run `Fluxio.exe`, no installation). Your data stays in `%APPDATA%\Fluxio` in both cases, and is never removed by an update or an uninstall.

- PDFs added to the list but not yet validated come back in the list the next time you start Fluxio, so you do not have to import them again.
- CSV exports ask which column separator to use: comma (standard) or semicolon (French-language Excel); the choice can also be fixed in the settings.
- The left-hand list can be filtered: a "Not yet validated only" check box and a button to hide or show the "Information" documents.
- The program is **not code-signed**: Windows SmartScreen may warn on the first run.
- Your data lives in `%APPDATA%\Fluxio\fluxio.db`, outside the program folder: updating never touches it. Automatic backup, with a recommended encrypted copy on a USB drive or NAS (see the guide).
- The language (French / English) is chosen in the settings and applied at the next start.

## User guide

A short [user guide](GUIDE.md) covers getting started in 6 steps, each screen, reconciliations, exports, backups and common problems.

## License

Fluxio is licensed under the **[PolyForm Noncommercial License 1.0.0](LICENSE)**: you may use it for non-commercial purposes (personal use, study, research, charities, schools...). **Commercial use (a shop, a company) requires a commercial license** issued by the author as a file: see [LICENCE-COMMERCIALE.md](LICENCE-COMMERCIALE.md) (free, granted to a selection of shops). At start-up Fluxio asks you to install that file or to declare non-commercial use; a missing or expired license blocks nothing and loses no data. Without it, commercial use is not allowed. Third-party components keep their own licenses: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Source code

The source code is not published. It is **available on request** for non-commercial evaluation: open an issue with the "Source code request" template.

## Feedback

Use the issue templates: bug report, document read wrongly, feature request, documentation, question. **Never attach real PDFs or a real database**: hide names, IBANs and amounts.
