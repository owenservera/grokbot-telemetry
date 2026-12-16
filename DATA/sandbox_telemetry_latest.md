# sandbox_telemetry_parse — 2026-12-16 02:28:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3195799 lines=6996
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3116 |
| `process_role_sample` | 3116 |
| `store_fuse_start` | 754 |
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
| `chromeBrowserPssKb` | {'int': 3116} |
| `chromeGpuPssKb` | {'int': 3116} |
| `chromeOtherPssKb` | {'int': 3116} |
| `chromeProcesses` | {'int': 3116} |
| `chromeProfiles` | {'int': 3116} |
| `chromeRendererMaxPssKb` | {'int': 3116} |
| `chromeRendererPssKb` | {'int': 3116} |
| `chromeRenderers` | {'int': 3116} |
| `chromeTabs` | {'int': 3116} |
| `chromeTabsProbedProfiles` | {'int': 3116} |
| `chromeUtilityPssKb` | {'int': 3116} |
| `desktopPssKb` | {'int': 3116} |
| `hostPssKb` | {'int': 3116} |
| `kind` | {'str': 3116} |
| `memAvailableKb` | {'int': 3116} |
| `memTotalKb` | {'int': 3116} |
| `otherPssKb` | {'int': 3116} |
| `processes` | {'int': 3116} |
| `pssFallbackProcesses` | {'int': 3116} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3116} |
| `boundedLogPssKb` | {'int': 3116} |
| `boxNodeOtherPssKb` | {'int': 3116} |
| `cookiePersistPssKb` | {'int': 3116} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3116} |
| `execDaemonWindowProcesses` | {'int': 3116} |
| `execDaemonWindowPssKb` | {'int': 3116} |
| `kind` | {'str': 3116} |
| `playwrightServerPssKb` | {'int': 3116} |
| `playwrightWorkerPssKb` | {'int': 3116} |
| `sandHostPssKb` | {'int': 3116} |
| `sessionSyncPssKb` | {'int': 3116} |
| `supervisorPssKb` | {'int': 3116} |
| `uaGovernorPssKb` | {'int': 3116} |
| `unrecognizedNodeProcesses` | {'int': 3116} |
| `unrecognizedNodePssKb` | {'int': 3116} |
| `webBotAuthPssKb` | {'int': 3116} |
| `windowRouterPssKb` | {'int': 3116} |
| `xfcePanelPssKb` | {'int': 3116} |
| `xvfbPssKb` | {'int': 3116} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 754} |
| `kind` | {'str': 754} |
| `source` | {'str': 754} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3116 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
