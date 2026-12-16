# sandbox_telemetry_parse — 2026-12-16 02:15:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3185608 lines=6975
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3106 |
| `process_role_sample` | 3106 |
| `store_fuse_start` | 753 |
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
| `chromeBrowserPssKb` | {'int': 3106} |
| `chromeGpuPssKb` | {'int': 3106} |
| `chromeOtherPssKb` | {'int': 3106} |
| `chromeProcesses` | {'int': 3106} |
| `chromeProfiles` | {'int': 3106} |
| `chromeRendererMaxPssKb` | {'int': 3106} |
| `chromeRendererPssKb` | {'int': 3106} |
| `chromeRenderers` | {'int': 3106} |
| `chromeTabs` | {'int': 3106} |
| `chromeTabsProbedProfiles` | {'int': 3106} |
| `chromeUtilityPssKb` | {'int': 3106} |
| `desktopPssKb` | {'int': 3106} |
| `hostPssKb` | {'int': 3106} |
| `kind` | {'str': 3106} |
| `memAvailableKb` | {'int': 3106} |
| `memTotalKb` | {'int': 3106} |
| `otherPssKb` | {'int': 3106} |
| `processes` | {'int': 3106} |
| `pssFallbackProcesses` | {'int': 3106} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3106} |
| `boundedLogPssKb` | {'int': 3106} |
| `boxNodeOtherPssKb` | {'int': 3106} |
| `cookiePersistPssKb` | {'int': 3106} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3106} |
| `execDaemonWindowProcesses` | {'int': 3106} |
| `execDaemonWindowPssKb` | {'int': 3106} |
| `kind` | {'str': 3106} |
| `playwrightServerPssKb` | {'int': 3106} |
| `playwrightWorkerPssKb` | {'int': 3106} |
| `sandHostPssKb` | {'int': 3106} |
| `sessionSyncPssKb` | {'int': 3106} |
| `supervisorPssKb` | {'int': 3106} |
| `uaGovernorPssKb` | {'int': 3106} |
| `unrecognizedNodeProcesses` | {'int': 3106} |
| `unrecognizedNodePssKb` | {'int': 3106} |
| `webBotAuthPssKb` | {'int': 3106} |
| `windowRouterPssKb` | {'int': 3106} |
| `xfcePanelPssKb` | {'int': 3106} |
| `xvfbPssKb` | {'int': 3106} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 753} |
| `kind` | {'str': 753} |
| `source` | {'str': 753} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3106 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
