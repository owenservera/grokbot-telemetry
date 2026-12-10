# sandbox_telemetry_parse — 2026-12-10 15:14:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3763696 lines=8332
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8316 |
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
| `chromeBrowserPssKb` | {'int': 8316} |
| `chromeGpuPssKb` | {'int': 8316} |
| `chromeOtherPssKb` | {'int': 8316} |
| `chromeProcesses` | {'int': 8316} |
| `chromeProfiles` | {'int': 8316} |
| `chromeRendererMaxPssKb` | {'int': 8316} |
| `chromeRendererPssKb` | {'int': 8316} |
| `chromeRenderers` | {'int': 8316} |
| `chromeTabs` | {'int': 8316} |
| `chromeTabsProbedProfiles` | {'int': 8316} |
| `chromeUtilityPssKb` | {'int': 8316} |
| `desktopPssKb` | {'int': 8316} |
| `hostPssKb` | {'int': 8316} |
| `kind` | {'str': 8316} |
| `memAvailableKb` | {'int': 8316} |
| `memTotalKb` | {'int': 8316} |
| `otherPssKb` | {'int': 8316} |
| `processes` | {'int': 8316} |
| `pssFallbackProcesses` | {'int': 8316} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
