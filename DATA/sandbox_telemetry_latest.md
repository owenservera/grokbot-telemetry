# sandbox_telemetry_parse — 2026-12-01 03:01:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2140311 lines=4737
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4729 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 4729} |
| `chromeGpuPssKb` | {'int': 4729} |
| `chromeOtherPssKb` | {'int': 4729} |
| `chromeProcesses` | {'int': 4729} |
| `chromeProfiles` | {'int': 4729} |
| `chromeRendererMaxPssKb` | {'int': 4729} |
| `chromeRendererPssKb` | {'int': 4729} |
| `chromeRenderers` | {'int': 4729} |
| `chromeTabs` | {'int': 4729} |
| `chromeTabsProbedProfiles` | {'int': 4729} |
| `chromeUtilityPssKb` | {'int': 4729} |
| `desktopPssKb` | {'int': 4729} |
| `hostPssKb` | {'int': 4729} |
| `kind` | {'str': 4729} |
| `memAvailableKb` | {'int': 4729} |
| `memTotalKb` | {'int': 4729} |
| `otherPssKb` | {'int': 4729} |
| `processes` | {'int': 4729} |
| `pssFallbackProcesses` | {'int': 4729} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
