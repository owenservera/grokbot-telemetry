# sandbox_telemetry_parse — 2026-12-10 03:34:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3522379 lines=7799
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7783 |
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
| `chromeBrowserPssKb` | {'int': 7783} |
| `chromeGpuPssKb` | {'int': 7783} |
| `chromeOtherPssKb` | {'int': 7783} |
| `chromeProcesses` | {'int': 7783} |
| `chromeProfiles` | {'int': 7783} |
| `chromeRendererMaxPssKb` | {'int': 7783} |
| `chromeRendererPssKb` | {'int': 7783} |
| `chromeRenderers` | {'int': 7783} |
| `chromeTabs` | {'int': 7783} |
| `chromeTabsProbedProfiles` | {'int': 7783} |
| `chromeUtilityPssKb` | {'int': 7783} |
| `desktopPssKb` | {'int': 7783} |
| `hostPssKb` | {'int': 7783} |
| `kind` | {'str': 7783} |
| `memAvailableKb` | {'int': 7783} |
| `memTotalKb` | {'int': 7783} |
| `otherPssKb` | {'int': 7783} |
| `processes` | {'int': 7783} |
| `pssFallbackProcesses` | {'int': 7783} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
