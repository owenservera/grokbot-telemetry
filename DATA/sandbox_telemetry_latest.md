# sandbox_telemetry_parse — 2026-12-02 09:26:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2711141 lines=6001
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5991 |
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
| `chromeBrowserPssKb` | {'int': 5991} |
| `chromeGpuPssKb` | {'int': 5991} |
| `chromeOtherPssKb` | {'int': 5991} |
| `chromeProcesses` | {'int': 5991} |
| `chromeProfiles` | {'int': 5991} |
| `chromeRendererMaxPssKb` | {'int': 5991} |
| `chromeRendererPssKb` | {'int': 5991} |
| `chromeRenderers` | {'int': 5991} |
| `chromeTabs` | {'int': 5991} |
| `chromeTabsProbedProfiles` | {'int': 5991} |
| `chromeUtilityPssKb` | {'int': 5991} |
| `desktopPssKb` | {'int': 5991} |
| `hostPssKb` | {'int': 5991} |
| `kind` | {'str': 5991} |
| `memAvailableKb` | {'int': 5991} |
| `memTotalKb` | {'int': 5991} |
| `otherPssKb` | {'int': 5991} |
| `processes` | {'int': 5991} |
| `pssFallbackProcesses` | {'int': 5991} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
