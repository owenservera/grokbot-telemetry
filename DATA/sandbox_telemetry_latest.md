# sandbox_telemetry_parse — 2026-12-16 00:59:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3136032 lines=6865
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3058 |
| `process_role_sample` | 3058 |
| `store_fuse_start` | 739 |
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
| `chromeBrowserPssKb` | {'int': 3058} |
| `chromeGpuPssKb` | {'int': 3058} |
| `chromeOtherPssKb` | {'int': 3058} |
| `chromeProcesses` | {'int': 3058} |
| `chromeProfiles` | {'int': 3058} |
| `chromeRendererMaxPssKb` | {'int': 3058} |
| `chromeRendererPssKb` | {'int': 3058} |
| `chromeRenderers` | {'int': 3058} |
| `chromeTabs` | {'int': 3058} |
| `chromeTabsProbedProfiles` | {'int': 3058} |
| `chromeUtilityPssKb` | {'int': 3058} |
| `desktopPssKb` | {'int': 3058} |
| `hostPssKb` | {'int': 3058} |
| `kind` | {'str': 3058} |
| `memAvailableKb` | {'int': 3058} |
| `memTotalKb` | {'int': 3058} |
| `otherPssKb` | {'int': 3058} |
| `processes` | {'int': 3058} |
| `pssFallbackProcesses` | {'int': 3058} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3058} |
| `boundedLogPssKb` | {'int': 3058} |
| `boxNodeOtherPssKb` | {'int': 3058} |
| `cookiePersistPssKb` | {'int': 3058} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3058} |
| `execDaemonWindowProcesses` | {'int': 3058} |
| `execDaemonWindowPssKb` | {'int': 3058} |
| `kind` | {'str': 3058} |
| `playwrightServerPssKb` | {'int': 3058} |
| `playwrightWorkerPssKb` | {'int': 3058} |
| `sandHostPssKb` | {'int': 3058} |
| `sessionSyncPssKb` | {'int': 3058} |
| `supervisorPssKb` | {'int': 3058} |
| `uaGovernorPssKb` | {'int': 3058} |
| `unrecognizedNodeProcesses` | {'int': 3058} |
| `unrecognizedNodePssKb` | {'int': 3058} |
| `webBotAuthPssKb` | {'int': 3058} |
| `windowRouterPssKb` | {'int': 3058} |
| `xfcePanelPssKb` | {'int': 3058} |
| `xvfbPssKb` | {'int': 3058} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 739} |
| `kind` | {'str': 739} |
| `source` | {'str': 739} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3058 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
