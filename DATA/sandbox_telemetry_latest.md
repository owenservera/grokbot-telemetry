# sandbox_telemetry_parse — 2026-12-15 23:37:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3078281 lines=6738
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3002 |
| `process_role_sample` | 3002 |
| `store_fuse_start` | 724 |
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
| `chromeBrowserPssKb` | {'int': 3002} |
| `chromeGpuPssKb` | {'int': 3002} |
| `chromeOtherPssKb` | {'int': 3002} |
| `chromeProcesses` | {'int': 3002} |
| `chromeProfiles` | {'int': 3002} |
| `chromeRendererMaxPssKb` | {'int': 3002} |
| `chromeRendererPssKb` | {'int': 3002} |
| `chromeRenderers` | {'int': 3002} |
| `chromeTabs` | {'int': 3002} |
| `chromeTabsProbedProfiles` | {'int': 3002} |
| `chromeUtilityPssKb` | {'int': 3002} |
| `desktopPssKb` | {'int': 3002} |
| `hostPssKb` | {'int': 3002} |
| `kind` | {'str': 3002} |
| `memAvailableKb` | {'int': 3002} |
| `memTotalKb` | {'int': 3002} |
| `otherPssKb` | {'int': 3002} |
| `processes` | {'int': 3002} |
| `pssFallbackProcesses` | {'int': 3002} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3002} |
| `boundedLogPssKb` | {'int': 3002} |
| `boxNodeOtherPssKb` | {'int': 3002} |
| `cookiePersistPssKb` | {'int': 3002} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3002} |
| `execDaemonWindowProcesses` | {'int': 3002} |
| `execDaemonWindowPssKb` | {'int': 3002} |
| `kind` | {'str': 3002} |
| `playwrightServerPssKb` | {'int': 3002} |
| `playwrightWorkerPssKb` | {'int': 3002} |
| `sandHostPssKb` | {'int': 3002} |
| `sessionSyncPssKb` | {'int': 3002} |
| `supervisorPssKb` | {'int': 3002} |
| `uaGovernorPssKb` | {'int': 3002} |
| `unrecognizedNodeProcesses` | {'int': 3002} |
| `unrecognizedNodePssKb` | {'int': 3002} |
| `webBotAuthPssKb` | {'int': 3002} |
| `windowRouterPssKb` | {'int': 3002} |
| `xfcePanelPssKb` | {'int': 3002} |
| `xvfbPssKb` | {'int': 3002} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 724} |
| `kind` | {'str': 724} |
| `source` | {'str': 724} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3002 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
