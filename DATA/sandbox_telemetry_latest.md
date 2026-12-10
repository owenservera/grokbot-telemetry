# sandbox_telemetry_parse — 2026-12-10 01:50:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3483029 lines=7712
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7696 |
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
| `chromeBrowserPssKb` | {'int': 7696} |
| `chromeGpuPssKb` | {'int': 7696} |
| `chromeOtherPssKb` | {'int': 7696} |
| `chromeProcesses` | {'int': 7696} |
| `chromeProfiles` | {'int': 7696} |
| `chromeRendererMaxPssKb` | {'int': 7696} |
| `chromeRendererPssKb` | {'int': 7696} |
| `chromeRenderers` | {'int': 7696} |
| `chromeTabs` | {'int': 7696} |
| `chromeTabsProbedProfiles` | {'int': 7696} |
| `chromeUtilityPssKb` | {'int': 7696} |
| `desktopPssKb` | {'int': 7696} |
| `hostPssKb` | {'int': 7696} |
| `kind` | {'str': 7696} |
| `memAvailableKb` | {'int': 7696} |
| `memTotalKb` | {'int': 7696} |
| `otherPssKb` | {'int': 7696} |
| `processes` | {'int': 7696} |
| `pssFallbackProcesses` | {'int': 7696} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
