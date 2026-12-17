# sandbox_telemetry_parse — 2026-12-17 13:49:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4804887 lines=10433
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4685 |
| `process_role_sample` | 4685 |
| `store_fuse_start` | 1053 |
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
| `chromeBrowserPssKb` | {'int': 4685} |
| `chromeGpuPssKb` | {'int': 4685} |
| `chromeOtherPssKb` | {'int': 4685} |
| `chromeProcesses` | {'int': 4685} |
| `chromeProfiles` | {'int': 4685} |
| `chromeRendererMaxPssKb` | {'int': 4685} |
| `chromeRendererPssKb` | {'int': 4685} |
| `chromeRenderers` | {'int': 4685} |
| `chromeTabs` | {'int': 4685} |
| `chromeTabsProbedProfiles` | {'int': 4685} |
| `chromeUtilityPssKb` | {'int': 4685} |
| `desktopPssKb` | {'int': 4685} |
| `hostPssKb` | {'int': 4685} |
| `kind` | {'str': 4685} |
| `memAvailableKb` | {'int': 4685} |
| `memTotalKb` | {'int': 4685} |
| `otherPssKb` | {'int': 4685} |
| `processes` | {'int': 4685} |
| `pssFallbackProcesses` | {'int': 4685} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4685} |
| `boundedLogPssKb` | {'int': 4685} |
| `boxNodeOtherPssKb` | {'int': 4685} |
| `cookiePersistPssKb` | {'int': 4685} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4685} |
| `execDaemonWindowProcesses` | {'int': 4685} |
| `execDaemonWindowPssKb` | {'int': 4685} |
| `kind` | {'str': 4685} |
| `playwrightServerPssKb` | {'int': 4685} |
| `playwrightWorkerPssKb` | {'int': 4685} |
| `sandHostPssKb` | {'int': 4685} |
| `sessionSyncPssKb` | {'int': 4685} |
| `supervisorPssKb` | {'int': 4685} |
| `uaGovernorPssKb` | {'int': 4685} |
| `unrecognizedNodeProcesses` | {'int': 4685} |
| `unrecognizedNodePssKb` | {'int': 4685} |
| `webBotAuthPssKb` | {'int': 4685} |
| `windowRouterPssKb` | {'int': 4685} |
| `xfcePanelPssKb` | {'int': 4685} |
| `xvfbPssKb` | {'int': 4685} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1053} |
| `kind` | {'str': 1053} |
| `source` | {'str': 1053} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4685 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
