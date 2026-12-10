# sandbox_telemetry_parse — 2026-12-10 08:56:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3636426 lines=8051
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8035 |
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
| `chromeBrowserPssKb` | {'int': 8035} |
| `chromeGpuPssKb` | {'int': 8035} |
| `chromeOtherPssKb` | {'int': 8035} |
| `chromeProcesses` | {'int': 8035} |
| `chromeProfiles` | {'int': 8035} |
| `chromeRendererMaxPssKb` | {'int': 8035} |
| `chromeRendererPssKb` | {'int': 8035} |
| `chromeRenderers` | {'int': 8035} |
| `chromeTabs` | {'int': 8035} |
| `chromeTabsProbedProfiles` | {'int': 8035} |
| `chromeUtilityPssKb` | {'int': 8035} |
| `desktopPssKb` | {'int': 8035} |
| `hostPssKb` | {'int': 8035} |
| `kind` | {'str': 8035} |
| `memAvailableKb` | {'int': 8035} |
| `memTotalKb` | {'int': 8035} |
| `otherPssKb` | {'int': 8035} |
| `processes` | {'int': 8035} |
| `pssFallbackProcesses` | {'int': 8035} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
