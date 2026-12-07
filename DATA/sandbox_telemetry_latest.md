# sandbox_telemetry_parse — 2026-12-07 05:26:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2101015 lines=4655
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4643 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 4643} |
| `chromeGpuPssKb` | {'int': 4643} |
| `chromeOtherPssKb` | {'int': 4643} |
| `chromeProcesses` | {'int': 4643} |
| `chromeProfiles` | {'int': 4643} |
| `chromeRendererMaxPssKb` | {'int': 4643} |
| `chromeRendererPssKb` | {'int': 4643} |
| `chromeRenderers` | {'int': 4643} |
| `chromeTabs` | {'int': 4643} |
| `chromeTabsProbedProfiles` | {'int': 4643} |
| `chromeUtilityPssKb` | {'int': 4643} |
| `desktopPssKb` | {'int': 4643} |
| `hostPssKb` | {'int': 4643} |
| `kind` | {'str': 4643} |
| `memAvailableKb` | {'int': 4643} |
| `memTotalKb` | {'int': 4643} |
| `otherPssKb` | {'int': 4643} |
| `processes` | {'int': 4643} |
| `pssFallbackProcesses` | {'int': 4643} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
