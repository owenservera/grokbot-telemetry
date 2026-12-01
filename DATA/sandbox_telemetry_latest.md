# sandbox_telemetry_parse — 2026-12-02 00:48:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2541587 lines=5626
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5616 |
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
| `chromeBrowserPssKb` | {'int': 5616} |
| `chromeGpuPssKb` | {'int': 5616} |
| `chromeOtherPssKb` | {'int': 5616} |
| `chromeProcesses` | {'int': 5616} |
| `chromeProfiles` | {'int': 5616} |
| `chromeRendererMaxPssKb` | {'int': 5616} |
| `chromeRendererPssKb` | {'int': 5616} |
| `chromeRenderers` | {'int': 5616} |
| `chromeTabs` | {'int': 5616} |
| `chromeTabsProbedProfiles` | {'int': 5616} |
| `chromeUtilityPssKb` | {'int': 5616} |
| `desktopPssKb` | {'int': 5616} |
| `hostPssKb` | {'int': 5616} |
| `kind` | {'str': 5616} |
| `memAvailableKb` | {'int': 5616} |
| `memTotalKb` | {'int': 5616} |
| `otherPssKb` | {'int': 5616} |
| `processes` | {'int': 5616} |
| `pssFallbackProcesses` | {'int': 5616} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
