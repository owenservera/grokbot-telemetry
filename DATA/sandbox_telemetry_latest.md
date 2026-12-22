# sandbox_telemetry_parse — 2026-12-22 07:18:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7352611 lines=15946
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7175 |
| `process_role_sample` | 7175 |
| `store_fuse_start` | 1584 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7175} |
| `chromeGpuPssKb` | {'int': 7175} |
| `chromeOtherPssKb` | {'int': 7175} |
| `chromeProcesses` | {'int': 7175} |
| `chromeProfiles` | {'int': 7175} |
| `chromeRendererMaxPssKb` | {'int': 7175} |
| `chromeRendererPssKb` | {'int': 7175} |
| `chromeRenderers` | {'int': 7175} |
| `chromeTabs` | {'int': 7175} |
| `chromeTabsProbedProfiles` | {'int': 7175} |
| `chromeUtilityPssKb` | {'int': 7175} |
| `desktopPssKb` | {'int': 7175} |
| `hostPssKb` | {'int': 7175} |
| `kind` | {'str': 7175} |
| `memAvailableKb` | {'int': 7175} |
| `memTotalKb` | {'int': 7175} |
| `otherPssKb` | {'int': 7175} |
| `processes` | {'int': 7175} |
| `pssFallbackProcesses` | {'int': 7175} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7175} |
| `boundedLogPssKb` | {'int': 7175} |
| `boxNodeOtherPssKb` | {'int': 7175} |
| `cookiePersistPssKb` | {'int': 7175} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7175} |
| `execDaemonWindowProcesses` | {'int': 7175} |
| `execDaemonWindowPssKb` | {'int': 7175} |
| `kind` | {'str': 7175} |
| `playwrightServerPssKb` | {'int': 7175} |
| `playwrightWorkerPssKb` | {'int': 7175} |
| `sandHostPssKb` | {'int': 7175} |
| `sessionSyncPssKb` | {'int': 7175} |
| `supervisorPssKb` | {'int': 7175} |
| `uaGovernorPssKb` | {'int': 7175} |
| `unrecognizedNodeProcesses` | {'int': 7175} |
| `unrecognizedNodePssKb` | {'int': 7175} |
| `webBotAuthPssKb` | {'int': 7175} |
| `windowRouterPssKb` | {'int': 7175} |
| `xfcePanelPssKb` | {'int': 7175} |
| `xvfbPssKb` | {'int': 7175} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1584} |
| `kind` | {'str': 1584} |
| `source` | {'str': 1584} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7175 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
