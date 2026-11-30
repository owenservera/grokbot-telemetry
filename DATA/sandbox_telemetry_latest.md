# sandbox_telemetry_parse — 2026-11-30 05:48:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1725922 lines=3821
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3813 |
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
| `chromeBrowserPssKb` | {'int': 3813} |
| `chromeGpuPssKb` | {'int': 3813} |
| `chromeOtherPssKb` | {'int': 3813} |
| `chromeProcesses` | {'int': 3813} |
| `chromeProfiles` | {'int': 3813} |
| `chromeRendererMaxPssKb` | {'int': 3813} |
| `chromeRendererPssKb` | {'int': 3813} |
| `chromeRenderers` | {'int': 3813} |
| `chromeTabs` | {'int': 3813} |
| `chromeTabsProbedProfiles` | {'int': 3813} |
| `chromeUtilityPssKb` | {'int': 3813} |
| `desktopPssKb` | {'int': 3813} |
| `hostPssKb` | {'int': 3813} |
| `kind` | {'str': 3813} |
| `memAvailableKb` | {'int': 3813} |
| `memTotalKb` | {'int': 3813} |
| `otherPssKb` | {'int': 3813} |
| `processes` | {'int': 3813} |
| `pssFallbackProcesses` | {'int': 3813} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
