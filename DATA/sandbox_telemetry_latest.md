# sandbox_telemetry_parse — 2026-12-02 15:17:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2828300 lines=6260
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6250 |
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
| `chromeBrowserPssKb` | {'int': 6250} |
| `chromeGpuPssKb` | {'int': 6250} |
| `chromeOtherPssKb` | {'int': 6250} |
| `chromeProcesses` | {'int': 6250} |
| `chromeProfiles` | {'int': 6250} |
| `chromeRendererMaxPssKb` | {'int': 6250} |
| `chromeRendererPssKb` | {'int': 6250} |
| `chromeRenderers` | {'int': 6250} |
| `chromeTabs` | {'int': 6250} |
| `chromeTabsProbedProfiles` | {'int': 6250} |
| `chromeUtilityPssKb` | {'int': 6250} |
| `desktopPssKb` | {'int': 6250} |
| `hostPssKb` | {'int': 6250} |
| `kind` | {'str': 6250} |
| `memAvailableKb` | {'int': 6250} |
| `memTotalKb` | {'int': 6250} |
| `otherPssKb` | {'int': 6250} |
| `processes` | {'int': 6250} |
| `pssFallbackProcesses` | {'int': 6250} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
