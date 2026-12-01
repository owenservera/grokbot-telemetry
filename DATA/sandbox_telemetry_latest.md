# sandbox_telemetry_parse — 2026-12-01 07:27:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2216271 lines=4905
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4897 |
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
| `chromeBrowserPssKb` | {'int': 4897} |
| `chromeGpuPssKb` | {'int': 4897} |
| `chromeOtherPssKb` | {'int': 4897} |
| `chromeProcesses` | {'int': 4897} |
| `chromeProfiles` | {'int': 4897} |
| `chromeRendererMaxPssKb` | {'int': 4897} |
| `chromeRendererPssKb` | {'int': 4897} |
| `chromeRenderers` | {'int': 4897} |
| `chromeTabs` | {'int': 4897} |
| `chromeTabsProbedProfiles` | {'int': 4897} |
| `chromeUtilityPssKb` | {'int': 4897} |
| `desktopPssKb` | {'int': 4897} |
| `hostPssKb` | {'int': 4897} |
| `kind` | {'str': 4897} |
| `memAvailableKb` | {'int': 4897} |
| `memTotalKb` | {'int': 4897} |
| `otherPssKb` | {'int': 4897} |
| `processes` | {'int': 4897} |
| `pssFallbackProcesses` | {'int': 4897} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
