# sandbox_telemetry_parse — 2026-12-10 06:57:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3594758 lines=7959
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7943 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7943} |
| `chromeGpuPssKb` | {'int': 7943} |
| `chromeOtherPssKb` | {'int': 7943} |
| `chromeProcesses` | {'int': 7943} |
| `chromeProfiles` | {'int': 7943} |
| `chromeRendererMaxPssKb` | {'int': 7943} |
| `chromeRendererPssKb` | {'int': 7943} |
| `chromeRenderers` | {'int': 7943} |
| `chromeTabs` | {'int': 7943} |
| `chromeTabsProbedProfiles` | {'int': 7943} |
| `chromeUtilityPssKb` | {'int': 7943} |
| `desktopPssKb` | {'int': 7943} |
| `hostPssKb` | {'int': 7943} |
| `kind` | {'str': 7943} |
| `memAvailableKb` | {'int': 7943} |
| `memTotalKb` | {'int': 7943} |
| `otherPssKb` | {'int': 7943} |
| `processes` | {'int': 7943} |
| `pssFallbackProcesses` | {'int': 7943} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
