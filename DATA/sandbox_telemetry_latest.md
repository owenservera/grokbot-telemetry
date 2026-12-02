# sandbox_telemetry_parse — 2026-12-02 13:23:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2784398 lines=6163
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6153 |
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
| `chromeBrowserPssKb` | {'int': 6153} |
| `chromeGpuPssKb` | {'int': 6153} |
| `chromeOtherPssKb` | {'int': 6153} |
| `chromeProcesses` | {'int': 6153} |
| `chromeProfiles` | {'int': 6153} |
| `chromeRendererMaxPssKb` | {'int': 6153} |
| `chromeRendererPssKb` | {'int': 6153} |
| `chromeRenderers` | {'int': 6153} |
| `chromeTabs` | {'int': 6153} |
| `chromeTabsProbedProfiles` | {'int': 6153} |
| `chromeUtilityPssKb` | {'int': 6153} |
| `desktopPssKb` | {'int': 6153} |
| `hostPssKb` | {'int': 6153} |
| `kind` | {'str': 6153} |
| `memAvailableKb` | {'int': 6153} |
| `memTotalKb` | {'int': 6153} |
| `otherPssKb` | {'int': 6153} |
| `processes` | {'int': 6153} |
| `pssFallbackProcesses` | {'int': 6153} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
