# sandbox_telemetry_parse — 2026-12-16 02:23:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3190739 lines=6986
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3111 |
| `process_role_sample` | 3111 |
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
| `chromeBrowserPssKb` | {'int': 3111} |
| `chromeGpuPssKb` | {'int': 3111} |
| `chromeOtherPssKb` | {'int': 3111} |
| `chromeProcesses` | {'int': 3111} |
| `chromeProfiles` | {'int': 3111} |
| `chromeRendererMaxPssKb` | {'int': 3111} |
| `chromeRendererPssKb` | {'int': 3111} |
| `chromeRenderers` | {'int': 3111} |
| `chromeTabs` | {'int': 3111} |
| `chromeTabsProbedProfiles` | {'int': 3111} |
| `chromeUtilityPssKb` | {'int': 3111} |
| `desktopPssKb` | {'int': 3111} |
| `hostPssKb` | {'int': 3111} |
| `kind` | {'str': 3111} |
| `memAvailableKb` | {'int': 3111} |
| `memTotalKb` | {'int': 3111} |
| `otherPssKb` | {'int': 3111} |
| `processes` | {'int': 3111} |
| `pssFallbackProcesses` | {'int': 3111} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3111} |
| `boundedLogPssKb` | {'int': 3111} |
| `boxNodeOtherPssKb` | {'int': 3111} |
| `cookiePersistPssKb` | {'int': 3111} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3111} |
| `execDaemonWindowProcesses` | {'int': 3111} |
| `execDaemonWindowPssKb` | {'int': 3111} |
| `kind` | {'str': 3111} |
| `playwrightServerPssKb` | {'int': 3111} |
| `playwrightWorkerPssKb` | {'int': 3111} |
| `sandHostPssKb` | {'int': 3111} |
| `sessionSyncPssKb` | {'int': 3111} |
| `supervisorPssKb` | {'int': 3111} |
| `uaGovernorPssKb` | {'int': 3111} |
| `unrecognizedNodeProcesses` | {'int': 3111} |
| `unrecognizedNodePssKb` | {'int': 3111} |
| `webBotAuthPssKb` | {'int': 3111} |
| `windowRouterPssKb` | {'int': 3111} |
| `xfcePanelPssKb` | {'int': 3111} |
| `xvfbPssKb` | {'int': 3111} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 754} |
| `kind` | {'str': 754} |
| `source` | {'str': 754} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3111 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
