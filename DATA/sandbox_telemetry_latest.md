# sandbox_telemetry_parse — 2026-12-10 12:50:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3714325 lines=8223
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8207 |
| `egress_tunnel` | 11 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 8207} |
| `chromeGpuPssKb` | {'int': 8207} |
| `chromeOtherPssKb` | {'int': 8207} |
| `chromeProcesses` | {'int': 8207} |
| `chromeProfiles` | {'int': 8207} |
| `chromeRendererMaxPssKb` | {'int': 8207} |
| `chromeRendererPssKb` | {'int': 8207} |
| `chromeRenderers` | {'int': 8207} |
| `chromeTabs` | {'int': 8207} |
| `chromeTabsProbedProfiles` | {'int': 8207} |
| `chromeUtilityPssKb` | {'int': 8207} |
| `desktopPssKb` | {'int': 8207} |
| `hostPssKb` | {'int': 8207} |
| `kind` | {'str': 8207} |
| `memAvailableKb` | {'int': 8207} |
| `memTotalKb` | {'int': 8207} |
| `otherPssKb` | {'int': 8207} |
| `processes` | {'int': 8207} |
| `pssFallbackProcesses` | {'int': 8207} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
