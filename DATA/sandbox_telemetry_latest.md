# sandbox_telemetry_parse — 2026-12-10 02:56:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3505197 lines=7761
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7745 |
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
| `chromeBrowserPssKb` | {'int': 7745} |
| `chromeGpuPssKb` | {'int': 7745} |
| `chromeOtherPssKb` | {'int': 7745} |
| `chromeProcesses` | {'int': 7745} |
| `chromeProfiles` | {'int': 7745} |
| `chromeRendererMaxPssKb` | {'int': 7745} |
| `chromeRendererPssKb` | {'int': 7745} |
| `chromeRenderers` | {'int': 7745} |
| `chromeTabs` | {'int': 7745} |
| `chromeTabsProbedProfiles` | {'int': 7745} |
| `chromeUtilityPssKb` | {'int': 7745} |
| `desktopPssKb` | {'int': 7745} |
| `hostPssKb` | {'int': 7745} |
| `kind` | {'str': 7745} |
| `memAvailableKb` | {'int': 7745} |
| `memTotalKb` | {'int': 7745} |
| `otherPssKb` | {'int': 7745} |
| `processes` | {'int': 7745} |
| `pssFallbackProcesses` | {'int': 7745} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
