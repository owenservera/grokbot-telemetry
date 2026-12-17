# sandbox_telemetry_parse — 2026-12-17 11:04:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4667616 lines=10141
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4551 |
| `process_role_sample` | 4551 |
| `store_fuse_start` | 1029 |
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
| `chromeBrowserPssKb` | {'int': 4551} |
| `chromeGpuPssKb` | {'int': 4551} |
| `chromeOtherPssKb` | {'int': 4551} |
| `chromeProcesses` | {'int': 4551} |
| `chromeProfiles` | {'int': 4551} |
| `chromeRendererMaxPssKb` | {'int': 4551} |
| `chromeRendererPssKb` | {'int': 4551} |
| `chromeRenderers` | {'int': 4551} |
| `chromeTabs` | {'int': 4551} |
| `chromeTabsProbedProfiles` | {'int': 4551} |
| `chromeUtilityPssKb` | {'int': 4551} |
| `desktopPssKb` | {'int': 4551} |
| `hostPssKb` | {'int': 4551} |
| `kind` | {'str': 4551} |
| `memAvailableKb` | {'int': 4551} |
| `memTotalKb` | {'int': 4551} |
| `otherPssKb` | {'int': 4551} |
| `processes` | {'int': 4551} |
| `pssFallbackProcesses` | {'int': 4551} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4551} |
| `boundedLogPssKb` | {'int': 4551} |
| `boxNodeOtherPssKb` | {'int': 4551} |
| `cookiePersistPssKb` | {'int': 4551} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4551} |
| `execDaemonWindowProcesses` | {'int': 4551} |
| `execDaemonWindowPssKb` | {'int': 4551} |
| `kind` | {'str': 4551} |
| `playwrightServerPssKb` | {'int': 4551} |
| `playwrightWorkerPssKb` | {'int': 4551} |
| `sandHostPssKb` | {'int': 4551} |
| `sessionSyncPssKb` | {'int': 4551} |
| `supervisorPssKb` | {'int': 4551} |
| `uaGovernorPssKb` | {'int': 4551} |
| `unrecognizedNodeProcesses` | {'int': 4551} |
| `unrecognizedNodePssKb` | {'int': 4551} |
| `webBotAuthPssKb` | {'int': 4551} |
| `windowRouterPssKb` | {'int': 4551} |
| `xfcePanelPssKb` | {'int': 4551} |
| `xvfbPssKb` | {'int': 4551} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1029} |
| `kind` | {'str': 1029} |
| `source` | {'str': 1029} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4551 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
