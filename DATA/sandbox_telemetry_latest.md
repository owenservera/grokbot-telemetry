# sandbox_telemetry_parse — 2026-11-30 16:08:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1933166 lines=4279
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4271 |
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
| `chromeBrowserPssKb` | {'int': 4271} |
| `chromeGpuPssKb` | {'int': 4271} |
| `chromeOtherPssKb` | {'int': 4271} |
| `chromeProcesses` | {'int': 4271} |
| `chromeProfiles` | {'int': 4271} |
| `chromeRendererMaxPssKb` | {'int': 4271} |
| `chromeRendererPssKb` | {'int': 4271} |
| `chromeRenderers` | {'int': 4271} |
| `chromeTabs` | {'int': 4271} |
| `chromeTabsProbedProfiles` | {'int': 4271} |
| `chromeUtilityPssKb` | {'int': 4271} |
| `desktopPssKb` | {'int': 4271} |
| `hostPssKb` | {'int': 4271} |
| `kind` | {'str': 4271} |
| `memAvailableKb` | {'int': 4271} |
| `memTotalKb` | {'int': 4271} |
| `otherPssKb` | {'int': 4271} |
| `processes` | {'int': 4271} |
| `pssFallbackProcesses` | {'int': 4271} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
