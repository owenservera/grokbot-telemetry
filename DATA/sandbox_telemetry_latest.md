# sandbox_telemetry_parse — 2026-12-02 14:19:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2802030 lines=6202
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6192 |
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
| `chromeBrowserPssKb` | {'int': 6192} |
| `chromeGpuPssKb` | {'int': 6192} |
| `chromeOtherPssKb` | {'int': 6192} |
| `chromeProcesses` | {'int': 6192} |
| `chromeProfiles` | {'int': 6192} |
| `chromeRendererMaxPssKb` | {'int': 6192} |
| `chromeRendererPssKb` | {'int': 6192} |
| `chromeRenderers` | {'int': 6192} |
| `chromeTabs` | {'int': 6192} |
| `chromeTabsProbedProfiles` | {'int': 6192} |
| `chromeUtilityPssKb` | {'int': 6192} |
| `desktopPssKb` | {'int': 6192} |
| `hostPssKb` | {'int': 6192} |
| `kind` | {'str': 6192} |
| `memAvailableKb` | {'int': 6192} |
| `memTotalKb` | {'int': 6192} |
| `otherPssKb` | {'int': 6192} |
| `processes` | {'int': 6192} |
| `pssFallbackProcesses` | {'int': 6192} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
