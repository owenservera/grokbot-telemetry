# sandbox_telemetry_parse — 2026-12-03 15:43:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=484286 lines=1079
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1069 |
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
| `chromeBrowserPssKb` | {'int': 1069} |
| `chromeGpuPssKb` | {'int': 1069} |
| `chromeOtherPssKb` | {'int': 1069} |
| `chromeProcesses` | {'int': 1069} |
| `chromeProfiles` | {'int': 1069} |
| `chromeRendererMaxPssKb` | {'int': 1069} |
| `chromeRendererPssKb` | {'int': 1069} |
| `chromeRenderers` | {'int': 1069} |
| `chromeTabs` | {'int': 1069} |
| `chromeTabsProbedProfiles` | {'int': 1069} |
| `chromeUtilityPssKb` | {'int': 1069} |
| `desktopPssKb` | {'int': 1069} |
| `hostPssKb` | {'int': 1069} |
| `kind` | {'str': 1069} |
| `memAvailableKb` | {'int': 1069} |
| `memTotalKb` | {'int': 1069} |
| `otherPssKb` | {'int': 1069} |
| `processes` | {'int': 1069} |
| `pssFallbackProcesses` | {'int': 1069} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
