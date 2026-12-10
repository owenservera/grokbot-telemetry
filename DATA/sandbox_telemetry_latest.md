# sandbox_telemetry_parse — 2026-12-11 00:03:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3943644 lines=8731
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8713 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8713} |
| `chromeGpuPssKb` | {'int': 8713} |
| `chromeOtherPssKb` | {'int': 8713} |
| `chromeProcesses` | {'int': 8713} |
| `chromeProfiles` | {'int': 8713} |
| `chromeRendererMaxPssKb` | {'int': 8713} |
| `chromeRendererPssKb` | {'int': 8713} |
| `chromeRenderers` | {'int': 8713} |
| `chromeTabs` | {'int': 8713} |
| `chromeTabsProbedProfiles` | {'int': 8713} |
| `chromeUtilityPssKb` | {'int': 8713} |
| `desktopPssKb` | {'int': 8713} |
| `hostPssKb` | {'int': 8713} |
| `kind` | {'str': 8713} |
| `memAvailableKb` | {'int': 8713} |
| `memTotalKb` | {'int': 8713} |
| `otherPssKb` | {'int': 8713} |
| `processes` | {'int': 8713} |
| `pssFallbackProcesses` | {'int': 8713} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
