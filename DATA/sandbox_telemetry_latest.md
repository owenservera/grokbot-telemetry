# sandbox_telemetry_parse — 2026-12-02 00:16:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2531643 lines=5604
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5594 |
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
| `chromeBrowserPssKb` | {'int': 5594} |
| `chromeGpuPssKb` | {'int': 5594} |
| `chromeOtherPssKb` | {'int': 5594} |
| `chromeProcesses` | {'int': 5594} |
| `chromeProfiles` | {'int': 5594} |
| `chromeRendererMaxPssKb` | {'int': 5594} |
| `chromeRendererPssKb` | {'int': 5594} |
| `chromeRenderers` | {'int': 5594} |
| `chromeTabs` | {'int': 5594} |
| `chromeTabsProbedProfiles` | {'int': 5594} |
| `chromeUtilityPssKb` | {'int': 5594} |
| `desktopPssKb` | {'int': 5594} |
| `hostPssKb` | {'int': 5594} |
| `kind` | {'str': 5594} |
| `memAvailableKb` | {'int': 5594} |
| `memTotalKb` | {'int': 5594} |
| `otherPssKb` | {'int': 5594} |
| `processes` | {'int': 5594} |
| `pssFallbackProcesses` | {'int': 5594} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
