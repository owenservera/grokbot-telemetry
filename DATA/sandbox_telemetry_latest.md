# sandbox_telemetry_parse — 2026-12-02 04:36:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2616176 lines=5791
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5781 |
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
| `chromeBrowserPssKb` | {'int': 5781} |
| `chromeGpuPssKb` | {'int': 5781} |
| `chromeOtherPssKb` | {'int': 5781} |
| `chromeProcesses` | {'int': 5781} |
| `chromeProfiles` | {'int': 5781} |
| `chromeRendererMaxPssKb` | {'int': 5781} |
| `chromeRendererPssKb` | {'int': 5781} |
| `chromeRenderers` | {'int': 5781} |
| `chromeTabs` | {'int': 5781} |
| `chromeTabsProbedProfiles` | {'int': 5781} |
| `chromeUtilityPssKb` | {'int': 5781} |
| `desktopPssKb` | {'int': 5781} |
| `hostPssKb` | {'int': 5781} |
| `kind` | {'str': 5781} |
| `memAvailableKb` | {'int': 5781} |
| `memTotalKb` | {'int': 5781} |
| `otherPssKb` | {'int': 5781} |
| `processes` | {'int': 5781} |
| `pssFallbackProcesses` | {'int': 5781} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
