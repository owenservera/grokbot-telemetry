# sandbox_telemetry_parse — 2026-12-16 19:06:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3929119 lines=8562
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3831 |
| `process_role_sample` | 3831 |
| `store_fuse_start` | 890 |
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
| `chromeBrowserPssKb` | {'int': 3831} |
| `chromeGpuPssKb` | {'int': 3831} |
| `chromeOtherPssKb` | {'int': 3831} |
| `chromeProcesses` | {'int': 3831} |
| `chromeProfiles` | {'int': 3831} |
| `chromeRendererMaxPssKb` | {'int': 3831} |
| `chromeRendererPssKb` | {'int': 3831} |
| `chromeRenderers` | {'int': 3831} |
| `chromeTabs` | {'int': 3831} |
| `chromeTabsProbedProfiles` | {'int': 3831} |
| `chromeUtilityPssKb` | {'int': 3831} |
| `desktopPssKb` | {'int': 3831} |
| `hostPssKb` | {'int': 3831} |
| `kind` | {'str': 3831} |
| `memAvailableKb` | {'int': 3831} |
| `memTotalKb` | {'int': 3831} |
| `otherPssKb` | {'int': 3831} |
| `processes` | {'int': 3831} |
| `pssFallbackProcesses` | {'int': 3831} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3831} |
| `boundedLogPssKb` | {'int': 3831} |
| `boxNodeOtherPssKb` | {'int': 3831} |
| `cookiePersistPssKb` | {'int': 3831} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3831} |
| `execDaemonWindowProcesses` | {'int': 3831} |
| `execDaemonWindowPssKb` | {'int': 3831} |
| `kind` | {'str': 3831} |
| `playwrightServerPssKb` | {'int': 3831} |
| `playwrightWorkerPssKb` | {'int': 3831} |
| `sandHostPssKb` | {'int': 3831} |
| `sessionSyncPssKb` | {'int': 3831} |
| `supervisorPssKb` | {'int': 3831} |
| `uaGovernorPssKb` | {'int': 3831} |
| `unrecognizedNodeProcesses` | {'int': 3831} |
| `unrecognizedNodePssKb` | {'int': 3831} |
| `webBotAuthPssKb` | {'int': 3831} |
| `windowRouterPssKb` | {'int': 3831} |
| `xfcePanelPssKb` | {'int': 3831} |
| `xvfbPssKb` | {'int': 3831} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 890} |
| `kind` | {'str': 890} |
| `source` | {'str': 890} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3831 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
