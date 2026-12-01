# sandbox_telemetry_parse — 2026-12-02 00:22:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2533451 lines=5608
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5598 |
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
| `chromeBrowserPssKb` | {'int': 5598} |
| `chromeGpuPssKb` | {'int': 5598} |
| `chromeOtherPssKb` | {'int': 5598} |
| `chromeProcesses` | {'int': 5598} |
| `chromeProfiles` | {'int': 5598} |
| `chromeRendererMaxPssKb` | {'int': 5598} |
| `chromeRendererPssKb` | {'int': 5598} |
| `chromeRenderers` | {'int': 5598} |
| `chromeTabs` | {'int': 5598} |
| `chromeTabsProbedProfiles` | {'int': 5598} |
| `chromeUtilityPssKb` | {'int': 5598} |
| `desktopPssKb` | {'int': 5598} |
| `hostPssKb` | {'int': 5598} |
| `kind` | {'str': 5598} |
| `memAvailableKb` | {'int': 5598} |
| `memTotalKb` | {'int': 5598} |
| `otherPssKb` | {'int': 5598} |
| `processes` | {'int': 5598} |
| `pssFallbackProcesses` | {'int': 5598} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
