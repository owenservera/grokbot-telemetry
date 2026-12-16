# sandbox_telemetry_parse — 2026-12-16 03:51:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3256453 lines=7127
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3175 |
| `process_role_sample` | 3175 |
| `store_fuse_start` | 767 |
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
| `chromeBrowserPssKb` | {'int': 3175} |
| `chromeGpuPssKb` | {'int': 3175} |
| `chromeOtherPssKb` | {'int': 3175} |
| `chromeProcesses` | {'int': 3175} |
| `chromeProfiles` | {'int': 3175} |
| `chromeRendererMaxPssKb` | {'int': 3175} |
| `chromeRendererPssKb` | {'int': 3175} |
| `chromeRenderers` | {'int': 3175} |
| `chromeTabs` | {'int': 3175} |
| `chromeTabsProbedProfiles` | {'int': 3175} |
| `chromeUtilityPssKb` | {'int': 3175} |
| `desktopPssKb` | {'int': 3175} |
| `hostPssKb` | {'int': 3175} |
| `kind` | {'str': 3175} |
| `memAvailableKb` | {'int': 3175} |
| `memTotalKb` | {'int': 3175} |
| `otherPssKb` | {'int': 3175} |
| `processes` | {'int': 3175} |
| `pssFallbackProcesses` | {'int': 3175} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3175} |
| `boundedLogPssKb` | {'int': 3175} |
| `boxNodeOtherPssKb` | {'int': 3175} |
| `cookiePersistPssKb` | {'int': 3175} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3175} |
| `execDaemonWindowProcesses` | {'int': 3175} |
| `execDaemonWindowPssKb` | {'int': 3175} |
| `kind` | {'str': 3175} |
| `playwrightServerPssKb` | {'int': 3175} |
| `playwrightWorkerPssKb` | {'int': 3175} |
| `sandHostPssKb` | {'int': 3175} |
| `sessionSyncPssKb` | {'int': 3175} |
| `supervisorPssKb` | {'int': 3175} |
| `uaGovernorPssKb` | {'int': 3175} |
| `unrecognizedNodeProcesses` | {'int': 3175} |
| `unrecognizedNodePssKb` | {'int': 3175} |
| `webBotAuthPssKb` | {'int': 3175} |
| `windowRouterPssKb` | {'int': 3175} |
| `xfcePanelPssKb` | {'int': 3175} |
| `xvfbPssKb` | {'int': 3175} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 767} |
| `kind` | {'str': 767} |
| `source` | {'str': 767} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3175 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
