# sandbox_telemetry_parse — 2026-12-16 16:44:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3819555 lines=8330
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3724 |
| `process_role_sample` | 3724 |
| `store_fuse_start` | 872 |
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
| `chromeBrowserPssKb` | {'int': 3724} |
| `chromeGpuPssKb` | {'int': 3724} |
| `chromeOtherPssKb` | {'int': 3724} |
| `chromeProcesses` | {'int': 3724} |
| `chromeProfiles` | {'int': 3724} |
| `chromeRendererMaxPssKb` | {'int': 3724} |
| `chromeRendererPssKb` | {'int': 3724} |
| `chromeRenderers` | {'int': 3724} |
| `chromeTabs` | {'int': 3724} |
| `chromeTabsProbedProfiles` | {'int': 3724} |
| `chromeUtilityPssKb` | {'int': 3724} |
| `desktopPssKb` | {'int': 3724} |
| `hostPssKb` | {'int': 3724} |
| `kind` | {'str': 3724} |
| `memAvailableKb` | {'int': 3724} |
| `memTotalKb` | {'int': 3724} |
| `otherPssKb` | {'int': 3724} |
| `processes` | {'int': 3724} |
| `pssFallbackProcesses` | {'int': 3724} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3724} |
| `boundedLogPssKb` | {'int': 3724} |
| `boxNodeOtherPssKb` | {'int': 3724} |
| `cookiePersistPssKb` | {'int': 3724} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3724} |
| `execDaemonWindowProcesses` | {'int': 3724} |
| `execDaemonWindowPssKb` | {'int': 3724} |
| `kind` | {'str': 3724} |
| `playwrightServerPssKb` | {'int': 3724} |
| `playwrightWorkerPssKb` | {'int': 3724} |
| `sandHostPssKb` | {'int': 3724} |
| `sessionSyncPssKb` | {'int': 3724} |
| `supervisorPssKb` | {'int': 3724} |
| `uaGovernorPssKb` | {'int': 3724} |
| `unrecognizedNodeProcesses` | {'int': 3724} |
| `unrecognizedNodePssKb` | {'int': 3724} |
| `webBotAuthPssKb` | {'int': 3724} |
| `windowRouterPssKb` | {'int': 3724} |
| `xfcePanelPssKb` | {'int': 3724} |
| `xvfbPssKb` | {'int': 3724} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 872} |
| `kind` | {'str': 872} |
| `source` | {'str': 872} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3724 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
