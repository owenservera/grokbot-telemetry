# sandbox_telemetry_parse — 2026-12-02 02:28:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2572325 lines=5694
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5684 |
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
| `chromeBrowserPssKb` | {'int': 5684} |
| `chromeGpuPssKb` | {'int': 5684} |
| `chromeOtherPssKb` | {'int': 5684} |
| `chromeProcesses` | {'int': 5684} |
| `chromeProfiles` | {'int': 5684} |
| `chromeRendererMaxPssKb` | {'int': 5684} |
| `chromeRendererPssKb` | {'int': 5684} |
| `chromeRenderers` | {'int': 5684} |
| `chromeTabs` | {'int': 5684} |
| `chromeTabsProbedProfiles` | {'int': 5684} |
| `chromeUtilityPssKb` | {'int': 5684} |
| `desktopPssKb` | {'int': 5684} |
| `hostPssKb` | {'int': 5684} |
| `kind` | {'str': 5684} |
| `memAvailableKb` | {'int': 5684} |
| `memTotalKb` | {'int': 5684} |
| `otherPssKb` | {'int': 5684} |
| `processes` | {'int': 5684} |
| `pssFallbackProcesses` | {'int': 5684} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
