# sandbox_telemetry_parse — 2026-12-17 18:05:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4993018 lines=10840
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4868 |
| `process_role_sample` | 4868 |
| `store_fuse_start` | 1094 |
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
| `chromeBrowserPssKb` | {'int': 4868} |
| `chromeGpuPssKb` | {'int': 4868} |
| `chromeOtherPssKb` | {'int': 4868} |
| `chromeProcesses` | {'int': 4868} |
| `chromeProfiles` | {'int': 4868} |
| `chromeRendererMaxPssKb` | {'int': 4868} |
| `chromeRendererPssKb` | {'int': 4868} |
| `chromeRenderers` | {'int': 4868} |
| `chromeTabs` | {'int': 4868} |
| `chromeTabsProbedProfiles` | {'int': 4868} |
| `chromeUtilityPssKb` | {'int': 4868} |
| `desktopPssKb` | {'int': 4868} |
| `hostPssKb` | {'int': 4868} |
| `kind` | {'str': 4868} |
| `memAvailableKb` | {'int': 4868} |
| `memTotalKb` | {'int': 4868} |
| `otherPssKb` | {'int': 4868} |
| `processes` | {'int': 4868} |
| `pssFallbackProcesses` | {'int': 4868} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4868} |
| `boundedLogPssKb` | {'int': 4868} |
| `boxNodeOtherPssKb` | {'int': 4868} |
| `cookiePersistPssKb` | {'int': 4868} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4868} |
| `execDaemonWindowProcesses` | {'int': 4868} |
| `execDaemonWindowPssKb` | {'int': 4868} |
| `kind` | {'str': 4868} |
| `playwrightServerPssKb` | {'int': 4868} |
| `playwrightWorkerPssKb` | {'int': 4868} |
| `sandHostPssKb` | {'int': 4868} |
| `sessionSyncPssKb` | {'int': 4868} |
| `supervisorPssKb` | {'int': 4868} |
| `uaGovernorPssKb` | {'int': 4868} |
| `unrecognizedNodeProcesses` | {'int': 4868} |
| `unrecognizedNodePssKb` | {'int': 4868} |
| `webBotAuthPssKb` | {'int': 4868} |
| `windowRouterPssKb` | {'int': 4868} |
| `xfcePanelPssKb` | {'int': 4868} |
| `xvfbPssKb` | {'int': 4868} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1094} |
| `kind` | {'str': 1094} |
| `source` | {'str': 1094} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4868 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
