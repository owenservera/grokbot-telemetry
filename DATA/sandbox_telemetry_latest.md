# sandbox_telemetry_parse — 2026-12-02 01:38:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2556053 lines=5658
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5648 |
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
| `chromeBrowserPssKb` | {'int': 5648} |
| `chromeGpuPssKb` | {'int': 5648} |
| `chromeOtherPssKb` | {'int': 5648} |
| `chromeProcesses` | {'int': 5648} |
| `chromeProfiles` | {'int': 5648} |
| `chromeRendererMaxPssKb` | {'int': 5648} |
| `chromeRendererPssKb` | {'int': 5648} |
| `chromeRenderers` | {'int': 5648} |
| `chromeTabs` | {'int': 5648} |
| `chromeTabsProbedProfiles` | {'int': 5648} |
| `chromeUtilityPssKb` | {'int': 5648} |
| `desktopPssKb` | {'int': 5648} |
| `hostPssKb` | {'int': 5648} |
| `kind` | {'str': 5648} |
| `memAvailableKb` | {'int': 5648} |
| `memTotalKb` | {'int': 5648} |
| `otherPssKb` | {'int': 5648} |
| `processes` | {'int': 5648} |
| `pssFallbackProcesses` | {'int': 5648} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
