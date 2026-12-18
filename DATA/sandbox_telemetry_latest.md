# sandbox_telemetry_parse — 2026-12-18 18:15:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6023986 lines=13074
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5875 |
| `process_role_sample` | 5875 |
| `store_fuse_start` | 1314 |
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
| `chromeBrowserPssKb` | {'int': 5875} |
| `chromeGpuPssKb` | {'int': 5875} |
| `chromeOtherPssKb` | {'int': 5875} |
| `chromeProcesses` | {'int': 5875} |
| `chromeProfiles` | {'int': 5875} |
| `chromeRendererMaxPssKb` | {'int': 5875} |
| `chromeRendererPssKb` | {'int': 5875} |
| `chromeRenderers` | {'int': 5875} |
| `chromeTabs` | {'int': 5875} |
| `chromeTabsProbedProfiles` | {'int': 5875} |
| `chromeUtilityPssKb` | {'int': 5875} |
| `desktopPssKb` | {'int': 5875} |
| `hostPssKb` | {'int': 5875} |
| `kind` | {'str': 5875} |
| `memAvailableKb` | {'int': 5875} |
| `memTotalKb` | {'int': 5875} |
| `otherPssKb` | {'int': 5875} |
| `processes` | {'int': 5875} |
| `pssFallbackProcesses` | {'int': 5875} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5875} |
| `boundedLogPssKb` | {'int': 5875} |
| `boxNodeOtherPssKb` | {'int': 5875} |
| `cookiePersistPssKb` | {'int': 5875} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5875} |
| `execDaemonWindowProcesses` | {'int': 5875} |
| `execDaemonWindowPssKb` | {'int': 5875} |
| `kind` | {'str': 5875} |
| `playwrightServerPssKb` | {'int': 5875} |
| `playwrightWorkerPssKb` | {'int': 5875} |
| `sandHostPssKb` | {'int': 5875} |
| `sessionSyncPssKb` | {'int': 5875} |
| `supervisorPssKb` | {'int': 5875} |
| `uaGovernorPssKb` | {'int': 5875} |
| `unrecognizedNodeProcesses` | {'int': 5875} |
| `unrecognizedNodePssKb` | {'int': 5875} |
| `webBotAuthPssKb` | {'int': 5875} |
| `windowRouterPssKb` | {'int': 5875} |
| `xfcePanelPssKb` | {'int': 5875} |
| `xvfbPssKb` | {'int': 5875} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1314} |
| `kind` | {'str': 1314} |
| `source` | {'str': 1314} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5875 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
