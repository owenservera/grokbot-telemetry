# sandbox_telemetry_parse — 2026-12-18 18:04:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6016695 lines=13057
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5868 |
| `process_role_sample` | 5868 |
| `store_fuse_start` | 1311 |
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
| `chromeBrowserPssKb` | {'int': 5868} |
| `chromeGpuPssKb` | {'int': 5868} |
| `chromeOtherPssKb` | {'int': 5868} |
| `chromeProcesses` | {'int': 5868} |
| `chromeProfiles` | {'int': 5868} |
| `chromeRendererMaxPssKb` | {'int': 5868} |
| `chromeRendererPssKb` | {'int': 5868} |
| `chromeRenderers` | {'int': 5868} |
| `chromeTabs` | {'int': 5868} |
| `chromeTabsProbedProfiles` | {'int': 5868} |
| `chromeUtilityPssKb` | {'int': 5868} |
| `desktopPssKb` | {'int': 5868} |
| `hostPssKb` | {'int': 5868} |
| `kind` | {'str': 5868} |
| `memAvailableKb` | {'int': 5868} |
| `memTotalKb` | {'int': 5868} |
| `otherPssKb` | {'int': 5868} |
| `processes` | {'int': 5868} |
| `pssFallbackProcesses` | {'int': 5868} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5868} |
| `boundedLogPssKb` | {'int': 5868} |
| `boxNodeOtherPssKb` | {'int': 5868} |
| `cookiePersistPssKb` | {'int': 5868} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5868} |
| `execDaemonWindowProcesses` | {'int': 5868} |
| `execDaemonWindowPssKb` | {'int': 5868} |
| `kind` | {'str': 5868} |
| `playwrightServerPssKb` | {'int': 5868} |
| `playwrightWorkerPssKb` | {'int': 5868} |
| `sandHostPssKb` | {'int': 5868} |
| `sessionSyncPssKb` | {'int': 5868} |
| `supervisorPssKb` | {'int': 5868} |
| `uaGovernorPssKb` | {'int': 5868} |
| `unrecognizedNodeProcesses` | {'int': 5868} |
| `unrecognizedNodePssKb` | {'int': 5868} |
| `webBotAuthPssKb` | {'int': 5868} |
| `windowRouterPssKb` | {'int': 5868} |
| `xfcePanelPssKb` | {'int': 5868} |
| `xvfbPssKb` | {'int': 5868} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1311} |
| `kind` | {'str': 1311} |
| `source` | {'str': 1311} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5868 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
