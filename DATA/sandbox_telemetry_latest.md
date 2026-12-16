# sandbox_telemetry_parse — 2026-12-16 22:36:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4092239 lines=8911
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3990 |
| `process_role_sample` | 3990 |
| `store_fuse_start` | 921 |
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
| `chromeBrowserPssKb` | {'int': 3990} |
| `chromeGpuPssKb` | {'int': 3990} |
| `chromeOtherPssKb` | {'int': 3990} |
| `chromeProcesses` | {'int': 3990} |
| `chromeProfiles` | {'int': 3990} |
| `chromeRendererMaxPssKb` | {'int': 3990} |
| `chromeRendererPssKb` | {'int': 3990} |
| `chromeRenderers` | {'int': 3990} |
| `chromeTabs` | {'int': 3990} |
| `chromeTabsProbedProfiles` | {'int': 3990} |
| `chromeUtilityPssKb` | {'int': 3990} |
| `desktopPssKb` | {'int': 3990} |
| `hostPssKb` | {'int': 3990} |
| `kind` | {'str': 3990} |
| `memAvailableKb` | {'int': 3990} |
| `memTotalKb` | {'int': 3990} |
| `otherPssKb` | {'int': 3990} |
| `processes` | {'int': 3990} |
| `pssFallbackProcesses` | {'int': 3990} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3990} |
| `boundedLogPssKb` | {'int': 3990} |
| `boxNodeOtherPssKb` | {'int': 3990} |
| `cookiePersistPssKb` | {'int': 3990} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3990} |
| `execDaemonWindowProcesses` | {'int': 3990} |
| `execDaemonWindowPssKb` | {'int': 3990} |
| `kind` | {'str': 3990} |
| `playwrightServerPssKb` | {'int': 3990} |
| `playwrightWorkerPssKb` | {'int': 3990} |
| `sandHostPssKb` | {'int': 3990} |
| `sessionSyncPssKb` | {'int': 3990} |
| `supervisorPssKb` | {'int': 3990} |
| `uaGovernorPssKb` | {'int': 3990} |
| `unrecognizedNodeProcesses` | {'int': 3990} |
| `unrecognizedNodePssKb` | {'int': 3990} |
| `webBotAuthPssKb` | {'int': 3990} |
| `windowRouterPssKb` | {'int': 3990} |
| `xfcePanelPssKb` | {'int': 3990} |
| `xvfbPssKb` | {'int': 3990} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 921} |
| `kind` | {'str': 921} |
| `source` | {'str': 921} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3990 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
