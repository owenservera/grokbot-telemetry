# sandbox_telemetry_parse — 2026-12-17 22:12:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5174001 lines=11234
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5044 |
| `process_role_sample` | 5044 |
| `store_fuse_start` | 1136 |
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
| `chromeBrowserPssKb` | {'int': 5044} |
| `chromeGpuPssKb` | {'int': 5044} |
| `chromeOtherPssKb` | {'int': 5044} |
| `chromeProcesses` | {'int': 5044} |
| `chromeProfiles` | {'int': 5044} |
| `chromeRendererMaxPssKb` | {'int': 5044} |
| `chromeRendererPssKb` | {'int': 5044} |
| `chromeRenderers` | {'int': 5044} |
| `chromeTabs` | {'int': 5044} |
| `chromeTabsProbedProfiles` | {'int': 5044} |
| `chromeUtilityPssKb` | {'int': 5044} |
| `desktopPssKb` | {'int': 5044} |
| `hostPssKb` | {'int': 5044} |
| `kind` | {'str': 5044} |
| `memAvailableKb` | {'int': 5044} |
| `memTotalKb` | {'int': 5044} |
| `otherPssKb` | {'int': 5044} |
| `processes` | {'int': 5044} |
| `pssFallbackProcesses` | {'int': 5044} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5044} |
| `boundedLogPssKb` | {'int': 5044} |
| `boxNodeOtherPssKb` | {'int': 5044} |
| `cookiePersistPssKb` | {'int': 5044} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5044} |
| `execDaemonWindowProcesses` | {'int': 5044} |
| `execDaemonWindowPssKb` | {'int': 5044} |
| `kind` | {'str': 5044} |
| `playwrightServerPssKb` | {'int': 5044} |
| `playwrightWorkerPssKb` | {'int': 5044} |
| `sandHostPssKb` | {'int': 5044} |
| `sessionSyncPssKb` | {'int': 5044} |
| `supervisorPssKb` | {'int': 5044} |
| `uaGovernorPssKb` | {'int': 5044} |
| `unrecognizedNodeProcesses` | {'int': 5044} |
| `unrecognizedNodePssKb` | {'int': 5044} |
| `webBotAuthPssKb` | {'int': 5044} |
| `windowRouterPssKb` | {'int': 5044} |
| `xfcePanelPssKb` | {'int': 5044} |
| `xvfbPssKb` | {'int': 5044} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1136} |
| `kind` | {'str': 1136} |
| `source` | {'str': 1136} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5044 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
