# sandbox_telemetry_parse — 2026-12-06 23:20:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1982378 lines=4393
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4381 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 4381} |
| `chromeGpuPssKb` | {'int': 4381} |
| `chromeOtherPssKb` | {'int': 4381} |
| `chromeProcesses` | {'int': 4381} |
| `chromeProfiles` | {'int': 4381} |
| `chromeRendererMaxPssKb` | {'int': 4381} |
| `chromeRendererPssKb` | {'int': 4381} |
| `chromeRenderers` | {'int': 4381} |
| `chromeTabs` | {'int': 4381} |
| `chromeTabsProbedProfiles` | {'int': 4381} |
| `chromeUtilityPssKb` | {'int': 4381} |
| `desktopPssKb` | {'int': 4381} |
| `hostPssKb` | {'int': 4381} |
| `kind` | {'str': 4381} |
| `memAvailableKb` | {'int': 4381} |
| `memTotalKb` | {'int': 4381} |
| `otherPssKb` | {'int': 4381} |
| `processes` | {'int': 4381} |
| `pssFallbackProcesses` | {'int': 4381} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
