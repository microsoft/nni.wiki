This page tracks minor or unconfirmed problems which are not suitable to open an issue.

- `dltsTrialConfig.ts` uses absolute path in `import`, which should not work.
- When test UT pipeline with Ubuntu 20.04, Python interpreter crashed during SMAC UT.
- `nnictl` is not informative enough on error, for example when `nnictl install` failed it does not show the reason.
- Hyperband raise warning.