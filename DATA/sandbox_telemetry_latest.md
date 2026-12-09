# sandbox_telemetry_parse — 2026-12-09 22:52:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3424240 lines=7582
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7566 |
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
| `chromeBrowserPssKb` | {'int': 7566} |
| `chromeGpuPssKb` | {'int': 7566} |
| `chromeOtherPssKb` | {'int': 7566} |
| `chromeProcesses` | {'int': 7566} |
| `chromeProfiles` | {'int': 7566} |
| `chromeRendererMaxPssKb` | {'int': 7566} |
| `chromeRendererPssKb` | {'int': 7566} |
| `chromeRenderers` | {'int': 7566} |
| `chromeTabs` | {'int': 7566} |
| `chromeTabsProbedProfiles` | {'int': 7566} |
| `chromeUtilityPssKb` | {'int': 7566} |
| `desktopPssKb` | {'int': 7566} |
| `hostPssKb` | {'int': 7566} |
| `kind` | {'str': 7566} |
| `memAvailableKb` | {'int': 7566} |
| `memTotalKb` | {'int': 7566} |
| `otherPssKb` | {'int': 7566} |
| `processes` | {'int': 7566} |
| `pssFallbackProcesses` | {'int': 7566} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
