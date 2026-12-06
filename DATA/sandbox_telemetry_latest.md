# sandbox_telemetry_parse — 2026-12-06 22:46:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1970616 lines=4367
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4355 |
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
| `chromeBrowserPssKb` | {'int': 4355} |
| `chromeGpuPssKb` | {'int': 4355} |
| `chromeOtherPssKb` | {'int': 4355} |
| `chromeProcesses` | {'int': 4355} |
| `chromeProfiles` | {'int': 4355} |
| `chromeRendererMaxPssKb` | {'int': 4355} |
| `chromeRendererPssKb` | {'int': 4355} |
| `chromeRenderers` | {'int': 4355} |
| `chromeTabs` | {'int': 4355} |
| `chromeTabsProbedProfiles` | {'int': 4355} |
| `chromeUtilityPssKb` | {'int': 4355} |
| `desktopPssKb` | {'int': 4355} |
| `hostPssKb` | {'int': 4355} |
| `kind` | {'str': 4355} |
| `memAvailableKb` | {'int': 4355} |
| `memTotalKb` | {'int': 4355} |
| `otherPssKb` | {'int': 4355} |
| `processes` | {'int': 4355} |
| `pssFallbackProcesses` | {'int': 4355} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
