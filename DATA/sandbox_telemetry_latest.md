# sandbox_telemetry_parse — 2026-12-02 06:48:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2656885 lines=5881
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5871 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5871} |
| `chromeGpuPssKb` | {'int': 5871} |
| `chromeOtherPssKb` | {'int': 5871} |
| `chromeProcesses` | {'int': 5871} |
| `chromeProfiles` | {'int': 5871} |
| `chromeRendererMaxPssKb` | {'int': 5871} |
| `chromeRendererPssKb` | {'int': 5871} |
| `chromeRenderers` | {'int': 5871} |
| `chromeTabs` | {'int': 5871} |
| `chromeTabsProbedProfiles` | {'int': 5871} |
| `chromeUtilityPssKb` | {'int': 5871} |
| `desktopPssKb` | {'int': 5871} |
| `hostPssKb` | {'int': 5871} |
| `kind` | {'str': 5871} |
| `memAvailableKb` | {'int': 5871} |
| `memTotalKb` | {'int': 5871} |
| `otherPssKb` | {'int': 5871} |
| `processes` | {'int': 5871} |
| `pssFallbackProcesses` | {'int': 5871} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
