# sandbox_telemetry_parse — 2026-12-10 02:36:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3497046 lines=7743
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7727 |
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
| `chromeBrowserPssKb` | {'int': 7727} |
| `chromeGpuPssKb` | {'int': 7727} |
| `chromeOtherPssKb` | {'int': 7727} |
| `chromeProcesses` | {'int': 7727} |
| `chromeProfiles` | {'int': 7727} |
| `chromeRendererMaxPssKb` | {'int': 7727} |
| `chromeRendererPssKb` | {'int': 7727} |
| `chromeRenderers` | {'int': 7727} |
| `chromeTabs` | {'int': 7727} |
| `chromeTabsProbedProfiles` | {'int': 7727} |
| `chromeUtilityPssKb` | {'int': 7727} |
| `desktopPssKb` | {'int': 7727} |
| `hostPssKb` | {'int': 7727} |
| `kind` | {'str': 7727} |
| `memAvailableKb` | {'int': 7727} |
| `memTotalKb` | {'int': 7727} |
| `otherPssKb` | {'int': 7727} |
| `processes` | {'int': 7727} |
| `pssFallbackProcesses` | {'int': 7727} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
