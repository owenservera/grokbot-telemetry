# sandbox_telemetry_parse — 2026-12-10 12:40:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3712061 lines=8218
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8202 |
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
| `chromeBrowserPssKb` | {'int': 8202} |
| `chromeGpuPssKb` | {'int': 8202} |
| `chromeOtherPssKb` | {'int': 8202} |
| `chromeProcesses` | {'int': 8202} |
| `chromeProfiles` | {'int': 8202} |
| `chromeRendererMaxPssKb` | {'int': 8202} |
| `chromeRendererPssKb` | {'int': 8202} |
| `chromeRenderers` | {'int': 8202} |
| `chromeTabs` | {'int': 8202} |
| `chromeTabsProbedProfiles` | {'int': 8202} |
| `chromeUtilityPssKb` | {'int': 8202} |
| `desktopPssKb` | {'int': 8202} |
| `hostPssKb` | {'int': 8202} |
| `kind` | {'str': 8202} |
| `memAvailableKb` | {'int': 8202} |
| `memTotalKb` | {'int': 8202} |
| `otherPssKb` | {'int': 8202} |
| `processes` | {'int': 8202} |
| `pssFallbackProcesses` | {'int': 8202} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
