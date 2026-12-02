# sandbox_telemetry_parse — 2026-12-02 01:17:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2548369 lines=5641
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5631 |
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
| `chromeBrowserPssKb` | {'int': 5631} |
| `chromeGpuPssKb` | {'int': 5631} |
| `chromeOtherPssKb` | {'int': 5631} |
| `chromeProcesses` | {'int': 5631} |
| `chromeProfiles` | {'int': 5631} |
| `chromeRendererMaxPssKb` | {'int': 5631} |
| `chromeRendererPssKb` | {'int': 5631} |
| `chromeRenderers` | {'int': 5631} |
| `chromeTabs` | {'int': 5631} |
| `chromeTabsProbedProfiles` | {'int': 5631} |
| `chromeUtilityPssKb` | {'int': 5631} |
| `desktopPssKb` | {'int': 5631} |
| `hostPssKb` | {'int': 5631} |
| `kind` | {'str': 5631} |
| `memAvailableKb` | {'int': 5631} |
| `memTotalKb` | {'int': 5631} |
| `otherPssKb` | {'int': 5631} |
| `processes` | {'int': 5631} |
| `pssFallbackProcesses` | {'int': 5631} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
