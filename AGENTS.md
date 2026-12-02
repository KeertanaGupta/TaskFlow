<!-- vibeshield:security-rules:begin -->
## Security rules learned by VibeShield

These rules come from vulnerabilities that were confirmed and fixed in this repository.
Follow them when writing or changing code. (This section is managed by VibeShield;
edit outside the markers.)

1. **Keep mongoose on a patched version** (CWE-1321): Keep `mongoose` at version 9.11.4 or later; do not downgrade it or pin a vulnerable version. Prefer the latest patch release when adding dependencies.
   - Upgraded after osv-scanner reported known advisories.
2. **Keep vite on a patched version** (CWE-22): Keep `vite` at version 8.3.3 or later; do not downgrade it or pin a vulnerable version. Prefer the latest patch release when adding dependencies.
   - Upgraded after osv-scanner reported known advisories.
<!-- vibeshield:security-rules:end -->
